# ADB Control Desktop

بديل حر ومفتوح المصدر برنامج **ADB Control** (Windows)، مبني بواجهة سطح مكتب
حديثة على **Tauri 2 + WebKitGTK** مع نواة **Rust**، ويعتمد على أداة `adb` الرسمية من
Google (Apache‑2.0).

> 🔗 **نسخة أندرويد:** https://github.com/aelrased/adb-control-android

> الحالة: **MVP** قابل للتشغيل — إدارة التطبيقات، التثبيت والاستخراج، لقطات الشاشة،
> Logcat، وطرفية ADB. التصميم مستوحى من البرنامج الأصلي دون نسخ أي أصول أو أيقونات.

---

## ✨ الميزات (MVP)

- **اكتشاف الأجهزة**: USB وWi‑Fi (`adb connect IP:5555`) مع عرض الطراز وحالة الاتصال.
- **معلومات الجهاز**: الماركة، الطراز، إصدار أندرويد، API، المعمارية، البطارية، الرقم التسلسلي.
- **قائمة التطبيقات** مع: الاسم الحقيقي، أيقونة التطبيق الأصلية، اسم الحزمة، الإصدار، النوع (نظام/مستخدم)، الحالة (مفعّل/معطّل).
- **أيقونات وأسماء حقيقية** عبر تطبيق مساعد صغير (Bridge) يُثبَّت على الجهاز عند الطلب،
  تماماً كأسلوب ADB AppControl الأصلي. تُقرأ الأيقونات على الجهاز بالتوازي، وتُحزَم في
  ملف ZIP واحد يُسحب مرة واحدة ويُخزَّن محلياً.
- **تصفية وبحث فوري** + عدّادات لكل فئة + تحديد متعدد وتحديد الكل.
- **إجراءات جماعية**:
  - تعطيل / تفعيل (`pm disable-user` / `pm enable`)
  - حذف للمستخدم (`pm uninstall --user 0`)
  - **استعادة المحذوف** (`pm install-existing --user 0`) من قائمة الإجراءات أو من تبويب **«محذوفة»**
    الذي يعرض كل الحزم المحذوفة للمستخدم 0 والقابلة للاستعادة.
  - **حذف نهائي لتطبيقات النظام** (`pm uninstall-system-updates` + `am force-stop` +
    `pm uninstall --user 0`) مع تحذير أحمر قبل التنفيذ. إزالة نسخة `/system` نفسها تتطلب روت؛
    بدون روت يبقى التطبيق محذوفاً للمستخدم 0 فقط.
  - **تصنيف UDADB‑NG** مضمّن (موصى به / متقدم / خبير / غير آمن) يظهر تحت اسم كل حزمة،
    ويُنبّه عند الحذف النهائي إذا كانت التطبيقات المحددة خطرة.
  - مسح البيانات (`pm clear`)
  - حفظ/استخراج APK (`pm path` + `adb pull`) إلى `~/Downloads/adb-appcontrol-apks`
    - اسم الملف بنفس نمط ADB AppControl: `اسم التطبيق (اسم-الحزمة) [v.الإصدار].apk`
    - تطبيق App Bundle (مقسّم) → ملف `.apks` واحد يحوي **ملفات APK الأصلية كما هي**
      (base.apk + split_*.apk بأسمائها الأصلية ودون إعادة ضغط)
- **تثبيت APK** عبر منتقي ملفات أصلي: `.apk` أو `.apks`/`.xapk` (يُستخدم
  `adb install -r` أو `adb install-multiple -r` تلقائياً).
- **إدارة الصلاحيات لتطبيق واحد**: زر **«الصلاحيات»** يفتح قائمة صلاحيات التطبيق
  (المطلوبة/التثبيت/التشغيل) مع حالة كل صلاحية، بحث، ومرشّح «الممنوحة فقط».
  - تبديل صلاحيات **التشغيل (Runtime)** منحاً وسحباً عبر `pm grant` / `pm revoke`،
    مع تمييز الصلاحيات **الخطرة** واسم المجموعة.
  - **«منح الكل» / «سحب الكل»** لكل صلاحيات التشغيل دفعة واحدة (مع تأكيد قبل السحب).
  - صلاحيات التثبيت تظهر **للقراءة فقط**؛ ويُرفض فتح التطبيقات المحذوفة للمستخدم 0.
- **نسخة احتياطية ZIP**: زر **«نسخة ZIP»** ينشئ `backup-<التاريخ>.zip` في
  `~/Downloads/adb-appcontrol-backups` يحتوي مجلداً لكل تطبيق بملفات APK الأصلية
  (دون إعادة ضغط) + ملف `backup.json` بالبيانات الوصفية. يمكن تثبيت النسخة لاحقاً
  من زر «تثبيت APK» باختيار ملف ZIP (يُثبّت كل تطبيق على حدة).
- **Presets**: زر **«حفظ Preset»** يحفظ **كل تطبيقات التبويب الحالي** تلقائياً
  (مثل «المفعّلة» أو «النظام» أو «المعطّلة») إذا لم تحدد تطبيقات يدوياً، أو
  التطبيقات المحددة فقط عند وجود تحديد جزئي. يُقترح اسم بنفس نمط البرنامج الأصلي:
  `<اسم الجهاز>_[<المرشّح>]_YYYY-MM-DD_HH_MM_SS` ووصف تلقائي.
  - رأس الملف من برنامجنا:
    `# Preset created in ADB Control`، العدد، التاريخ (`YYYY-MM-DD_HH:MM:SS`)،
    ثم وصف مثل `Onn onn. 4K Streaming Box Enabled applications`.
  - الصيغة متوافقة للقراءة مع البرنامج الأصلي (تعليقات `#` + أسماء حزم).
  - عند الحفظ من «الكل» تُضاف تعليقات توضّح حالة كل تطبيق:
    **Enabled applications / Disabled applications / Uninstalled applications**،
    مع بقاء الملف قابلاً للقراءة كقائمة حزم عادية.
  - زر **«تحميل Preset»** يقرأ الملف ويحدد تطبيقاته الموجودة على الجهاز تلقائياً.
  - الملفات تُحفظ في `~/Downloads/adb-appcontrol-presets` وقابلة للمشاركة.
- **لقطة شاشة** إلى `~/Pictures/ADB AppControl`.
- **Logcat** (آخر 300 سطر) داخل لوحة الطرفية.
- **طرفية ADB مدمجة** لتنفيذ أوامر شل على الجهاز.
- **تكامل CleanYourTV**: زر «CleanYourTV» يستخدم **488 ملف تعريف مضمّن داخل البرنامج** (بدون إنترنت) من
  [Gathin23/cleanyourtv](https://github.com/Gathin23/cleanyourtv)، يطابق ملف الجهاز
  تلقائياً (مثل Mi Box S/MIBOX4)، مع زر تحديث اختياري للقوائم، ثم يعطّل الحزم أو يستعيدها عبر `pm disable-user` /
  `pm enable` — بدون حذف أي تطبيق.
- **إعادة تشغيل** الجهاز من الشريط الجانبي.
- **الذاكرة ومدير العمليات**: شريط **RAM** حيّ (المستخدم / الإجمالي بالميغابايت) يتحدّث كل 15 ثانية،
  وزر **مدير العمليات** يعرض العمليات مرتّبة حسب الذاكرة مع إمكانية إيقاف تطبيق عبر `am force-stop`،
  وزر **إغلاق التطبيقات** يوقف كل تطبيقات المستخدم العاملة دفعة واحدة، مع حماية تطبيقات النظام
  والمشغّل (Launcher) ولوحة المفاتيح والتطبيق المساعد.
- **نافذة Console منفصلة**: طرفية ADB كبيرة (زر ⤢ بجانب «طرفية ADB») مع أوامر سريعة جاهزة،
  سجل أوامر بالأسهم ↑/↓، نسخ المخرجات، ومسح بـ `Ctrl+L`.
- **مبدّل اللغة عربي/إنجليزي** داخل البرنامج (زر `English` / `العربية` في الشريط العلوي):
  يُحفظ الاختيار في `localStorage`، ويقلب اتجاه الواجهة RTL/LTR، ويترجم القوائم والأزرار
  ورسائل الإجراءات. النصوص غير المترجمة تعود للعربية تلقائياً.
- واجهة **داكنة RTL** بنفس روح البرنامج الأصلي (شريط جانبي، تبويبات، جدول، شريط إجراءات).

---

## 🪟 البناء على ويندوز (Windows 10/11)

المتطلبات:

1. **Rust (MSVC)** — من [rustup.rs](https://rustup.rs): اختر `x86_64-pc-windows-msvc`.
2. **Visual Studio Build Tools 2022** مع حزمة **Desktop development with C++**.
3. **WebView2 Runtime** (مثبّت مسبقاً في Windows 11، ومتوفر تلقائياً في التحديثات).
4. **لا تحتاج تثبيت Android Platform Tools**: `adb.exe` الرسمي (Google، Apache‑2.0)
   **مضمّن** داخل نسخة ويندوز في `src-tauri/platform-tools/` ويُحزم مع المثبّت.

```powershell
cd adb-control-desktop
powershell -ExecutionPolicy Bypass -File .\windows.ps1
# أو للتشغيل مباشرة بعد البناء:
powershell -ExecutionPolicy Bypass -File .\windows.ps1 -Run
```

النواتج:

```
src-tauri\target\release\adb-appcontrol.exe
src-tauri\target\release\bundle\nsis\ADB Control Windows_0.1.0_x64-setup.exe
src-tauri\target\release\bundle\msi\ADB Control Windows_0.1.0_x64_en-US.msi
```

### كيف يجد البرنامج adb على ويندوز؟

بالترتيب:

1. متغير البيئة `ADB_PATH`.
2. المسار المحفوظ من زر **«⚙️ تحديد adb»** داخل البرنامج
   (`%APPDATA%\adb-appcontrol\config.json`).
3. **المضمّن**: `platform-tools\adb.exe` بجوار الملف التنفيذي أو في مجلد الموارد.
4. `%LOCALAPPDATA%\Android\Sdk\platform-tools\adb.exe`.
5. `%USERPROFILE%\AppData\Local\Android\Sdk\platform-tools\adb.exe`.
6. `C:\platform-tools\adb.exe`.
7. `adb` من `PATH`.

كل استدعاءات adb تُشغَّل بـ `CREATE_NO_WINDOW` حتى لا تظهر نوافذ سوداء تومض.

### مسارات الحفظ على ويندوز

| النوع | المسار |
|---|---|
| APK / .apks | `%USERPROFILE%\Downloads\adb-appcontrol-apks` |
| لقطات الشاشة | `%USERPROFILE%\Pictures\ADB AppControl` |
| الكاش (أيقونات) | `%LOCALAPPDATA%\adb-appcontrol` |
| الإعدادات | `%APPDATA%\adb-appcontrol\config.json` |

> التطبيق المساعد `bridge.apk` مضمّن في الملف التنفيذي ويعمل كما هو على أندرويد،
> لذلك لا تحتاج إلى أي أدوات إضافية على ويندوز.

### لماذا لم ننسخ مجلد `adb` من ADB AppControl؟

مجلد `ADBAppControl-1.8.6\adb` يحتوي:

| الملف | المصدر | قرارنا |
|---|---|---|
| `adb.exe` + `AdbWinApi.dll` + `AdbWinUsbApi.dll` | Google (Apache‑2.0) | ✅ نستخدم نسخة **رسمية أحدث** من Platform Tools |
| `fastboot.exe` | Google (Apache‑2.0) | ⏳ لم يُضمَّن (fastboot في خطة M4) |
| `acupdate.exe` | CyberCat (خاص) | ❌ ليس لنا ولا يجوز إعادة توزيعه |
| `com.cybercat.acbridge.apk` | CyberCat (خاص) | ❌ بديلنا مفتوح المصدر: `bridge/` |

كما أن النسخة التي بحوزتك جاءت بجانبها حزمة `SETUP_lNSTALLER_(KEY.3132).zip`
مشبوهة، لذا لا يُنصح بالاعتماد على أي ملف تنفيذي منها.

الملفات المضمّنة موثّقة بالـ SHA‑256 في
`src-tauri/platform-tools/NOTICE.txt`.

### ما الذي يُحزم فعلاً في نسخة ويندوز؟

| الملف داخل المثبّت | الملكية | الترخيص |
|---|---|---|
| `adb-appcontrol.exe` | كودنا | GPL‑3.0 |
| `platform-tools\adb.exe` | Google | Apache‑2.0 |
| `platform-tools\AdbWinApi.dll` | Google | Apache‑2.0 |
| `platform-tools\AdbWinUsbApi.dll` | Google | Apache‑2.0 |
| `platform-tools\NOTICE.txt` | نحن | — |
| `bridge.apk` (مضمّن داخل exe) | كودنا (من `bridge/`) | GPL‑3.0 |

**غير مضمّن إطلاقاً:** `acupdate.exe`، `com.cybercat.acbridge.apk`، أي ملف من
توزيعة ADB AppControl الأصلية. إعدادات الموارد موجودة في
`src-tauri/tauri.windows.conf.json` فقط، فلا تدخل هذه الملفات في حزمة لينكس.

> لا يُدعم البناء المتقاطع من لينكس إلى ويندوز؛ ابنِ النسخة على ويندوز نفسه
> (MSVC + WebView2) كما هو موضح أعلاه.

**مشكلة عدم ظهور الجهاز عبر USB؟** فعّل `USB debugging`، وثبّت *Google USB Driver*
من SDK Manager إن لزم، أو استخدم الاتصال اللاسلكي: أدخل `IP:5555` في الشريط العلوي
(يشترط أن يكون التلفزيون والكمبيوتر على نفس الشبكة وتفعيل Network debugging).

## 📋 المتطلبات

| المكوّن | الإصدار |
|---|---|
| Rust | ≥ 1.77 (مُختبر على 1.96) |
| Node.js | غير مطلوب (الواجهة ثابتة، لا bundler) |
| WebKitGTK | 4.1 + `libgtk-3` + `libsoup-3` |
| adb | Android Platform Tools |

على Debian/Ubuntu/PikaOS:

```bash
sudo apt install adb libwebkit2gtk-4.1-dev libgtk-3-dev libsoup-3.0-dev \
                 build-essential pkg-config libssl-dev
```

> حزمة `.deb` الجاهزة مبنية على Ubuntu 22.04 لتعمل على Ubuntu 22.04+ و Linux Mint 21+
> و Debian 12+ (glibc ≥ 2.35)، وتوصي بحزمة `adb` تلقائياً عند توفرها في المستودعات.

### صلاحيات USB (مرة واحدة)

```bash
sudo usermod -aG plugdev $USER
echo 'SUBSYSTEM=="usb", ATTR{idVendor}=="18d1", MODE="0666", GROUP="plugdev"' \
  | sudo tee /etc/udev/rules.d/51-android.rules
sudo udevadm control --reload-rules && sudo udevadm trigger
```

ثم على الجهاز: `Settings → About → Build number ×7` ← `Developer options ← USB debugging`.

---

## 🚀 التشغيل

```bash
cd adb-control-desktop/src-tauri
cargo run
```

أو باستخدام Tauri CLI:

```bash
cd adb-control-desktop
cargo tauri dev
```

### تشخيص

```bash
ADBAC_DEBUG=1 cargo run   # يطبع كل أوامر adb وعدد الحزم على stderr
ADB_PATH=/path/to/adb cargo run  # تحديد مسار adb مختلف
```

### البناء للإصدار

```bash
cd adb-control-desktop
cargo tauri build
# النواتج: src-tauri/target/release/adb-appcontrol
# والحزم:  target/release/bundle/deb/*.deb و *.AppImage
```

---

## 🧱 البنية

```
adb-control-desktop/
├── src-tauri/
│   ├── Cargo.toml
│   ├── build.rs
│   ├── tauri.conf.json          # نافذة، أمان، حزم
│   ├── capabilities/default.json# صلاحيات core + dialog
│   ├── assets/bridge.apk        # التطبيق المساعد (مضمّن في الملف التنفيذي)
│   ├── icons/
│   └── src/main.rs              # كل أوامر Tauri + منطق adb
├── windows.ps1                  # بناء وتشغيل نسخة ويندوز (NSIS + MSI)
├── install.sh                   # تثبيت نسخة لينكس في قائمة التطبيقات
├── bridge/                      # مصدر التطبيق المساعد (Java، بدون Gradle)
│   ├── AndroidManifest.xml
│   ├── src/com/adbappcontrol/bridge/MainActivity.java
│   └── build.sh
└── ui/
    ├── index.html               # الهيكل (RTL/LTR)
    ├── style.css                # الثيم الداكن
    ├── i18n.js                  # الترجمة العربية/الإنجليزية وقت التشغيل
    └── app.js                   # الحالة والتفاعل
```

### كيف تعمل الأيقونات؟

1. عند الضغط على **«أيقونات التطبيقات»** يُثبَّت `bridge.apk` على الجهاز (ويُحدَّث تلقائياً
   إذا تغيّر `versionCode`).
2. يقرأ التطبيق المساعد `PackageManager` بعدة خيوط متوازية، ويضغط كل أيقونة PNG مرة واحدة،
   ثم يحزمها مع `_apps.json` داخل `icons.zip` في
   `/sdcard/Android/data/com.adbappcontrol.bridge/files/`.
3. ينتظر المضيف علامة `icons.zip` بأمر `adb shell` واحد (بدون polling)، ثم يسحب الملف
   الواحد ويفكّه إلى `~/.cache/adb-appcontrol/icons/<serial>/`.
4. الواجهة تطلب كل الأيقونات باستدعاء واحد (`get_icons`) وتخزّنها في الذاكرة لكل جهاز.

> يظهر على شاشة التلفزيون إطار أسود لثوانٍ أثناء القراءة. التطبيق المساعد يبقى مثبتاً
> لتحديث الأيقونات لاحقاً، ويمكن حذفه من إعدادات التلفزيون.

### بناء التطبيق المساعد

```bash
cd bridge
./build.sh     # يحتاج build-tools;34.0.0 و platforms;android-34
# الناتج: src-tauri/assets/bridge.apk (مضمّن تلقائياً عند cargo build)
```

### اختبار سريع بدون واجهة

```bash
cd src-tauri
cargo run -- --selftest 10.0.0.88:5555
# → تم استيراد <عدد الأيقونات> أيقونة وبيانات <عدد التطبيقات> تطبيقاً

cargo run -- --kill-all 10.0.0.88:5555
# → stopped N apps  (النظام والمشغّل ولوحة المفاتيح محميّة)
```

**المبدأ الأمني**: لا يُستخدم shell تفاعلي ولا يُمرَّر أي إدخال مستخدم داخل نص أمر. الأوامر
المركّبة (مثل `pm grant …; getprop …` وحلقة انتظار `icons.zip`) نصوص ثابتة مبنية من ثوابت
البرنامج فقط، بينما يمرّ كل استدعاء ADB عبر `Command::new("adb").args([...])` مع التحقق من
اسم الحزمة (`[A-Za-z0-9._]`)، لذلك لا توجد ثغرة حقن أوامر عبر أسماء الحزم.

الأوامر المتاحة في الـ backend:

```
check_adb, list_devices, connect_device, disconnect_device, device_info,
list_apps, app_action, extract_apk, install_apk, screenshot, logcat,
reboot, run_command
```

---

## ❓ لماذا يخرج ملف `.apks` بدل APK واحد؟

معظم تطبيقات أندرويد الحديثة تُنشَر كـ **Android App Bundle**، فيثبّت الجهاز
مجموعة أجزاء (Split APKs):

```
base.apk                    # الكود والموارد الأساسية
split_config.arm64_v8a.apk  # مكتبات المعمارية
split_config.xxhdpi.apk     # موارد الشاشة
split_config.ar.apk         # اللغة
```

هذه الأجزاء **لا يمكن دمجها بمجرد ضغطها** في APK واحد صالح، لأن كل جزء يحمل
`AndroidManifest` وتوقيعاً خاصاً. لذلك يحفظها البرنامج في أرشيف `.apks` واحد
(نفس صيغة SAI / APKMirror Bundles) ويستخدمه عند التثبيت عبر `adb install-multiple`.

الأرشيف يُبنى بنسخ ملفات الجهاز الأصلية حرفياً (تخزين بدون ضغط) وبأسمائها
الأصلية، تماماً كما يفعل ADB AppControl؛ فلا يُعاد توقيعها ولا تتغيّر بايتاتها.
وعند تعذّر السحب المباشر من `/data/app` (أندرويد 11+) ينسخ البرنامج مجلد التطبيق
إلى `/storage/emulated/0` ثم يسحبه ويحذف النسخة المؤقتة.

يمكنك أيضاً تمرير الأجزاء الأربعة يدوياً لمنتقي الملفات، وسيثبّتها البرنامج معاً.

## 🗺️ خريطة الطريق

| المرحلة | الميزات |
|---|---|
| **M1 (الحالية)** | الجهاز، التطبيقات، تعطيل/تفعيل/حذف/مسح، تثبيت/استخراج APK، لقطة، Logcat، طرفية |
| M2 | أيقونات التطبيقات الحقيقية (سحب APK + استخراج الأيقونة)، أحجام التطبيقات والبيانات والكاش |
| M3 | تكامل **scrcpy** (بث الشاشة والتحكم) + تسجيل |
| M4 | **fastboot** (إعادة تشغيل، تفليش) + وضع الطوارئ |
| M5 | نسخ احتياطي/استعادة كامل، بروفايلات Debloat جاهزة، إدارة الصلاحيات |
| M6 | تحديثات داخلية عبر GitHub Releases، حزم Flatpak/AppImage، دعم تعدد الأجهزة |
| M7 | ترجمة كاملة (عربي/إنجليزي/تركي) + ثيمات |

---

## ⚖️ الترخيص والاعتمادات

- كود هذا المشروع: **GPL‑3.0‑or‑later**.
- [Tauri](https://tauri.app) — MIT / Apache‑2.0.
- [Android Platform Tools](https://developer.android.com/tools/releases/platform-tools) — Apache‑2.0.
- [Universal Android Debloater NG](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation) — GPL‑3.0‑or‑later (قائمة تصنيف الحزم UDADB مضمّنة في `src-tauri/assets/uad_lists.json`، مع `NOTICE-uad.txt`).
- [scrcpy](https://github.com/Genymobile/scrcpy) (خطة M3) — Apache‑2.0.
- التصميم مستوحى من **ADB AppControl** (CyberCat) لكنه إعادة تنفيذ مستقلة:
  لا يُستخدم أي كود أو أصول أو أيقونات من البرنامج الأصلي.
- أيقونة التطبيق رسم أصلي (PIL) لرأس روبوت أندرويد بأسلوب Android 16:
  *The Android robot is reproduced or modified from work created and shared by
  Google and used according to terms described in the Creative Commons 3.0
  Attribution License.* Android is a trademark of Google LLC.

> هذا المشروع غير مرتبط رسمياً بـ ADB AppControl أو CyberCat.
