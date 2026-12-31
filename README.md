# WASEL Android — Starter 0.1.0

واجهة أولية لتطبيق مراسلة Android باسم واصل.

## ما الموجود الآن؟
- مشروع Android أصلي باستخدام Kotlin وJetpack Compose.
- واجهة رئيسية عربية باتجاه RTL تلقائياً حسب إعدادات Compose/النظام.
- قائمة محادثات تجريبية وشاشة محادثة محلية توضيحية.
- اعتماد مكتبة Google Nearby Connections كبداية لتطوير الاتصال القريب.

## ما الذي لم يُنفذ بعد؟
هذه نسخة تأسيسية وليست تطبيق مراسلة جاهزاً للنشر:
- الحسابات العامة وتسجيل الدخول.
- مزامنة الرسائل عبر الإنترنت وقاعدة بيانات خلفية.
- تخزين الرسائل محلياً بصورة دائمة.
- إرسال الملفات والمكالمات.
- التشفير من طرف إلى طرف.
- اكتشاف الأجهزة والاتصال بها فعلياً عبر Nearby Connections.
- ترحيل الرسائل عبر عدة أجهزة (Mesh).

## فتح المشروع
1. فك ضغط الملف.
2. افتح المجلد في Android Studio.
3. استخدم JDK 17 أو ما يوصي به Android Studio.
4. نفّذ Gradle Sync.
5. شغّل التطبيق على جهاز Android أو محاكي.

## ملاحظات تطوير مهمة
- لا تضع مفاتيح Firebase أو أسرار الخادم داخل مستودع عام.
- قبل تفعيل Nearby Connections أضف تدفق طلب أذونات Android runtime حسب إصدار النظام.
- لا تعتبر الرسالة مرسلة نهائياً إلا بعد تأكيد الاستلام من الطرف الآخر.
- Nearby Connections لا توفر اتصالاً عالمياً بذاتها؛ الاتصال البعيد يحتاج الإنترنت أو بنية اتصال خارجية.

## Version 0.2 — Account UI shell
- Added Arabic account screen with phone, email, and username method selectors.
- Added register/login mode and basic client-side field checks.
- Authentication is NOT connected to a backend yet. The screen deliberately tells the user that Firebase setup and verification are required; it does not create fake accounts.
- Next: create a Firebase project, register the Android package `com.wasel.app`, add `google-services.json`, configure Firebase Authentication providers, then implement real OTP/email/password flows and backend profile records.
