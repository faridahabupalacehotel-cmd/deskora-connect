# Deskora Connect 0.4.0

واجهة عربية تجمع بدء الاتصال بالعملاء المثبتين، وحفظ الأجهزة والبحث، وإدارة الملفات وSSH.

## الحزم والمتطلبات

| الحزمة | المتطلبات |
|---|---|
| Windows x86 | Windows 10 فأحدث، مع Qt5/PyQt5 للتوافق مع 32 بت |
| Windows x64 | Windows 10 1809 فأحدث أو Windows 11، مع Qt6/PySide6 |
| Linux DEB / tar.gz | x86_64 وUbuntu 22.04 فأحدث أو Debian متوافق، glibc 2.35 فأحدث وبيئة رسومية |
| Mac Intel / Apple silicon | macOS 26 فأحدث؛ DMG مستقل لكل معمارية |
| Android APK | تطبيق Java مستقل، minSDK26 / Android8، targetSDK36 |

تُثبَّت برامج Deskora/RustDesk وAnyDesk وTeamViewer وWindows App منفصلة، وتُستكمل المصادقة والموافقة وجلسة التحكم داخل العميل المختار. على Mac يستخدم AnyDesk وTeamViewer المسار اليدوي؛ اختصار RDP المباشر في نسخ الكمبيوتر خاص بويندوز. قد تتطلب تطبيقات الهاتف الخارجية Android أحدث؛ Windows App الحالي يحتاج Android11 فأحدث.

نسخ الكمبيوتر تتضمن Python وQt، وتستخدم OpenSSH لوظائف SSH/SFTP. نسخة Android تنفذ FTP وFTPS وSFTP وSSH داخل التطبيق، مع منتقي مستندات النظام وحد 256MiB لكل ملف، وبصمة مضيف SSH صريحة وكلمات مرور في الذاكرة أثناء الاتصال. تُنزَّل تحديثات Connect يدويًا.

## المصدر الموافق والبناء

الأرشيفان في جذر المستودع مستقلان؛ تتثبت وصفات GitHub Actions من بصمتهما قبل فكهما وتشغيلهما.

- مصدر الكمبيوتر `DeskoraConnect-0.4.0-source.zip`: `30dc4a3ab5d715899ca52098632c0e76d1b0e2d374371bec7b5ee6747965f7b5`
- مصدر Android `DeskoraConnect-0.4.0-android-source.zip`: `00d509d5bae47fb65a0d36cd017c6e19bf9d5528490584365e78b15f91aa3846`
- APK الإصدار الموقّع `DeskoraConnect-0.4.0-android.apk`: `280bf39cb9efb62f4b397b48bfb91a3ab5a0d0dfb07003281551117be013b929`

وصفة `connect-installers.yml` تبني الأنظمة المكتبية الخمسة على مضيفيها الأصليين. تختبر `connect-native-validation.yml` حزم Linux وMac المصححة. تبني `android-installers.yml` APK من المصدر، وتختبر ART والواجهة والتثبيت والإزالة على محاكيات API28 وAPI36، ثم تفحص نفس APK الموقّع المخصص للتسليم. تستخدم الوصفات المضيفات القياسية في المستودع العام. راجع نتيجة كل تشغيل وتقاريره لمعرفة الاختبارات المنفذة فعلًا.

## التوقيع والتراخيص

حزم Windows دون شهادة Authenticode. حزم Mac بتوقيع ad-hoc، دون Developer ID أو Apple Notarization. APK موقّع بمفتاح إصدار Android مستقل، وتتحقق الوصفة من توقيعه ومطابقة محتواه للنسخة المبنية؛ تُحفظ مفاتيح الإصدار خارج المصدر والمستودع.

مصدر Connect تحت AGPL-3.0-only، مع إشعارات المكونات وتراخيصها داخل المصدر والحزم. جلسات التحكم الحقيقية بين جهازين والهاتف المادي تتطلب تحققًا مستقلًا؛ الاختبارات الموثقة تستخدم بيانات وخوادم محلية مؤقتة ومحاكيات مملوكة للاختبار.

الموقع: https://deskora-remote.com/connect/

مكتبة الشروحات: https://deskora-remote.com/tutorials/
