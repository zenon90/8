# Zenon 90

مشروع منصة Zenon — واجهة عربية متجاوبة مع Firebase، ومجلدات صفحات بروابط نظيفة.

## الملفات التي تضيفها بنفسك
- `hero.jpg` في جذر المستودع: صورة الترحيب.
- `fav.jpg` في جذر المستودع: أيقونة الموقع.
- `audio.mp3` في جذر المستودع: ملف الموسيقى.

## تشغيل ونشر
1. ارفع محتويات المشروع إلى مستودع GitHub.
2. راجع `assets/firebase-config.js` وتأكد من إعدادات مشروع Firebase.
3. من Firebase Console فعّل Email/Password وGoogle، وفعّل Apple بعد إعداد Apple Developer.
4. انسخ قواعد `firebase.rules` إلى Firestore Rules و`storage.rules` إلى Storage Rules بعد مراجعتها.
5. أضف نطاق موقعك إلى Authorized domains في Firebase Authentication.
6. للنطاقات النظيفة مع GitHub Pages تُستخدم مجلدات الصفحات مثل `/updates/`. إذا أردت حذف الشرطة النهائية أو دعم إعادة كتابة عامة، استخدم Vercel أو Cloudflare Pages؛ GitHub Pages لا يدعم إعداد rewrites عام مثل خوادم الاستضافة.
7. لتوليد APK افتح Actions ثم Build Zenon APK. بعد اكتمال البناء نزّل artifact، ولإصدار عام أنشئ Tag ليُنشر APK في Releases.

## تنبيهات مهمة قبل الإنتاج
- لا تضع كلمات مرور أو مفاتيح Gemini الخاصة في ملفات الواجهة. خزّن Gemini API key في خادم/وظيفة Cloud Functions مع حدود استخدام ومصادقة.
- واجهة المساعدة الحالية تعرض نقطة ربط جاهزة؛ لم يتم توصيل Gemini لأن ذلك يحتاج خادماً وسياسة استخدام.
- تسجيل Google وApple يحتاج إعداد OAuth في Firebase. تسجيل Apple يحتاج إعداد Apple Developer وليس اختيار حساب الجهاز تلقائياً على كل المتصفحات.
- نظام Zenon SSO المعروض كبوابة أولية ينشئ Client ID فقط. لا تستخدمه للمصادقة الحقيقية قبل بناء OAuth Authorization Code + PKCE وخادم token/verification وتسجيل redirect URIs.
- قواعد Firebase المرفقة نقطة بداية وليست تدقيقاً أمنياً. راجع صلاحيات الكتابة، حدود الملفات، والتحقق من ملكية الحسابات قبل إطلاق الموقع.
- صلاحية حذف حساب Firebase Auth لا يمكن تنفيذها بأمان من الواجهة؛ يجب إضافة Cloud Function موثقة لإدارة الحذف والحظر.
- أمان الحسابات: لا تعتمد على البريد وحده لتحديد دور المالك في الإنتاج. استخدم Firebase custom claims يضبطها خادم موثوق.
