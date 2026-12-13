# مراجعة كود: الحسابات وتسجيل الدخول (game/account)

**الفرع:** `code-review` · **التاريخ:** 13 ديسمبر 2026 · **المصدر:** `ZalithLauncher/src/main/java/com/movtery/zalithlauncher/game/account/`

## 1. الوحدة دي بتعمل إيه

إدارة حسابات اللعب بأنواعها التلاتة: **مايكروسوفت** (device code → XBL → XSTS → Minecraft Services)، **سيرفر مصادقة خارجي** (authlib-injector / Yggdrasil: authenticate + refresh + validate + اختيار الشخصية)، و**حساب محلي/أوفلاين** (UUID مشتق من الاسم + سيرفر Yggdrasil محلي جوه الجهاز عشان يعرض السكن والكيب).

الحسابات بتتخزن في Room (`accounts`) وسيرفرات المصادقة في جدول تاني (`auth_servers`). `AccountsManager` بيحمّل القائمة، بيرتّبها (مايكروسوفت الأول)، بيحفظ الحساب الحالي في الإعدادات، وبيقرر قبل كل تشغيل هل محتاج يعيد التحقق من الحساب ولا لأ. أخطاء الدخول بتتحوّل لهيكل `LoginError` مع سبب محدّد (`LoginFailureReason`) بدل ما تطلع نص إنجليزي خام للمستخدم.

## 2. خريطة الملفات

| الملف | الأسطر | حالة القراءة |
|---|---:|---|
| `AccountUtils.kt` | 459 | **مقروء بالكامل** |
| `OfflineYggdrasilServer.kt` | 349 | **مقروء بالكامل** |
| `AccountsManager.kt` | 320 | **مقروء بالكامل** |
| `auth_server/AuthServerHelper.kt` | 249 | **مقروء بالكامل** |
| `LoginError.kt` | 226 | **مقروء بالكامل** |
| `auth_server/AuthServerApi.kt` | 209 | **مقروء بالكامل** |
| `yggdrasil/YggdrasilApi.kt` | 192 | **مقروء بالكامل** |
| `Account.kt` | 126 | **مقروء بالكامل** |
| `offline/LoadedSkin.kt` | 68 | **مقروء بالكامل** |
| `wardrobe/WardrobeDownloader.kt` | 60 | **مقروء بالكامل** |
| `wardrobe/SkinFileDownloader.kt` | 56 | **مقروء بالكامل** |
| `AccountDao.kt` | 42 | **مقروء بالكامل** |
| `wardrobe/CapeFileDownloader.kt` | 38 | **مقروء بالكامل** |
| `microsoft/MicrosoftAuthenticator.kt` | 464 | قُرئ 185 سطر (1-120، 400-464) — **الوسط لم يُقرأ** |
| `LoginErrorText.kt` | 161 | لم يُقرأ |
| `LoginErrorParser.kt` | 78 | لم يُقرأ |
| `yggdrasil/PlayerProfile.kt` | 102 | لم يُقرأ |
| `wardrobe/LocalSkinUtils.kt` | 145 | لم يُقرأ |
| `data/AuthServer.kt` + `AuthServerDao.kt` | 77 | لم يُقرأ |
| موديلات `microsoft/models/` و`auth_server/models/` | ~335 | لم تُقرأ |
| `wardrobe/` (سكن/كيب ثابتة + `_ArmModels`) | ~180 | لم تُقرأ |
| **الإجمالي (بدون الواجهات)** | **~3900** | **قُرئ ~2400 سطر (62%)** |

**مش مقروء بالتصميم:** `viewmodel/AccountManageViewModel.kt` (866) و`ui/screens/content/AccountManageScreen.kt` (898) و`ui/screens/content/elements/AccountElements.kt` (1968) — الواجهات دي عند مراجع تاني.

## 3. العيوب الحقيقية

| # | الموضع | العيب | الخطورة |
|---|---|---|---|
| 1 | `Account.kt:96-102` و`115-119` | تحديث السكن/الكيب بيمسح الملف القديم **قبل** ما الملف الجديد يتحرك مكانه: `deleteQuietly(targetFile)` بعدين `moveFile(tempFile, targetFile)`. و`WardrobeDownloader.download()` (سطر 52-59) بتبلع أي فشل شبكة وتسجّله في اللوج بس، فالتنزيل بيرجع "بنجاح" من غير ما يكتب الملف. النتيجة: لو التنزيل فشل، `moveFile` بترمي استثناء **بعد** ما الملف القديم اتمسح، والمستخدم يخسر السكن/الكيب المحفوظ بتاعه من غير بديل. | متوسطة |
| 2 | `AccountUtils.kt:248-255` | `refreshMicrosoft` بينسخ من الحساب الجديد: accessToken، clientToken، profileId، username، refreshToken، xUid — **بس مش `expiresAt`** (ولا `skinModelType`). و`expiresAt` هو اللي `AccountsManager.isLaunchCheckNeeded` (سطر 206) بيعتمد عليه لمايكروسوفت. يعني بعد أول 24 ساعة، كل تشغيل بيعتبر التوكن منتهي ويعيد التحقق من الشبكة حتى لو التوكن اتجدد بنجاح. | متوسطة |
| 3 | `AuthServerHelper.kt:76-81` | رد السيرفر بيتعامل معاه في حالتين بس: فيه `selectedProfile` أو فيه `availableProfiles`. لو السيرفر رجّع 200 بجسم ناقص (الاتنين `null`)، مفيش أي كول باك بيتنادى: لا `onSuccess` ولا `onFailed`، والمهمة بتخلص "بنجاح" من غير حساب جديد، والواجهة تفضل مستنية. المفروض `else` يرمي `ResponseException` برسالة واضحة. | متوسطة |
| 4 | `OfflineYggdrasilServer.kt:171-191` | `addCharacter` بيقرأ ملف السكن بس. `LoadedSkin` فيه `capeHash`/`capeBytes` و`texture()` (سطر 264-287) بيعرف يخدم الكيب، بس محدش بيحمّل `account.getCapeFile()` — فالحساب الأوفلاين عمره ما هيعرض كيب، والفرع بتاع الكيب في `toCompleteResponse` (سطر 325-329) كود ميت. | منخفضة |
| 5 | `LoginError.kt:208-209` | `cause == "TooManyRequestsException"` بيتحوّل لـ `YGGDRASIL_INVALID_TOKEN`. ده مش توكن غير صالح، ده rate limit، والمستخدم هيتقاله إن جلسته بايظة في حين إنه محتاج يستنى شوية. الصح `RATE_LIMITED`. | منخفضة |
| 6 | `AccountsManager.kt:266-273` | `deleteAccount` بيمسح ملف السكن (`getSkinFile()`) وبينسى ملف الكيب (`getCapeFile()`) → ملفات يتيمة في `DIR_ACCOUNT_CAPE` بتفضل بعد حذف الحساب. | منخفضة |
| 7 | `AccountUtils.kt:440-444` | `addHttpsIfMissing` بيعمل `lowercase(Locale.ROOT)` على **الرابط كله**، مش على السكيم بس. مسارات سيرفرات المصادقة حساسة لحالة الحروف، فـ `https://Example.com/AuthServer` بيتحوّل لـ `https://example.com/authserver` وسيرفرات كتير هترجّع 404. | منخفضة |
| 8 | `AuthServerApi.kt:173-177` | `requireBaseUrl` بيتحقق من `Objects.isNull(baseUrl)` و`baseUrl` نوعه `String` غير قابل للـ null، فالشرط ده مستحيل يتحقق (فحص ميت). والنص الفاضي `""` بيعدّي الفحص، فالمطلبات تروح لمسار نسبي وتفشل بخطأ غير مفهوم. | منخفضة |
| 9 | `WardrobeDownloader.kt:39-40` | بيفترض إن `properties[0]` هي خاصية `textures`. لو السيرفر رجّع خاصية تانية الأول، الـ base64 اللي بيتفك مش بتاع السكن والتنزيل يفشل. | منخفضة |
| 10 | `AccountsManager.kt:93-95` | `refreshWardrobe` بيقلب `Boolean` كأنه حدث (`update { !it }`). لو اتنادت مرتين في نفس النافذة الزمنية، التنين بيلغوا بعض ومفيش تحديث بيوصل للمشترك. | منخفضة |
| 11 | `AuthServerHelper.kt:104-112` | كلمة سر السيرفر الخارجي (`otherPassword`) بتتخزن **نص صريح** في جدول Room. الحساب كمان `@Parcelize`، يعني بيتنقل بين مكونات التطبيق. ده تصميم قائم، بس يستاهل تسجيله كملاحظة أمنية: أي نسخة احتياطية للتطبيق أو جهاز root بيكشف كلمات السر. | متوسطة (أمنيًا) |
| 12 | `OfflineYggdrasilServer.kt:139-143` | `start()` بيستنى `CountDownLatch` لحد 10 ثواني على الخيط اللي ناداه. لو انتهى الوقت، `isServerRunning` بيفضل `false` والسيرفر ممكن يكون شغال فعلًا → `getPort()` بيرجّع `null`، و`toCompleteResponse` بيبني رابط `http://localhost:null/textures/...` (سطر 244 و259). | منخفضة |

**الإجمالي: 12 عيبًا — 0 حرجة، 0 عالية، 4 متوسطة (واحدة منها أمنية)، 8 منخفضة.**

## 4. تحقّقات اتعملت وطلعت سليمة (مش عيوب)

- **`Account.kt:81` (`otherBaseUrl!!`)** — يبان NPE محتمل، لكن `isAuthServerAccount()` (`AccountUtils.kt:56-58`) بيرجّع true بس لما `otherBaseUrl` مش null ومش `"0"`، فالتأكيد آمن هنا. نفس الكلام على `otherAccount!!`/`otherPassword!!` في `AccountUtils.kt:268-271`: `updateAccountInfo` بيحطهم الاتنين مع بعض دايمًا.
- **`AuthServerHelper.kt:212-219`** — `return@login` جوه `forEach`: `forEach` inline، فالرجوع بيخرج من لامبدا `hasMultipleRoles` كلها (المطلوب) مش من التكرار بس.
- **`AccountUtils.kt:317-331`** — اشتقاق UUID الأوفلاين مطابق لـ HMCL ولسلوك Mojang (`OfflinePlayer:<name>`).
- **`AuthServerApi.kt:143-171`** — `validate` بيفرّق بين 403 (توكن مرفوض → false) وباقي الأخطاء (استثناء)، وده اللي `validateOrRefresh` بيعتمد عليه عشان يقرر يعيد تسجيل الدخول بكلمة السر ولا لأ.

## 5. حاجات لسه محتاجة قراءة

- وسط `MicrosoftAuthenticator.kt` (121-399): حلقة استقصاء التوكن، معالجة `invalid_grant`، وبناء `LoginStage`. الاتنين اللي فوق وتحت مقروءين، و`createAccount` (سطر 428-457) هو اللي بيحط `expiresAt` — وده اللي أكّد العيب رقم 2.
- `LoginErrorText.kt` و`LoginErrorParser.kt`: تحويل الخطأ لنص معروض للمستخدم.
- `LoginError` مشترك مع الواجهات، فأي تعديل في تسمية سبب لازم يتراجع مع مراجع الواجهات.
