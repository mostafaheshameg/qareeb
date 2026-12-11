# قريب (Qareeb)

شات بلوتوث أوفلاين. بيشتغل من غير إنترنت ومن غير واي فاي ومن غير أي شبكة — الأجهزة اللي حواليك بتظهر لوحدها وتبدأ تكلمها على طول.

Offline Bluetooth mesh chat for Android. No internet, no Wi-Fi, no accounts, no servers.

## المميزات / Features

- اكتشاف أوتوماتيك للأجهزة القريبة عبر Bluetooth LE — من غير أي إعداد.
- شات فردي + قنوات جروب.
- ترحيل متعدد القفزات (multi-hop relay): الرسالة توصل للي بعيد عن طريق الأجهزة اللي في النص.
- شغال أوفلاين ١٠٠٪ من أول فتحة.
- واجهة عربية RTL افتراضية (ويمكن تغيير اللغة من الإعدادات — 35 لغة).
- متوافق بالبروتوكول مع تطبيق bitchat على iOS/macOS.
- خدمة أمامية (foreground service) تخلي الشات شغال في الخلفية.

## المتطلبات

- أندرويد 8.0 (API 26) أو أحدث، مع Bluetooth LE.
- إذن البلوتوث + إذن الموقع (أندرويد بيطلب الموقع لمسح البلوتوث على الإصدارات القديمة).

## التحميل

APK من صفحة الإصدارات: `releases` (arm64-v8a).

## البناء من السورس

```bash
export ANDROID_HOME=/path/to/android-sdk   # platform 37.0 + build-tools 37.0.0
./gradlew :app:assembleRelease
```

المشروع بيحتاج JDK 21 و Gradle 9.6.1 (الـwrapper موجود).

## الرخصة والفضل

«قريب» مبني على [bitchat-android](https://github.com/permissionlesstech/bitchat-android) — رخصة GPL-3.0. ملف الرخصة الأصلي موجود في `LICENSE.md`، والتفاصيل في `NOTICE.md`.
