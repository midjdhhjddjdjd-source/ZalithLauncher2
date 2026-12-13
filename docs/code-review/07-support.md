# مراجعة كود: وحدات الدعم (game/support)

**الفرع:** `code-review` · **التاريخ:** 13 ديسمبر 2026 · **المصدر:** `ZalithLauncher/src/main/java/com/movtery/zalithlauncher/game/support/`

## 1. النطاق والوحدة دي بتعمل إيه

حزمة `support` فيها حاجتين مختلفتين تمامًا:

1. **`lwjgl3ify/Lwjgl3ifyPatcher.kt`** — توافق مع GTNH / lwjgl3ify على Minecraft 1.7.10: بيكتشف مود lwjgl3ify المفعّل في `mods/`، بيقرأ منه خريطة تشغيل مدمجة (`version.json` + `forgePatches.zip`)، وبيحقنها في خريطة النسخة وقت التشغيل: فئة الدخول `RetroFuturaBootstrap`، وسائط JVM (`--add-opens`)، نسخة Java 17+، وقائمة المكتبات الكاملة بدل قائمة Forge القديمة. كمان بيستخرج `forgePatches` من المود نفسه عشان يشتغل من غير نت، وبيكتب `config/lwjgl3ify.cfg` بتعطيل إنشاء اختصار سطح المكتب (اللي بيقتل اللعبة على أندرويد).
2. **`touch_controller/`** — جسر مع مود TouchController عبر Unix socket: `ControllerProxy` بيفتح عميل الـ proxy، `VibrationHandler` بيترجم رسائل الاهتزاز لنظام أندرويد، و`TouchController.kt` فيه تنفيذ `InputConnection` كامل (لوحة مفاتيح داخلية) + `Modifier` للـ pointer input.

## 2. خريطة الملفات

| الملف | الأسطر | حالة القراءة |
|---|---:|---|
| `lwjgl3ify/Lwjgl3ifyPatcher.kt` | 244 | **مقروء بالكامل** |
| `touch_controller/VibrationHandler.kt` | 88 | **مقروء بالكامل** |
| `touch_controller/ControllerProxy.kt` | 69 | **مقروء بالكامل** |
| `touch_controller/TouchController.kt` | 759 | **سطح الواجهة فقط** (قائمة الدوال والكلاسات) |
| **الإجمالي** | **1160** | **قُرئ 401 سطر بالكامل (35%)** |

`TouchController.kt` **لم يُقرأ بالكامل**: تنفيذ `InputConnection` فيه ~50 دالة، وأي حكم على سلوكه (حركة المؤشر، حذف النص، الحروف المركّبة) محتاج قراءة كاملة سطرًا بسطر. كل اللي أقدر أقوله دلوقتي إنه بيبني `TextInputState` كامل وبيرسله للعميل عبر `updateState`، و`onAttach` بيوصّل الـ handlers.

## 3. العيوب الحقيقية

| # | الموضع | العيب | الخطورة |
|---|---|---|---|
| 1 | `Lwjgl3ifyPatcher.kt:125` | `patchManifest` بيستبدل `current.libraries` بقائمة المود المدمجة **بالكامل** (`current.libraries = patchLibraryUrls(embedded.libraries ?: return null)`). أي مكتبة أضافها المستخدم أو أضافها المشغّل للنسخة دي بتختفي وقت تشغيل lwjgl3ify، والنسخة بتشتغل بقائمة GTNH الكاملة بس. ده غالبًا مقصود لـ GTNH، بس بيصطدم بأي نسخة 1.7.10 فيها مكتبات إضافية، ومفيش أي لوج بيقول إن حصل استبدال. | منخفضة |
| 2 | `Lwjgl3ifyPatcher.kt:177` | `if (target.isFile) return` — وجود الملف بأي حجم بيعدّي، فلو `forgePatches` كان ملف ناقص من محاولة سابقة (نفس الحالة اللي الكومنت بيحاول يمنعها)، مش هيتصلح أبدًا لأن الاستخراج بيتخطى. | منخفضة |
| 3 | `VibrationHandler.kt:88` | `override fun vibrate(kind: VibrateMessage.Kind) = vibrate(vibrator, vibrateDuration, vibrateKind)` — المعامل `kind` اللي المود بيطلبه **بيتجاهل تمامًا**، والاهتزاز دايمًا بيستخدم إعداد المستخدم، ولو الإعداد فاضي بيرجع لـ `ONE_SHOT` بمدة 100ms. يعني الاهتزاز الخفيف (TICK) والثقيل (HEAVY_CLICK) اللي المود بيبعتهم بيطلعوا نفس الحاجة. لو ده مش مقصود، الصح: `vibrateKind ?: kind.toVibrateKind()`. | منخفضة |
| 4 | `ControllerProxy.kt:51-64` | فحص-ثم-إنشاء على `proxyClient.value == null` من غير قفل: لو اتنادى من خيطين في نفس اللحظة، ممكن يتعمل عميلين وواحد يتسرّب (سوكيت مفتوح على غير فايدة). كمان مفيش `stopProxy` — العميل بيفضل شغال لعمر العملية كلها، والكود بيعتمد على إعادة استخدامه بين التشغيلات. | منخفضة |

**الإجمالي: 4 عيوب — 0 حرجة، 0 عالية، 0 متوسطة، 4 منخفضة.**

## 4. تحقّقات اتعملت وطلعت سليمة

- `Lwjgl3ifyPatcher.kt:58-91` — كل الحكاية ملفوفة في `runCatching`، وأي فشل (مود تالف، خريطة مش قابلة للقراءة، مش لاقي `forgePatches`) بيرجع `null` وبيسجّل تحذير، والنسخة بتكمل من غير التصحيح. يعني مفيش طريق يخلّي فشل التصحيح يمنع التشغيل.
- `ensureForgePatchesFile` بيكتب في ملف مؤقت جوه نفس المجلد بعدين `Files.move(REPLACE_EXISTING)`، والملف المؤقت بيتمسح لو حصل خطأ — مش بيسيب ملف نصّه مكتوب.
- `ensureLwjgl3ifyConfig` بيتعامل مع الملف الموجود: بيتخطى أسطر الكومنت، بيدوّر على قسم `window` وبيحقن جواه، ولو مش لاقيه بيضيف قسم جديد في الآخر. مش بيمسح أي إعداد موجود للمستخدم.
- `VibrationHandler.vibrate` ملفوف في `runCatching` (أجهزة من غير هزاز أو بترفض التأثير مش هتقتل التشغيل)، والمدة محدودة بين 80 و500ms.
- `ControllerProxy.startProxy` بيمسك `Throwable` كامل، فأي فشل في تحميل مكتبة الـ proxy بيسجّل تحذير ويسيب اللعبة تشتغل من غير الجسر.

## 5. حاجات لسه محتاجة قراءة

- `TouchController.kt` (759): تنفيذ `InputConnection` كامل. أهم حاجة فيه إنه بيتعامل مع النص والاختيار والحروف المركّبة يدويًا (فيه دوال مساعدة مكرّرة لـ `TextRange`/`substring`/`replaceRange`)، ومحتاج مراجعة سطرًا بسطر قبل أي تعديل.
- أي حكم على أداء الجسر (سوكيت + اهتزاز) محتاج قياس على جهاز، مش قراءة كود.
