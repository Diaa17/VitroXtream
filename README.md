# VitroXtream

**Vitro Xtream 1.1.1** — مشغل IPTV عربي لسطح مكتب ويندوز (Windows 10/11 x64) بواجهة داكنة عصرية، يجمع البث المباشر والأفلام والمسلسلات في تطبيق واحد.

## التحميل
- أحدث إصدار: [الإصدار 1.1.1](https://github.com/Diaa17/VitroXtream/releases/tag/v1.1.1)
- المثبّت للجدد: `VitroXtream-Setup-1.1.1.exe`
- حزمة التحديث: `VitroXtream-1.1.1-update.zip`
- ملف التحديث: `latest.json`

## المكونات مفتوحة المصدر والتراخيص
Vitro Xtream تطبيق مغلق المصدر، ويستخدم المكونات التالية دون تعديلها عبر ربط ديناميكي (DLLs وإضافات) قابلة للاستبدال:

- **Qt 6.12.0** (Qt6Core وQt6Gui وQt6Widgets وQt6Network وQt6Svg والإضافات) — LGPL-3.0-only.
- **libVLC 3.0.21** (VideoLAN) — LGPL-2.1-or-later.
- **خط Almarai** — SIL Open Font License 1.1.
- مكتبات MinGW-w64/GCC التشغيلية وملفات Qt المساعدة (D3Dcompiler_47 وopengl32sw) — تجد إشعاراتها في ملفات SPDX الخاصة بـ Qt وفي مجلد `licenses`.

نصوص التراخيص الكاملة وإشعارات حقوق النشر وروابط المصدر متاحة داخل التطبيق من **الإعدادات ← حول التطبيق والتراخيص**، وفي مجلد `licenses\` المرفق مع المثبّت وحزمة التحديث.

- Qt source: https://download.qt.io/official_releases/qt/6.12/6.12.0/submodules/
- VLC 3.0.21 source: https://download.videolan.org/pub/videolan/vlc/3.0.21/vlc-3.0.21.tar.xz

Qt and VLC are trademarks of their respective owners. Vitro Xtream is not affiliated with or endorsed by The Qt Company, VideoLAN, or the Almarai project.

## إخلاء المسؤولية
لا يستضيف هذا التطبيق أو يوفر أي محتوى IPTV؛ جميع القنوات والأفلام والمسلسلات تأتي من مزوّد الخدمة الذي يضبطه المستخدم، ويتحمل المستخدم مسؤولية الالتزام بالقوانين وشروط الخدمة.


## الملكية وتتبّع النسخ

الكود المصدري لتطبيق Vitro Xtream ملكية خاصة لضياء إسماعيل (© 2026) وغير منشور. كل عملية بناء تحمل معرّف Canary فريدًا (Build ID) يظهر في **الإعدادات ← حول التطبيق والتراخيص** ويُسجَّل في `BUILD-INFO.json` بجانب التطبيق. لا يُرسل التطبيق هذا المعرّف أو أي بيانات أخرى تلقائيًا.
