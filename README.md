# LOLita Android — Starter 0.1.0

واجهة أولية لأندرويد مبنية بـ Kotlin وJetpack Compose، بتصميم أسود وأبيض.

## الموجود حاليًا
- شاشة رئيسية باسم LOLita.
- شريط تنقل سفلي: الرئيسية، اكتشف، نشر، الرسائل، حسابي.
- بطاقات تجريبية في موجز الفيديو.
- زر إعجاب يعمل محليًا أثناء تشغيل التطبيق.
- نصوص عربية وواجهة داكنة.

## غير الموجود بعد
هذه نسخة واجهة أولية وليست شبكة اجتماعية مكتملة:
- لا يوجد تشغيل فيديو فعلي أو رفع ملفات.
- لا توجد حسابات أو قاعدة بيانات أو رسائل حقيقية.
- المحتوى الظاهر تجريبي.

## البناء
1. افتح المجلد في Android Studio على كمبيوتر.
2. انتظر Gradle Sync.
3. شغّل التطبيق على جهاز أندرويد أو محاكي.

المتطلبات: Android Studio حديث، JDK 17، Android SDK 35.
Application ID: `com.lolita.app`
Min SDK: 26
Version: 0.1.0


## Build APK using GitHub Actions (phone-only workflow)
1. Create a GitHub repository and upload the contents of this ZIP to its `main` branch.
2. Open the repository's **Actions** tab.
3. Select **Build LOLita APK** and tap **Run workflow** (or wait for the first push build).
4. When the run completes, open it and download the `LOLita-debug-apk` artifact.
5. Extract the downloaded artifact ZIP to get `app-debug.apk`.
