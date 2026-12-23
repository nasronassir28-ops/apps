# إعداد Firebase لنظام التفعيل (مرة واحدة، من الهاتف)

افتح https://console.firebase.google.com واختر مشروع **vet-assistant-dz**.

1. **قاعدة البيانات:** من القائمة اختر *Build ثم Firestore Database*، اضغط *Create database*، اختر وضع **Production**، وموقعاً قريباً (مثل europe-west)، ثم *Enable*.
2. **القواعد:** في Firestore افتح تبويب **Rules**، احذف كل ما فيه والصق محتوى الملف `firestore.rules`، ثم **Publish**.
3. **المصادقة:** *Build ثم Authentication ثم Get started*، وفي *Sign-in method* فعّل:
   - **Anonymous**
   - **Google** (اختر بريدك للدعم ثم Save)
4. **النطاق المسموح لصفحة الإدارة:** *Authentication ثم Settings ثم Authorized domains ثم Add domain* وأضف `nasronassir28-ops.github.io`.

بعدها: افتح صفحة الإدارة `.../admin/` وادخل بحساب nasronassir28@gmail.com.

## إن لم تعمل صفحة الإدارة
إن ظهر خطأ `api-key-not-valid` أو `requests-from-referer-are-blocked`، فمفتاح الـAPI مقيّد بتطبيق أندرويد فقط. افتح Google Cloud Console ثم *APIs & Services ثم Credentials*، وعدّل المفتاح (Browser key أو Android key) ليسمح بتطبيقات الويب أو أزل القيد، مع إبقاء Identity Toolkit وCloud Firestore ضمن الواجهات المسموحة.
