# يلا يا بسنت ذاكري ألماني — تحويله لتطبيق أندرويد (APK)

## المطلوب على الكمبيوتر (مرة واحدة)
1. Node.js (نسخة 18 أو أحدث): https://nodejs.org
2. Android Studio: https://developer.android.com/studio

## الخطوات
افتح Terminal جوه فولدر المشروع واكتب:

    npm install
    npx cap add android
    npx cap sync
    npx cap open android

في Android Studio:
- استنى لحد ما Gradle يخلص.
- من القائمة: Build > Build Bundle(s) / APK(s) > Build APK(s)
- هيطلعلك ملف app-debug.apk، ابعته لبسنت على واتساب.

## على موبايل بسنت
- تفتح الملف وتسمح بـ "تثبيت من مصدر غير معروف".
- أول ما تضبط المنبه هتوافق على الإشعارات.

## المنبه
المنبه هنا بيتسجل كإشعار في النظام، فبيرنّ حتى لو التطبيق مقفول.
على أندرويد 12 وأحدث ممكن تحتاج تفعّل صلاحية "Alarms & reminders" للتطبيق من إعدادات الموبايل.
نطق "اصحي يا حلوفة" بالصوت بيشتغل جوه التطبيق وهو مفتوح؛ والإشعار بيعرض النص بنغمة الموبايل.

## آيفون
محتاج جهاز Mac وحساب Apple Developer (99$ في السنة).

## بدون Android Studio: بناء الـ APK أونلاين على GitHub (مجاني)
1. اعمل حساب على github.com وأنشئ Repository جديد (فرع main).
2. ارفع كل ملفات المشروع (بما فيهم فولدر .github).
3. من تبويب Actions اختار "Build APK" ثم Run workflow.
4. بعد دقايق افتح التشغيل الناجح ونزّل الملف yalla-basant-apk من Artifacts، وجواه الـ APK.
