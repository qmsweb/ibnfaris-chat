# chat.ibnfaris.com

واجهة المحادثة الرسمية لـ «ابن فارس» — مساعد ذكي متخصص في علوم اللغة العربية.

موقع ثابت (بدون بناء) يُنشر عبر GitHub Pages على النطاق `chat.ibnfaris.com`.

## البنية

- `index.html` — صفحة المحادثة (واجهة مطابقة لصفحة ابن فارس في روافد).
- `assets/css` — تنسيقات الهوية (`ibn-faris.css`) وإعدادات المحادثة.
- `assets/js` — منطق المحادثة (`ibn-faris.js`) وتسجيل الدخول عبر Google (`rawafid-auth.js`) وإعدادات الخدمة (`ibn-faris-config.js`).
- `fonts` — خطوط ثمنية (Thmanyah Sans/Serif).
- `sw.js` — تخزين مؤقت للشعار والخطوط.

## الخدمات الخلفية

- المحادثة: دالة Supabase `ibn-faris-chat` في المشروع `veydmfljebzqwrolvuhe`.
- المصادقة: Supabase Auth بمزوّد Google فقط (لا بريد/كلمة مرور).
- يجب أن يكون النطاق `https://chat.ibnfaris.com` مضافًا في:
  - `ALLOWED_ORIGINS` داخل دالة `ibn-faris-chat`.
  - قائمة Redirect URLs في إعدادات Supabase Auth.

## التحديث

عدّل الملفات ثم: `git commit && git push origin main` — ينشر GitHub Pages التغيير تلقائيًا.
