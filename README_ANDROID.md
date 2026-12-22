# نور القرآن — Android / Google Play

هذا المشروع يحول نسخة PWA إلى تطبيق Android مستقل يعتمد على WebView ويضم ملفات الويب داخل التطبيق.

## إعدادات النشر
- Application ID: `com.saadjoji.nourquran`
- Version: `1.0.0` / Version Code `1`
- Compile SDK: 36
- Target SDK: 36
- Min SDK: 23
- App name: نور القرآن

## بناء AAB
افتح مجلد المشروع في Android Studio حديث يدعم API 36، ثم:
1. انتظر Gradle Sync.
2. اختر `Build > Generate Signed Bundle / APK`.
3. اختر `Android App Bundle`.
4. أنشئ **Keystore خاص بك** واحتفظ بنسخة احتياطية منه خارج المشروع.
5. اختر `release` ثم Build.
6. ملف AAB سيظهر عادة في `app/build/outputs/bundle/release/`.

### مهم
لا ترفع ملف الـkeystore إلى GitHub أو تشاركه مع أي شخص. Google Play App Signing يمكنه إدارة مفتاح توقيع التطبيق بعد رفع أول نسخة.

## Google Play
من 31 أغسطس 2026، التطبيقات الجديدة والتحديثات يجب أن تستهدف Android 16 / API 36 أو أعلى. هذا المشروع مضبوط على targetSdk 36.

## قبل النشر
- ضع رابط سياسة الخصوصية في Play Console.
- أكمل Data safety حسب البيانات الفعلية التي يجمعها التطبيق.
- أضف صور الهاتف وFeature Graphic.
- اختبر تسجيل الدخول/الصوت/الروابط الخارجية/مواقيت الصلاة على جهاز حقيقي.
- ارفع AAB إلى Internal testing أولاً.
