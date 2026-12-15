# خطوة بخطوة: أبليكيشن أندرويد

ده مشروع أندرويد جاهز (Capacitor)، فيه نفس التطبيق اللي على الويب وبيشتغل من غير إنترنت.
البيانات بتتحفظ على الموبايل نفسه، وتقدر تعمل نسخة احتياطية من صفحة الإعدادات.

## المطلوب على اللابتوب (مرة واحدة)

1. نزّل **Node.js** (نسخة 20 أو أحدث) من nodejs.org
2. نزّل **Android Studio** من developer.android.com/studio وافتحه مرة واحدة عشان يكمّل تنزيل الـ SDK

## تطلع APK تجرّبه على موبايلك

افتح Terminal جوه فولدر المشروع واكتب:

```
npm install
npx cap sync android
npx cap open android
```

هيفتح Android Studio. استنى لحد ما Gradle يخلص (أول مرة بياخد كام دقيقة)، وبعدين من القايمة:
**Build ← Build App Bundle(s) / APK(s) ← Build APK(s)**

الملف هيطلع في:
`android/app/build/outputs/apk/debug/app-debug.apk`

ابعته لموبايلك وافتحه. لو الموبايل طلب، وافق على «التثبيت من مصادر غير معروفة».

أو وصّل الموبايل بكابل USB، وفعّل «USB debugging» من خيارات المطوّر، ودوس ▶ Run في Android Studio.

## عشان ترفعه على جوجل بلاي

1. اعمل حساب مطوّر على play.google.com/console (رسوم مرة واحدة 25 دولار)
2. في Android Studio: **Build ← Generate Signed App Bundle / APK ← Android App Bundle**
3. اعمل **keystore** جديد واحفظه هو والباسورد في مكان أمان. لو ضاع، مش هتقدر تنزّل تحديثات لنفس الأبليكيشن تاني.
4. ارفع ملف `.aab` اللي هيطلع في Play Console، وكمّل بيانات الصفحة: الوصف، والصور، وسياسة الخصوصية، وتقييم المحتوى.
   - الحسابات الشخصية الجديدة لازم تعمل اختبار مغلق مع 12 شخص على الأقل لمدة 14 يوم قبل النشر للكل.
5. في كل تحديث زوّد `versionCode` في `android/app/build.gradle`

## بيانات الأبليكيشن

- الاسم: خطوة بخطوة
- الـ Package ID: `com.khatwa.habits` (لو عايز تغيّره، غيّره **قبل** أول رفع على جوجل بلاي، في `capacitor.config.json` وفي `android/app/build.gradle`)
- الأيقونة: `icon-512.png` (دي كمان مقاس الأيقونة المطلوب في جوجل بلاي)

## لو عدّلت في التصميم

عدّل في `www/index.html` وبعدين اكتب `npx cap sync android` وابني تاني.

## نسخة الآيفون

مشروع الآيفون جاهز في فولدر `ios`. بناؤه لازم يتم على **جهاز ماك** عليه **Xcode** (مجاني من App Store).

1. على الماك: نزّل Node.js وXcode، وافتح Xcode مرة ووافق على الشروط.
2. افتح Terminal في فولدر المشروع واكتب:
   ```
   npm install
   npx cap sync ios
   npx cap open ios
   ```
3. في Xcode: من الشمال اختار **App** ← تبويب **Signing & Capabilities** ← فعّل **Automatically manage signing** واختار حساب Apple بتاعك في **Team**.
   لو ظهر خطأ إن الـ Bundle Identifier مستخدم، غيّره لحاجة خاصة بيك، زي `com.abdullah.khatwa`.
4. وصّل الآيفون بالكابل، واختاره من فوق، ودوس ▶ Run.
5. على الآيفون: **الإعدادات ← عام ← VPN وإدارة الجهاز** ← اختار حسابك ← **Trust**.
   ولو طلب **Developer Mode**: الإعدادات ← الخصوصية والأمان ← Developer Mode ← تشغيل، والموبايل هيعمل ريستارت.

- بحساب Apple مجاني: الأبليكيشن بيشتغل 7 أيام وبعدين لازم تعمل Run تاني من Xcode.
- بحساب Apple Developer المدفوع (99 دولار في السنة): يشتغل سنة كاملة، وتقدر تبعته لحد عن طريق TestFlight، أو ترفعه على App Store من **Product ← Archive**.
