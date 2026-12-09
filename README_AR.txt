رفيق AI - مشروع Android Studio

محتويات المشروع:
- app/src/main/assets/index.html: نسخة تطبيق الويب المرفقة مع صور الشخصيات.
- MainActivity.java: شاشة Android WebView مع دعم JavaScript وتخزين المحادثات وطلب إذن الميكروفون.
- AndroidManifest.xml: صلاحيات الإنترنت والميكروفون.

طريقة إنشاء APK:
1) فك ضغط RafiqAI_Android_Project.zip.
2) افتح Android Studio واختر Open ثم مجلد RafiqAI_Android.
3) انتظر Gradle Sync. إذا طلب Android Studio تثبيت Android SDK Platform 35 فوافق.
4) من القائمة Build اختر Build Bundle(s) / APK(s) ثم Build APK(s).
5) بعد نجاح البناء ستجد الملف غالبًا في:
   app/build/outputs/apk/debug/app-debug.apk
6) انقل APK إلى هاتف Android وثبّته. قد تحتاج للسماح بالتثبيت من هذا المصدر.

ملاحظات مهمة:
- يلزم اتصال إنترنت لأن المحادثة المبنية على الخدمات الخارجية تحتاج الإنترنت.
- عند استخدام المكالمة الصوتية سيطلب Android إذن الميكروفون.
- يعتمد رد الدردشة النصي والصوتي على خدمات Supabase وGemini الموجودة في صفحة HTML؛ تغليف الصفحة داخل APK لا ينشئ مفاتيح API أو خادمًا بديلًا.
- اختبر المكالمات الصوتية على هاتف حقيقي وبنسخة WebView حديثة.
- هذا مشروع Android Studio قابل للبناء، وليس APK جاهزًا للتثبيت.
