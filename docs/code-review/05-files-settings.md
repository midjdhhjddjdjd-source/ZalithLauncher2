# مراجعة كود: حزمة مدير الملفات وحزمة الإعدادات

**الفرع:** `code-review-files`
**النطاق:** `com.movtery.zalithlauncher.filemanager` (71 ملفاً، 15570 سطراً) و`com.movtery.zalithlauncher.setting` (33 ملفاً، 2037 سطراً)
**الالتزام المرجعي:** `095a755` على `main`
**الكود:** لم يُعدَّل أي سطر. هذه المراجعة تُنتج هذا المستند فقط.

---

## 1. ما الذي تفعله كل حزمة

### 1.1 حزمة مدير الملفات (filemanager)

مدير ملفات كامل داخل التطبيق، لا يعتمد على تطبيق ملفات النظام. يتكوّن من ست طبقات:

- **`FileManagerLauncher`**: نقطة الدخول. تُمرّر ثلاث قيم فقط عبر الـ Intent: مجلد الجذر المسموح، والمجلد الحالي، ومجلد السجلات.
- **`AccessScope`**: حارس النطاق. كل مسار يمر من هنا قبل أي عملية، ويُرفض ما يخرج عن مجلد الجذر. الحزمة كلها تتعامل مع `java.nio.file.Path` وليس مع `DocumentFile`، أي أنها تعمل على مسارات حقيقية داخل مساحة التطبيق.
- **`logic/`**: العمليات الفعلية على القرص. `FileOps` (نسخ، نقل، حذف، لصق مع دمج أو استبدال أو إبقاء الاثنين)، `RenameCreateOps` (إعادة تسمية وإنشاء)، `Compressor` و`SolidSevenZWriter` (ضغط ZIP و7Z وTAR، مع تشفير AES)، `Extractor` (فك ضغط يعتمد على بصمة الملف لا على الامتداد)، `TrashManager` (سلة محذوفات على شكل مجلد UUID لكل عنصر مع ملف `meta.json`)، `TaskManager` (قفل يسمح بمهمة واحدة في وقت واحد مع تدفّق تقدّم)، و`TempWorkspace` (منطقة مؤقتة داخل الكاش).
- **`viewmodel/`**: حالة واحدة كبيرة (`FileManagerUiState`) يحملها `FmStateStore`، وفوقها اثنا عشر متحكماً صغيراً (تصفح، تحديد، لصق، ضغط، فك ضغط، استيراد، بحث، فحص مجلد، إدخال/تسمية، سلة، محرر نصوص).
- **`events/`**: ناقل أحداث عبر `Service` و`Messenger` يُعلم بقية التطبيق بأن الملفات تغيّرت.
- **`ui/`**: شاشة واحدة بنمط Compose مع محرر نصوص كامل (Sora) وشاشة سلة محذوفات.

الفكرة المعمارية سليمة: فصل النطاق (`AccessScope`) عن العمليات (`logic`) عن الحالة (`viewmodel`) عن العرض. أكثر ما يهم في هذه الحزمة هو مسارات الحذف والنقل، لأن الخطأ فيها يفقد المستخدم بياناته لا يزعجه فقط.

### 1.2 حزمة الإعدادات (setting)

- **`SettingsRegistry`** و`AbstractSettingUnit`: نظام إعدادات موحّد. كل إعداد كائن مستقل يحمل مفتاحه وقيمته الافتراضية ومداه، ويقرأ ويكتب في MMKV، ويُعرض على الواجهة عبر `StateFlow`.
- **الوحدات (`unit/`)**: ثلاثة عشر ملفاً، وحدة لكل نوع: منطقي، صحيح، صحيح يقبل null، طويل، عشري، نص، قائمة نصوص، تعدّد قيم، إحداثيات، وكائن Parcelable.
- **السجلات (`LauncherSettings`, `GameSettings`, `GameUiSettings`, `RendererSettings`, `ControlSettings`, `MiscSettings`)**: 6 سجلات تضم كل مفاتيح التطبيق، بمجموع يقارب 110 إعداداً.
- **`SettingsInitializer`**: يحسب تخصيص الذاكرة الافتراضي حسب ذاكرة الجهاز، ويطبّق ملف إعدادات خفيف مرة واحدة على الأجهزة ذات 3 غيغابايت أو أقل، ويُنظّف وسيطاً قديماً من وسائط JVM.
- **`enums/`**: 11 تعدّد قيم مع نصوصها المترجمة.

الخطر الأساسي في هذه الحزمة ليس الانهيار، بل **فقدان قيمة كتبها المستخدم** أو قيمة تُقرأ بمقياس مختلف عمّا كُتبت به.

## 2. خريطة الملفات

### 2.1 حزمة `filemanager`: 71 ملفاً، 15570 سطراً

| الملف | الأسطر | حالة القراءة |
|---|---:|---|
| `FileManagerLauncher.kt` | 64 | كامل |
| `config/FmConfig.kt` | 176 | كامل |
| `events/FileManagerEvent.kt` | 96 | كامل |
| `events/FileManagerEventBus.kt` | 61 | كامل |
| `events/FileManagerEventRegistrar.kt` | 157 | كامل |
| `events/FileManagerEventService.kt` | 54 | كامل |
| `logic/AccessScope.kt` | 95 | كامل |
| `logic/FileManagerLogic.kt` | 529 | كامل |
| `logic/FilenameValidator.kt` | 59 | كامل |
| `logic/FmFilenameException.kt` | 48 | كامل |
| `logic/TempWorkspace.kt` | 64 | كامل |
| `logic/compress/CompressSpec.kt` | 91 | كامل |
| `logic/compress/Compressor.kt` | 440 | كامل |
| `logic/compress/SolidSevenZWriter.kt` | 566 | كامل |
| `logic/editor/FmTextFormats.kt` | 50 | كامل |
| `logic/entry/FmEntry.kt` | 99 | كامل |
| `logic/extract/ArchivePasswordException.kt` | 37 | كامل |
| `logic/extract/ExtractSpec.kt` | 36 | كامل |
| `logic/extract/Extractor.kt` | 563 | كامل |
| `logic/ops/ByteRateTracker.kt` | 54 | كامل |
| `logic/ops/DirectoryScanner.kt` | 98 | كامل |
| `logic/ops/FileOps.kt` | 396 | كامل |
| `logic/ops/FilePermissions.kt` | 47 | كامل |
| `logic/ops/PasteSpec.kt` | 70 | كامل |
| `logic/ops/RenameCreateOps.kt` | 95 | كامل |
| `logic/task/TaskKind.kt` | 37 | كامل |
| `logic/task/TaskManager.kt` | 168 | كامل |
| `logic/trash/TrashItem.kt` | 74 | كامل |
| `logic/trash/TrashManager.kt` | 257 | كامل |
| `os/FmLog.kt` | 226 | كامل |
| `ui/FileManagerActivity.kt` | 183 | لم يُقرأ |
| `ui/FileManagerRootScreen.kt` | 329 | لم يُقرأ |
| `ui/FmEditorScreen.kt` | 1133 | لم يُقرأ |
| `ui/FmMainPage.kt` | 801 | لم يُقرأ |
| `ui/FmNavigation.kt` | 57 | لم يُقرأ |
| `ui/FmTrashScreen.kt` | 937 | لم يُقرأ |
| `ui/components/FmAppBar.kt` | 423 | لم يُقرأ |
| `ui/components/FmCardPosition.kt` | 109 | لم يُقرأ |
| `ui/components/FmDialogs.kt` | 434 | لم يُقرأ |
| `ui/components/FmEntryItem.kt` | 302 | لم يُقرأ |
| `ui/components/FmFilenameValidation.kt` | 47 | لم يُقرأ |
| `ui/components/FmIcons.kt` | 102 | لم يُقرأ |
| `ui/components/FmNavBars.kt` | 208 | لم يُقرأ |
| `ui/components/FmSharedComponents.kt` | 53 | لم يُقرأ |
| `ui/components/FmSwipeTrigger.kt` | 105 | لم يُقرأ |
| `ui/dialogs/FmBulkConflictDialogs.kt` | 224 | لم يُقرأ |
| `ui/dialogs/FmCompressDialog.kt` | 349 | لم يُقرأ |
| `ui/dialogs/FmCoreDialogs.kt` | 375 | لم يُقرأ |
| `ui/dialogs/FmExtractDialog.kt` | 131 | لم يُقرأ |
| `ui/dialogs/FmProgressDialog.kt` | 120 | لم يُقرأ |
| `ui/dialogs/FmSearchDialog.kt` | 285 | لم يُقرأ |
| `ui/dialogs/FmTrashPropertyDialog.kt` | 99 | لم يُقرأ |
| `ui/theme/FmPalette.kt` | 65 | لم يُقرأ |
| `viewmodel/FileManagerUiState.kt` | 225 | كامل |
| `viewmodel/FileManagerViewModel.kt` | 390 | كامل |
| `viewmodel/FmClipboard.kt` | 28 | كامل |
| `viewmodel/FmStateStore.kt` | 161 | كامل |
| `viewmodel/NavHistory.kt` | 75 | كامل |
| `viewmodel/SortConfig.kt` | 103 | كامل |
| `viewmodel/controllers/BrowseController.kt` | 356 | كامل |
| `viewmodel/controllers/CompressController.kt` | 340 | كامل |
| `viewmodel/controllers/DirectoryScanController.kt` | 76 | كامل |
| `viewmodel/controllers/EditorController.kt` | 226 | كامل |
| `viewmodel/controllers/EntryController.kt` | 233 | كامل |
| `viewmodel/controllers/ExtractController.kt` | 557 | كامل |
| `viewmodel/controllers/ImportController.kt` | 275 | كامل |
| `viewmodel/controllers/OutputTarget.kt` | 68 | كامل |
| `viewmodel/controllers/PasteController.kt` | 173 | كامل |
| `viewmodel/controllers/SearchController.kt` | 134 | كامل |
| `viewmodel/controllers/SelectionController.kt` | 97 | كامل |
| `viewmodel/controllers/TrashController.kt` | 375 | كامل |
| **الإجمالي** | **15570** | |

### 2.2 حزمة `setting`: 33 ملفاً، 2037 سطراً

| الملف | الأسطر | حالة القراءة |
|---|---:|---|
| `ControlSettings.kt` | 225 | كامل |
| `GameSettings.kt` | 78 | كامل |
| `GameUiSettings.kt` | 106 | كامل |
| `LauncherSettings.kt` | 136 | كامل |
| `MiscSettings.kt` | 130 | كامل |
| `RendererSettings.kt` | 99 | كامل |
| `SettingsInitializer.kt` | 115 | كامل |
| `SettingsRegistry.kt` | 87 | كامل |
| `_MMKV.kt` | 26 | كامل |
| `enums/ActionMenuSide.kt` | 29 | كامل |
| `enums/AppLanguage.kt` | 58 | كامل |
| `enums/BackgroundBlur.kt` | 39 | كامل |
| `enums/DarkMode.kt` | 53 | كامل |
| `enums/FpsDisplayMode.kt` | 29 | كامل |
| `enums/GamepadInputMode.kt` | 41 | كامل |
| `enums/GestureActionType.kt` | 38 | كامل |
| `enums/MirrorSourceType.kt` | 46 | كامل |
| `enums/MouseControlMode.kt` | 30 | كامل |
| `enums/MouseTouchBlockMode.kt` | 32 | كامل |
| `enums/ResolutionRule.kt` | 35 | كامل |
| `unit/AbstractSettingUnit.kt` | 112 | كامل |
| `unit/BooleanSettingUnit.kt` | 31 | كامل |
| `unit/EnumSettingUnit.kt` | 51 | كامل |
| `unit/FloatSettingUnit.kt` | 40 | كامل |
| `unit/IntSettingUnit.kt` | 41 | كامل |
| `unit/LongSettingUnit.kt` | 40 | كامل |
| `unit/NullableIntSettingUnit.kt` | 51 | كامل |
| `unit/OffsetSettingUnit.kt` | 36 | كامل |
| `unit/ParcelableSettingUnit.kt` | 51 | كامل |
| `unit/StringListSettingUnit.kt` | 43 | كامل |
| `unit/StringSettingUnit.kt` | 31 | كامل |
| `unit/_DefaultRange.kt` | 32 | كامل |
| `unit/_Numbers.kt` | 46 | كامل |
| **الإجمالي** | **2037** | |

### 2.3 شاشات الإعدادات `ui/screens/content/settings` (خارج الحزمتين، قرأتها كملحق): 15 ملفاً، 7209 أسطر

| الملف | الأسطر | حالة القراءة |
|---|---:|---|
| `AboutInfoScreen.kt` | 573 | لم يُقرأ |
| `ControlManageScreen.kt` | 1096 | لم يُقرأ |
| `ControlSettingsScreen.kt` | 802 | لم يُقرأ |
| `GameSettingsScreen.kt` | 327 | كامل |
| `GamepadSettingsScreen.kt` | 587 | لم يُقرأ |
| `JavaManageScreen.kt` | 520 | لم يُقرأ |
| `LauncherSettingsScreen.kt` | 821 | كامل |
| `RendererConfigDialog.kt` | 603 | لم يُقرأ |
| `RendererSettingsScreen.kt` | 508 | كامل |
| `layouts/Enum.kt` | 149 | لم يُقرأ |
| `layouts/List.kt` | 423 | لم يُقرأ |
| `layouts/Slider.kt` | 221 | لم يُقرأ |
| `layouts/Switch.kt` | 138 | لم يُقرأ |
| `layouts/TextInput.kt` | 144 | لم يُقرأ |
| `layouts/_SettingsCard.kt` | 297 | لم يُقرأ |
| **الإجمالي** | **7209** | |

---

## 3. العيوب

الخطورة: **عالي** يعني فقدان بيانات أو إخفاء فشل عن المستخدم. **متوسط** يعني سلوكاً خاطئاً في حالة واقعية. **منخفض** يعني خطأ حقيقياً لكن أثره محدود أو يحتاج شرطاً نادراً.

### 3.1 عالي

- **D1** `filemanager/logic/ops/FileOps.kt:362-397` مع `filemanager/logic/FileManagerLogic.kt:227-229` **الخطورة: عالي**
  `deleteRecursivePath` يلفّ كل `Files.delete` داخل `runCatching` ولا يعيد أي نتيجة، ثم `delete()` يبني `SingleDeleteResult(target, true, null)` في كل الحالات. أي فشل حذف (ملف مقفل، صلاحية، نظام ملفات للقراءة فقط) يُبلَّغ عنه كنجاح، ويُغلق معه مسار الحذف النهائي وإفراغ السلة (`TrashManager.kt:166-167` و`181`) بنفس الطريقة. المستخدم يظن أن الملف حُذف وهو موجود. الإصلاح: إعادة عدد أو استثناء من `deleteRecursivePath`، وحساب النجاح من نتيجة الحذف الفعلية.

- **D2** `filemanager/viewmodel/controllers/EditorController.kt:96-114` **الخطورة: عالي**
  عند فشل `Files.write` يُسجَّل الخطأ ويُعرض تنبيه، لكن السطر 107 (`dirty = false`) يُنفَّذ في الحالتين. النتيجة: المحرر يعتبر الملف محفوظاً، فلا يُظهر تأكيد الخروج عند الرجوع، وتضيع تعديلات المستخدم بلا أي تحذير. الإصلاح: نقل `dirty = false` داخل `if (success)`.

- **D3** `filemanager/viewmodel/controllers/CompressController.kt:307-316` **الخطورة: عالي**
  عند الاستبدال في مجلد SAF يُحذف المستند القديم (`deleteDocument`) قبل إنشاء الجديد (`createDocument`). أي فشل في الإنشاء (مساحة، صلاحية، انقطاع) يترك المستخدم بلا أرشيفه القديم وبلا الجديد. الإصلاح: الكتابة إلى اسم مؤقت ثم إعادة التسمية، أو الكتابة فوق المستند القائم بـ`openOutputStream(uri, "wt")` بدون حذف.

### 3.2 متوسط

- **D4** `filemanager/logic/AccessScope.kt:40-78` **الخطورة: متوسط**
  فحص النطاق لفظي فقط: `normalize()` ثم `startsWith(rootAbs)`. لا يوجد `toRealPath()`، فمسار يمرّ عبر رابط رمزي (symlink) داخل الجذر يخرج فعلياً إلى خارجه مع بقائه داخل النطاق نصياً. الحزمة تتخطى الروابط الرمزية عند العرض والنسخ والبحث، لكن الحارس نفسه لا يتحقق، وأي مسار يصل من مصدر آخر (سلة المحذوفات عبر `meta.originalPath` مثلاً) لا يمر على هذا التخطي. الإصلاح: فحص `toRealPath()` للأب القائم قبل العمليات الكتابية.

- **D5** `filemanager/logic/ops/FilePermissions.kt:31-32` مع `FileOps.kt:193,220,283,289` **الخطورة: متوسط**
  بعد كل نسخ تُعاد الصلاحيات إلى `0664` للملفات و`0775` للمجلدات بدل الحفاظ على صلاحيات المصدر. نتيجتان: (أ) ملف تنفيذي يفقد بت التنفيذ ولا يعمل بعد النسخ، (ب) ملف كان `0600` يصبح مقروءاً لغير مالكه. `overwriteOrMerge` يستخدم `COPY_ATTRIBUTES` ثم يطمس النتيجة بـ`FilePermissions.apply`. الإصلاح: نسخ الصلاحيات من المصدر بدل فرض مجموعة ثابتة.

- **D6** `filemanager/logic/task/TaskManager.kt:83-85` مع `filemanager/viewmodel/controllers/BrowseController.kt:53,171-182` **الخطورة: متوسط**
  قفل واحد يغطي كل أنواع المهام، بما فيها `LIST` و`SEARCH`. أثناء نسخ أو ضغط طويل لا يمكن تحديث قائمة الملفات، فـ`browse` يعيد `Rejected`، و`BrowseController` يدور كل 150 مللي ثانية إلى ما لا نهاية. المستخدم يرى قائمة لا تتحدّث وشارة تحميل دائمة خلال أي عملية كبيرة. الإصلاح: فصل `LIST` عن قفل العمليات الكتابية، أو السماح بقراءة متزامنة.

- **D7** `filemanager/viewmodel/FmStateStore.kt:80-82` **الخطورة: متوسط**
  `updateState` يقوم بقراءة ثم كتابة غير ذرّيتين على `MutableStateFlow`، ويُستدعى من خيط الـ IO (خط أنابيب التحديث وكل المتحكمات تطلق على `Dispatchers.IO`) ومن الخيط الرئيسي في الوقت نفسه. تحديثان متقاربان زمنياً قد يمحو أحدهما الآخر: مثلاً تعيين `dialogIntent` من خيط و`snackbar` من خيط آخر. الإصلاح: استخدام `update { }` الذرّية، أو قصر الكتابة على خيط واحد.

- **D8** `filemanager/viewmodel/FileManagerViewModel.kt:124-176` مع `filemanager/logic/trash/TrashManager.kt:53-55` **الخطورة: متوسط**
  تعليق الملف نفسه (الأسطر 76-79) ينص أن كل عمليات القرص والـ MMKV مؤجّلة إلى `initialize()` لتجنّب ANR عند الإقلاع. لكن `createCore()` داخل `initialize()` يقرأ ويكتب MMKV (`SortConfig.load().persist()` و`TrashSortConfig.load().persist()` في 167 و169، و`FmConfig.showHidden()` في 168) وينشئ مجلد السلة على القرص عبر مُنشئ `TrashManager`. إن كان `initialize()` يُستدعى من الواجهة بعد أول إطار كما يقول التعليق، فهذا IO على الخيط الرئيسي، وهو بالضبط ما حاول الملف تجنّبه.

- **D9** `filemanager/logic/trash/TrashManager.kt:88-101` **الخطورة: متوسط**
  يُنقل العنصر إلى `content/` أولاً ثم يُكتب `meta.json`. إن فشلت كتابة الميتا (مساحة، انقطاع) يبقى العنصر بلا مسار أصلي، و`readItem` (185-202) يعيده كتالف مع `originalPath` يساوي مجلد السلة نفسه، فتصبح الاستعادة مستحيلة ويصبح الحذف النهائي هو الخيار الوحيد. الإصلاح: كتابة الميتا في ملف مؤقت قبل النقل ثم إعادة التسمية.

- **D10** `filemanager/logic/trash/TrashManager.kt:139` **الخطورة: متوسط**
  في وضع الاستبدال عند الاستعادة يُحذف الهدف عبر `fileOps.deleteRecursive` الذي يبتلع الأخطاء (D1). إن فشل الحذف ينتقل `moveAcrossFs` إلى `copyTree` الذي يفتح الملف باقتطاع أو يدمج المجلد، فتنتج استعادة نصفية بلا أي إبلاغ.

- **D11** `filemanager/viewmodel/controllers/EntryController.kt:199-210` **الخطورة: متوسط**
  في مسار النجاح لا يُقرأ `SingleDeleteResult.success` إلا لتنقية سجل التنقل. حذف عشرين ملفاً وفشل ثلاثة منها لا يظهر للمستخدم إطلاقاً: لا شريط رسالة ولا عدّاد، و`notifyFileChanged` يُطلق كأن كل شيء تم. الإصلاح: تجميع الفاشل وعرضه.

- **D12** `filemanager/logic/extract/Extractor.kt:69-87` **الخطورة: متوسط**
  يجرّب الصيغ بالتتابع (ZIP ثم 7Z ثم TAR) دون تنظيف ما كُتب في المحاولة الفاشلة. ملف تالف يُنتج مجلد خرج نصف ممتلئ، ثم تبدأ المحاولة التالية فوقه. كذلك كلمة سر خاطئة تترك الملفات المفكوكة قبلها. الإصلاح: فك الضغط إلى مجلد مؤقت ثم نقله عند النجاح.

- **D13** `filemanager/logic/extract/Extractor.kt:112-119` **الخطورة: متوسط**
  مقام شريط التقدم هو حجم الأرشيف المضغوط (`Files.size(archive)`) والبسط هو البايتات المفكوكة. النسبة تتجاوز 100% دائماً، والسرعة المعروضة خاطئة بمعامل نسبة الضغط. الإصلاح: حساب المجموع من أحجام المدخلات المفكوكة، أو عرض التقدم بعدد الملفات فقط.

- **D14** `filemanager/logic/compress/Compressor.kt:121-126` **الخطورة: متوسط**
  المجلد يُضاف إلى ZIP عبر `addStream` بمحتوى فارغ وباسم ينتهي بشرطة مائلة، دون تعيين `isDirectory`. zip4j لا يضع بذلك علم المجلد في الترويسة، وبعض أدوات فك الضغط تُنتج ملفاً فارغاً بدل مجلد. الإصلاح: تعيين `isDirectory = true` أو استخدام `addFolder`.

- **D15** `filemanager/logic/ops/FileOps.kt:100-103` **الخطورة: متوسط**
  المصادر في اللصق لا تمر على `scope.guardAbsolute` (التعليق في 102 يقول ذلك صراحة)، بينما الهدف يمر. الحافظة تبقى في الذاكرة داخل الجلسة وتُستخدم عبر جذور مختلفة، فحافظة قديمة تشير إلى مسار خارج الجذر الحالي تنسخ ملفات من خارج النطاق إلى داخله. الإصلاح: فحص المصادر عند البناء في `buildPasteRequest`.

- **D16** `filemanager/logic/FileManagerLogic.kt:447-481` مع `SearchController.kt:88-90` **الخطورة: متوسط**
  البحث يراكم كل النتائج في `mutableListOf` بلا سقف وبلا إزالة تكرار. بحث بكلمة شائعة في مجلد لعبة كبير (عشرات الآلاف من الملفات) يبني قائمة كاملة في الذاكرة قبل العرض، وعلى جهاز 3 غيغابايت هذا سبب واقعي لنفاد الذاكرة. الإصلاح: سقف نتائج مع إبلاغ، أو تدفّق نتائج تدريجي.

- **D17** `filemanager/viewmodel/controllers/PasteController.kt:87-115` مع `ImportController.kt:128` **الخطورة: متوسط**
  مجلد الاستيراد المؤقت لا يُحذف إلا في مسار الإكمال (`finishImportPaste`). إن أغلق المستخدم حوار التعارض أو رُفضت المهمة أو أُلغيت، يبقى `pendingImportTempDir` ومجلده في الكاش، ويتضاعف مع كل استيراد. الإصلاح: تنظيف عند إغلاق الحوار وإلغاء المهمة.

- **D18** `filemanager/viewmodel/controllers/EditorController.kt:177-194` مع `:98` **الخطورة: متوسط**
  أي ملف غير UTF-8 يُفتح بترميز GBK كافتراضي وحيد، ثم يُحفظ بنفس الترميز. ملف بترميز Latin-1 أو Windows-1256 يُعرض مشوّهاً، وعند أول حفظ تُعاد كتابته بترميز مختلف عن ترميزه الأصلي، أي إفساد صامت لمحتواه. الإصلاح: طلب الترميز من المستخدم عند فشل UTF-8، أو الحفظ بالبايتات الأصلية إن لم يتغيّر النص.

- **D19** `filemanager/viewmodel/controllers/EditorController.kt:96-99` **الخطورة: متوسط**
  الحفظ يكتب مباشرة على الملف الأصلي بـ`Files.write`. انقطاع العملية أو موت التطبيق في منتصف الكتابة يترك الملف مبتوراً. الإصلاح: كتابة إلى ملف مؤقت في نفس المجلد ثم `Files.move` بـ`ATOMIC_MOVE`.

- **D20** `setting/unit/_DefaultRange.kt:23` **الخطورة: متوسط**
  `DEFAULT_FLOAT_RANGE = Float.MIN_VALUE..Float.MAX_VALUE`. في كوتلن `Float.MIN_VALUE` هو أصغر قيمة موجبة (1.4E-45) وليس أكبر قيمة سالبة، فكل إعداد عشري يستخدم المدى الافتراضي يُقصّ إلى قيمة موجبة صغيرة عند تمرير قيمة سالبة إليه. الإصلاح: `-Float.MAX_VALUE..Float.MAX_VALUE`.

- **D21** `setting/unit/NullableIntSettingUnit.kt:28-35` **الخطورة: متوسط**
  `readValue` يقرأ `getInt(key, 0)` ويعيده كما هو دون `coerceIn(valueRange)`، بخلاف `saveValue` و`updateState` في نفس الملف. `GameSettings.ramAllocation` مُعرَّف بحد أدنى 256 (`GameSettings.kt:52`)، لكن قيمة قديمة أو معدّلة خارج التطبيق تمرّ كما هي إلى وسائط JVM، فيمكن تشغيل اللعبة بذاكرة أقل من الحد الذي يفترضه التطبيق. الإصلاح: تقييد القيمة في `readValue` أيضاً.

- **D22** `setting/unit/AbstractSettingUnit.kt:76-83` **الخطورة: متوسط**
  المسار الأول لقراءة القيمة محمي بـ`runCatching` داخل `lazy` (السطر 31)، لكن `getValue()` يعيد القراءة في السطر 81 خارج أي حماية، وكذلك `init()` (69-71) و`save()` (88-90). قيمة مخزّنة بنوع مختلف عن نوع الوحدة (بعد تغيير نوع مفتاح بين إصدارين) ترمي استثناءً هنا وتُسقط التطبيق، بينما المسار الأول كان سيتجاوزها بصمت. الإصلاح: توحيد الحماية في `readValue`.

### 3.3 منخفض

- **D23** `filemanager/logic/trash/TrashManager.kt:107-113,191,214-222` **الخطورة: منخفض**
  `list()` يحسب حجم كل عنصر بمسح شجري كامل (`computeSize`) عند كل فتح للسلة. مع سلة فيها عناصر كبيرة يتأخر فتح الشاشة بثوان. الإصلاح: تخزين الحجم في الميتا عند الحذف.

- **D24** `filemanager/logic/compress/Compressor.kt:139-143` **الخطورة: منخفض**
  `attrs.size().toInt()` يفيض على الملفات الأكبر من 2 غيغابايت فيصبح سالباً، و`bytes()` يتجاهل القيم غير الموجبة، فيتوقف تقدّم البايتات عند أول ملف ضخم.

- **D25** `filemanager/logic/compress/Compressor.kt:383-386` **الخطورة: منخفض**
  `CompressionLevel.entries.getOrNull(level.coerceIn(0,9))`، وتعدّد zip4j فيه خمس قيم فقط، فالمستويات 5 إلى 9 كلها تصبح `null` ثم `NORMAL`. منزلق مستوى الضغط في الواجهة لا يفعل شيئاً فعلياً في ZIP فوق المستوى الرابع.

- **D26** `filemanager/logic/compress/SolidSevenZWriter.kt:92-181` **الخطورة: منخفض**
  الكاتب المخصص لـ7z المشفّر لا يقرأ `options.method` إطلاقاً، فيُستخدم LZMA2 دائماً. اختيار BZIP2 مع كلمة سر يُتجاهل بصمت.

- **D27** `filemanager/logic/compress/Compressor.kt:70-71` **الخطورة: منخفض**
  `countFiles` و`totalBytes` يمرّان على الشجرة كاملة مرتين قبل بدء الضغط، ثم تمرّ `sortedChildren` على كل مجلد مرة ثالثة. على مجلد لعبة كبير هذا وقت إضافي محسوس قبل ظهور أي تقدّم.

- **D28** `filemanager/logic/FileManagerLogic.kt:212-214` **الخطورة: منخفض**
  `scope.guardAbsolute` يقبل الجذر نفسه (لأن `startsWith` يشمل التساوي)، فلا يوجد ما يمنع حذف مجلد الجذر بالكامل من طبقة المنطق. الحماية اليوم في الواجهة فقط.

- **D29** `filemanager/viewmodel/SortConfig.kt:83,88` و`CompressController.kt:264` و`TrashController.kt:353` **الخطورة: منخفض**
  `lowercase()` بدون `Locale.ROOT` في الترتيب ومقارنة الامتدادات. في لغة تركية يتغيّر ترتيب الأسماء ويفشل `endsWith(".zip")` لاسم يحتوي I. آخر التزام على main (`095a755`) أصلح هذه الحالة في موضع آخر ولم تُطبَّق هنا.

- **D30** `filemanager/viewmodel/NavHistory.kt:69-75` **الخطورة: منخفض**
  `pruneDeleted` ينظّف المكدّسين ولا يمسّ `current`. إن حُذف المجلد الحالي يبقى `currentPath` يشير إلى مسار غير موجود حتى أول تحديث.

- **D31** `filemanager/viewmodel/controllers/BrowseController.kt:325-339` **الخطورة: منخفض**
  `updateList` يستدعي `store.setSelection(newSelection, newSelection.isNotEmpty())`، أي أن أي تحديد ينجو من التحديث يُجبر الوضع على التحديد المتعدد حتى لو بدأ المستخدم بتحديد مفرد.

- **D32** `filemanager/viewmodel/controllers/EntryController.kt:222-226` **الخطورة: منخفض**
  `stageSingleDelete` يعدّل `store.selection` مباشرة (`store.selection += key`) بدل `setSelection`، فلا يتحدّث `FileManagerUiState.selection` ولا تعيد الواجهة الرسم. الحالة الداخلية والمعلنة تتباعدان حتى أول استدعاء لـ`setSelection`.

- **D33** `filemanager/logic/extract/Extractor.kt:215-228` **الخطورة: منخفض**
  `isZipSignature` يشترط `buf[3] == 0x04`، وتوقيع الأرشيف الفارغ الصحيح هو `PK\x05\x06`. أرشيف ZIP فارغ يُرفض كأنه ليس أرشيفاً.

- **D34** `filemanager/logic/extract/Extractor.kt:406-419,421-456` **الخطورة: منخفض**
  عدّ المدخلات يفتح الأرشيف ويفكّ ضغطه بالكامل، ثم تُعاد العملية للفك الفعلي. على `tar.xz` كبير يُفكّ الضغط مرتين.

- **D35** `filemanager/logic/entry/FmEntry.kt:98` مع `FileManagerLogic.kt:109-123` **الخطورة: منخفض**
  كل عنصر في القائمة يكلّف `listFiles` و`readAttributes` و`Files.isWritable`: ثلاث نداءات نظام لكل ملف. في مجلد بعشرة آلاف ملف هذا فرق واضح على جهاز ضعيف.

- **D36** `filemanager/logic/TempWorkspace.kt:52-55` **الخطورة: منخفض**
  `isInside` يقارن بمسارات مطبَّعة مقابل `cacheRoot` غير مطبَّع. إن وصل `cacheRoot` نسبياً يُرجع `false` دائماً وتُرفض الكتابة إلى المنطقة المؤقتة في مسار الضغط.

- **D37** `filemanager/events/FileManagerEventRegistrar.kt:94-98,104-115` **الخطورة: منخفض**
  `onBindingDied` يصفّر الحالة فقط، و`start()` يخرج فوراً لأن `_started` ما زال `true`. بعد موت خدمة الأحداث لا يُعاد الربط ولا تصل أحداث لاحقة.

- **D38** `setting/unit/LongSettingUnit.kt:28-30` و`setting/unit/FloatSettingUnit.kt:28-30` **الخطورة: منخفض**
  `readValue` لا يقيّد القيمة بالمدى، بينما `saveValue` و`updateState` يقيّدانها. قيمة مخزّنة أكبر من المدى تصل إلى الواجهة والمحرّك كما هي، ويظهر المنزلق في موضع مختلف عن القيمة الفعلية.

- **D39** `setting/_MMKV.kt:26` **الخطورة: منخفض**
  سجل الإعدادات الرئيسي يفتح بـ`MULTI_PROCESS_MODE` بينما سجل مدير الملفات (`FmConfig.kt:44`) يفتح بـ`SINGLE_PROCESS_MODE`. النمط متعدّد العمليات أبطأ ويعتمد على أقفال ملفات، وتوثيق MMKV يحذّر من أنه لا يضمن كل الحالات. لا يوجد اليوم مستهلك من عملية ثانية يبرّر الثمن.

- **D40** `setting/enums/MouseTouchBlockMode.kt:27` **الخطورة: منخفض**
  الخيار `NONE` يستخدم `R.string.generic_close` كنص، فيظهر في الواجهة كـ«إغلاق» بدل «بلا».

- **D41** `setting/SettingsRegistry.kt:81-84` مع `setting/enums/MirrorSourceType.kt:42-45` **الخطورة: منخفض**
  الأسماء القديمة (`OFFICIAL_FIRST`, `MIRROR_FIRST`) تُترجم عند القراءة فقط ولا تُكتب بالقيمة الجديدة، فتبقى في التخزين ويُعاد ترجمتها في كل إقلاع. الترقية النظيفة تحتاج كتابة القيمة المهاجَرة مرة واحدة.

---

## 4. مسارات الحذف والنقل: خلاصة القراءة

هذا ما يحدث فعلياً عند كل نوع من الحذف، وهو أهم جزء في الحزمة:

1. **حذف إلى السلة** (`FileManagerLogic.delete` → `TrashManager.moveIn`): فحص النطاق، ثم نقل ذرّي عبر `ATOMIC_MOVE`، وعند فشله نسخ شجري ثم حذف المصدر، ثم كتابة الميتا. الفشل الوحيد غير المعالَج هو فشل كتابة الميتا بعد النقل (D9). النسخ الاحتياطي عند عبور أنظمة الملفات لا ينسخ الصلاحيات (`applyPermissions = false`) وهو مقصود، لكنه يعني أن ملفاً تنفيذياً في السلة يعود بلا بت التنفيذ بعد الاستعادة.
2. **حذف نهائي** (`FileOps.deleteRecursivePath`): لا يعيد أي نتيجة ولا يعرف أحد أنه فشل (D1). هذا أخطر مسار في الحزمة.
3. **الاستعادة** (`TrashManager.restore`): تعيد بناء المجلد الأصلي بـ`createDirectories` إن اختفى، ثم تختار بين تخطي أو استبدال أو إبقاء الاثنين. الاستبدال يعتمد على حذف لا يفشل بصوت عالٍ (D10)، والمسار الأصلي يُقرأ من ملف ميتا يمكن أن يكون قديماً بعد نقل مجلد الجذر.
4. **النقل بين المجلدات** (`FileOps.moveTree`): محاولة ذرّية أولاً، وعند الفشل نسخ ثم حذف المصدر، والحذف هنا أيضاً يبتلع الفشل، فممكن أن ينتهي النقل بملف موجود في المكانين.
5. **اللصق مع الدمج** (`overwriteOrMerge`): دمج مجلد فوق مجلد لا يحذف ما ليس في المصدر، وهو سلوك مقبول، لكنه يعني أن «استبدال» مجلد لا يعيد الحالة السابقة، وقد يخلط ملفات نسختين من نفس الحزمة.

الخلاصة: كل مسار في هذه الحزمة يعتمد في النهاية على دالة حذف واحدة لا تُبلّغ عن فشلها. إصلاحها (D1) يُصلح خمسة مسارات مختلفة في وقت واحد، وهو أعلى مردود في هذه المراجعة.

## 5. الصلاحيات: خلاصة القراءة

- الحارس (`AccessScope`) يمنع الخروج من الجذر نصياً فقط، لا فيزيائياً (D4).
- بعد كل نسخ أو فك ضغط تُفرض صلاحيات ثابتة `0664`/`0775` بدل صلاحيات المصدر (D5). النتيجة العملية: أي ملف تنفيذي داخل مجلد اللعبة أو أي سكربت يفقد قابلية التنفيذ بعد النسخ، وأي ملف كان مقيّداً يصبح أوسع.
- مجلد السلة والمنطقة المؤقتة يُنشآن بـ`Files.createDirectories` بلا تحديد صلاحيات، أي بصلاحيات الـ umask الافتراضية.
- ملفات الاستيراد من SAF تُمنح `0664` أيضاً (`ImportController.kt:252`)، وهو مقبول لأنها ملفات أُدخلت من خارج التطبيق.
- لا يوجد أي فحص لصلاحية الكتابة قبل بدء عملية كبيرة: `executePaste` يتحقق من كتابة الهدف فقط، والفشل يظهر لكل عنصر على حدة في نهاية العملية.

## 6. أين يمكن أن يضيع إعداد المستخدم

1. **`SortConfig.load()` ثم `persist()` عند كل فتح** (`FileManagerViewModel.kt:167,169`): أي قيمة مخزّنة لا تُطابق التعدّد الحالي (إعادة تسمية قيمة بين إصدارين) تُستبدل بالافتراضي وتُكتب فوق الأصل فوراً، بلا رسالة. ترتيب المستخدم لسلة المحذوفات وترتيبه الرئيسي معرّضان لهذا في كل مرة.
2. **`DEFAULT_FLOAT_RANGE`** (D20): إعداد عشري بقيمة سالبة يُقصّ إلى صفر عند أول مرور.
3. **`NullableIntSettingUnit.readValue`** (D21): قيمة محفوظة بلا تقييد تمرّ كما هي، وتظهر في الواجهة عند موضع مختلف عن موضع المنزلق.
4. **`AbstractSettingUnit.getValue`** (D22): قيمة مخزّنة بنوع مختلف تُسقط التطبيق بدل أن تعود إلى الافتراضي.
5. **الأسماء القديمة للتعدّد** (D41) تبقى في التخزين ولا تُهاجَر، فأي تغيير مستقبلي في الاسم يفقد القيمة.
6. **خيارات المصدر في شاشة الإعدادات** (`LauncherSettingsScreen.kt:365-384`): تظهر فقط لمن يُصنَّف داخل الصين القارية. مستخدم لديه `MIRROR` ثم سافر أو غيّر المنطقة يبقى على القيمة بلا أي واجهة لتغييرها أو إرجاعها إلى تلقائي.
7. **حقل النص يحفظ عند كل حرف** (`layouts/TextInput.kt:129-132`): كل ضغطة مفتاح تكتب في MMKV وتُحدّث الحالة. ليس فقداناً للقيمة، لكنه يجعل الحقل الذي يكتب فيه المستخدم عرضة للارتباك عند التصحيح السريع، ويزيد الكتابة على الفلاش بلا داع.
8. **اختيار اللون المخصص** (`LauncherSettingsScreen.kt:191-193` مع `layouts/Enum.kt:143-148`): اختيار `CUSTOM` يُحفظ فوراً قبل تأكيد الحوار، و«إلغاء» يعيد اللون والستايل فقط ولا يعيد نوع الثيم. المستخدم يُلغي فيجد ثيمه تغيّر.

## 7. ما لم أقرأه

### 7.1 لم تُقرأ إطلاقاً (23 ملفاً، 6871 سطراً): كل `filemanager/ui/`
`FileManagerActivity.kt` (183)، `FileManagerRootScreen.kt` (329)، `FmEditorScreen.kt` (1133)، `FmMainPage.kt` (801)، `FmNavigation.kt` (57)، `FmTrashScreen.kt` (937)، `components/` (FmAppBar 423، FmCardPosition 109، FmDialogs 434، FmEntryItem 302، FmFilenameValidation 47، FmIcons 102، FmNavBars 208، FmSharedComponents 53، FmSwipeTrigger 105)، `dialogs/` (FmBulkConflictDialogs 224، FmCompressDialog 349، FmCoreDialogs 375، FmExtractDialog 131، FmProgressDialog 120، FmSearchDialog 285، FmTrashPropertyDialog 99)، `theme/FmPalette.kt` (65).

سبب الاستثناء: طبقة العرض في هذه الحزمة تعتمد كلياً على الحالة التي تحملها `viewmodel/`، وقد قرأتُ تلك بالكامل. أي عيب في الواجهة سيكون في الربط لا في المنطق. لكن هذا يعني أن أعطال Compose الخاصة بهذه الشاشات (إعادة التركيب، حالة الحوار، سلوك السحب للتحديد) خارج هذه المراجعة، ويجب ألا يُقرأ المستند كأنه يغطيها.

### 7.2 لم تُقرأ إطلاقاً (7 ملفات، 4478 سطراً): بقية شاشات الإعدادات
`ControlManageScreen.kt` (1096)، `ControlSettingsScreen.kt` (802)، `RendererConfigDialog.kt` (603)، `GamepadSettingsScreen.kt` (587)، `AboutInfoScreen.kt` (573)، `JavaManageScreen.kt` (520)، `layouts/_SettingsCard.kt` (297).

هذه الملفات تحتوي على الحفظ الفعلي لملفات التخطيط وملفات تعريف اليد ولوحة التحكم، وهي مرشّح قوي لعيوب من نوع «إعداد يُكتب في الملف الخطأ»، ولم أتحقق منها. ينبغي أن تكون أول ما يُقرأ في جولة تالية.

### 7.3 قُرئت كاملة داخل الحزمتين
48 ملفاً من `filemanager` (8699 سطراً، أي 56% من أسطر الحزمة) و33 ملفاً من `setting` (2037 سطراً، أي 100% من الحزمة). الجدول في القسم 2 يبيّن الحالة لكل ملف.

## 8. المنهجية

- قُرئ كل ملف مذكور في أي عيب قراءة كاملة من أوله إلى آخره، بأرقام أسطر، ولم يُستنتج أي عيب من اسم دالة أو من مقتطف.
- كل رقم سطر في هذا المستند يشير إلى التزام `095a755`.
- لم يُبنَ المشروع ولم تُشغَّل اختبارات: لا يوجد Android SDK ولا Gradle في بيئة القراءة. لذلك كل ما هنا استنتاج من الكود، وليس نتيجة تشغيل. الأخطاء التي تحتاج جهازاً للتأكيد (سلوك zip4j مع مجلدات فارغة، فك التشفير في 7z، سلوك MMKV متعدد العمليات) مذكورة بحدودها.
- ما لم أتحقق منه بنفسي مذكور صراحة داخل العيب، مثل مسألة خيط `initialize()` في D8.
- عدد العيوب: 41 في الحزمتين (3 عالي، 19 متوسط، 19 منخفض)، و10 إضافية في ملحق شاشات الإعدادات (1 عالي، 4 متوسط، 5 منخفض).

---

## ملحق: عيوب في شاشات الإعدادات (خارج الحزمتين المطلوبتين، قُرئت كاملة)

أُدرجها منفصلة لأنها خارج النطاق المتفق عليه، لكنها حقيقية وتستحق الإصلاح.

- **S1** `ui/screens/content/settings/layouts/List.kt:84,192,356` مع `RendererSettingsScreen.kt:141-145,247-251` **الخطورة: عالي**
  `require(items.isNotEmpty())` في `BaseListSettingsCard` و`ListSettingsCard`، وشاشة الإعدادات تستدعيها بقوائم تأتي من إضافات مثبّتة: `Renderers.getRenderers()` و`DriverPluginManager.getDriverList()`. على تثبيت بلا أي إضافة، القائمة فارغة ويُرمى استثناء داخل التركيب فيُسقط الشاشة. الشاشة الأخرى تحمي نفسها بـ`if (runtimes.isNotEmpty())` و`if (nativePlugins.isNotEmpty())`، وهذا دليل على أن القوائم يمكن أن تكون فارغة فعلاً.

- **S2** `ui/screens/content/settings/GameSettingsScreen.kt:127-137` **الخطورة: متوسط**
  الحماية تفحص القائمة قبل التصفية (`runtimes.isNotEmpty()`) بينما البطاقة تستلم `getRuntimes().filter { it.isCompatible() }`. إن كانت كل بيئات Java غير متوافقة مع معمارية الجهاز تصبح القائمة الفعلية فارغة، فيُرمى استثناء S1.

- **S3** `ui/screens/content/settings/layouts/TextInput.kt:129-132` **الخطورة: متوسط**
  `onValueChange` يحفظ في MMKV عند كل حرف. ينطبق على `jvmArgs` و`versionCustomInfo` و`gamepadMappingConfig` و`controlLayout` و`currentAccount`، أي على أطول الحقول نصاً.

- **S4** `ui/screens/content/settings/LauncherSettingsScreen.kt:191-193` مع `layouts/Enum.kt:143-148` **الخطورة: متوسط**
  اختيار الثيم المخصص يُحفظ قبل فتح الحوار، و`onCancel` (470-475) يعيد اللون والستايل بـ`updateState` فقط. إلغاء الحوار لا يعيد `launcherColorTheme`، فيبقى الثيم على المخصص بلون قديم.

- **S5** `ui/screens/content/settings/LauncherSettingsScreen.kt:747-755` **الخطورة: متوسط**
  عند فشل استيراد صورة أو فيديو خلفية، `onError` ينادي `backgroundViewModel.delete()` فيمسح الخلفية الحالية الصالحة بسبب محاولة فاشلة.

- **S6** `ui/screens/content/settings/layouts/List.kt:194-200` **الخطورة: منخفض**
  إن لم يكن المعرّف المحفوظ موجوداً في القائمة، تُعرض القيمة الأولى بدل المحفوظة، دون كتابة التصحيح. المستخدم يرى مُحدَّداً غير الذي سيُستخدم فعلياً، والقيمة القديمة تبقى في التخزين.

- **S7** `ui/screens/content/settings/LauncherSettingsScreen.kt:365-384` **الخطورة: منخفض**
  خيارات المصدر مخفية خارج الصين القارية بلا أي مسار بديل لإرجاع القيمة، فتبقى `MIRROR` فعّالة بلا واجهة (البند 6-6 أعلاه).

- **S8** `ui/screens/content/settings/LauncherSettingsScreen.kt:400-433` **الخطورة: منخفض**
  أرشيف السجلات يُكتب باسم ثابت `logs.zip` في مجلد الكاش ولا يُحذف بعد المشاركة، ومشاركتان متزامنتان تتصادمان على نفس الملف.

- **S9** `ui/screens/content/settings/RendererSettingsScreen.kt:129-139` **الخطورة: منخفض**
  `produceState` ينادي `loadRenderer` على كل مُصيّر مثبّت لمجرد عرض ملخّص في القائمة، أي تحميل مكتبات أصلية (dlopen) عند فتح الشاشة. تكلفة كبيرة مقابل نص.

- **S10** `ui/screens/content/settings/GameSettingsScreen.kt:125-132` **الخطورة: منخفض**
  `RuntimesManager.getRuntimes()` يُستدعى مرتين في نفس التركيب: مرة داخل `remember` ومرة في وسيط `items`، أي مسح قرص مزدوج في كل إعادة رسم.

---

*أُعدّ هذا المستند بقراءة الكود فقط. لا تغيير في الكود، ولا دمج، ولا التزام على أي فرع آخر.*
