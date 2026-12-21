# صَمْلَة - مشروع iOS

التطبيق هنا غلاف (WKWebView) يعرض ملف Web/index.html. ضع أيقونتك image_2.png داخل مجلد Web.

## الطريقة 1: عندك Mac
1. brew install xcodegen
2. xcodegen generate
3. افتح Samla.xcodeproj في Xcode، وفي Signing & Capabilities اختر Team (حسابك المجاني يكفي).
4. وصّل الآيفون، فعّل Developer Mode من الإعدادات > الخصوصية والأمان، ثم اضغط Run.

## الطريقة 2: بدون Mac (ملف IPA)
1. ارفع هذا المجلد على مستودع GitHub.
2. من تبويب Actions شغّل Build IPA وحمّل Samla.ipa من Artifacts.
3. ثبّته بـ Sideloadly أو AltStore بحسابك في Apple (الحساب المجاني ينتهي توقيعه بعد 7 أيام).

## ملاحظات
- تسجيل الدخول بجوجل لا يعمل داخل WKWebView، استخدم البريد وكلمة المرور.
- مكتبات Firebase وChart.js تُحمَّل من الإنترنت، فالمزامنة والرسم يحتاجون اتصالاً.
