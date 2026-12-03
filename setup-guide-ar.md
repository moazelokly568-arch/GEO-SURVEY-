# ربط نسختك بـ Firebase و Worker الخاصين بيك

النسخة دي مش متصلة بأي سيرفر أو حساب لأحمد سمير. شغالة محلياً كضيف. عشان تفعّل الحسابات والـ AI بتاعك:

## 1) Firebase (الحسابات والبيانات)
1. ادخل console.firebase.google.com واعمل مشروع جديد باسمك.
2. Build > Authentication > Get started، فعّل Email/Password و Google.
3. Authentication > Settings > Authorized domains: ضيف دومينك (مثال: moazelokly568-arch.github.io). ده سبب فشل التسجيل عندك قبل كده.
4. Build > Firestore Database: Create database.
5. Project settings > Your apps > Web (</>): انسخ apiKey و authDomain و projectId و appId.
6. افتح geo-config.js وحطهم في firebase:{...}.
7. مهم: اكتب Firestore Rules تمنع أي حد يقرأ/يكتب بيانات غيره، وإلا الحماية بتفضل على المتصفح بس.

## 2) الذكاء الاصطناعي
- بدون سيرفر: افتح تبويب الإدارة (كلمة سر المالك)، واضغط "إعدادات AI" من القائمة وحط مفتاح Groq/OpenRouter/Gemini بتاعك. المفتاح بيتخزن على جهازك بس.
- بسيرفر: اعمل Cloudflare Worker يمرر الطلبات لمزود الـ AI ويتحقق من توكن Firebase، وحط رابطه في workerUrl في geo-config.js. لما تحط workerUrl التطبيق بيستخدمه بدل المفتاح المباشر.

## 3) اختياري
- whatsapp: رقمك بصيغة دولية بدون + (لأزرار التواصل).
- channelUrl: رابط قناتك.

## 4) استرجاع التجربة والاشتراك لاحقاً
- window.GD_OPEN_ACCESS في index.html: false يرجع نظام الاشتراك (ولازم تفك التعليق عن trial-3days-guard.js).
- window.GD_GUEST_MODE: false يرجع شاشة تسجيل الدخول الإجبارية.
