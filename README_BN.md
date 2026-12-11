# My Auto Slot — Android Starter Project

এটি Infinity Slot-এর ছবির ডান পাশের UI-কে রেফারেন্স ধরে বানানো একটি **ডেমো Android অ্যাপ**।

## কী আছে
- কালো/গাঢ় সবুজ ড্যাশবোর্ড
- Profile / Login / PDFs / Slots ট্যাব
- Demo profile যোগ করার সুবিধা
- সাতটি workflow ধাপের UI
- নিচে status panel

## গুরুত্বপূর্ণ সীমাবদ্ধতা
এটি এখন UI prototype। এটি IVAC-এ লগইন, OTP পড়া, বুকিং, PDF জমা বা পেমেন্ট করে না। OTP, অ্যাকাউন্ট ও পেমেন্টের মতো সংবেদনশীল কাজ ব্যবহারকারীর নিজস্ব নিয়ন্ত্রণে রাখার জন্যই বাস্তব সাইটে স্বয়ংক্রিয় প্রবেশ/বুকিং যুক্ত করা হয়নি।

## Android Studio-তে চালানোর নিয়ম
1. ZIP ফাইলটি Extract করুন।
2. Android Studio খুলে **Open** নির্বাচন করুন।
3. Extract করা `MyAutoSlot_Android` ফোল্ডারটি নির্বাচন করুন।
4. Gradle Sync শেষ হতে দিন (ইন্টারনেট লাগতে পারে, কারণ Android dependencies ডাউনলোড হবে)।
5. ফোনে USB debugging চালু করে Run চাপুন, অথবা Build > Build Bundle(s) / APK(s) > Build APK(s) নির্বাচন করুন।

## প্রয়োজন
- Android Studio (সাম্প্রতিক সংস্করণ)
- JDK 17
- Android SDK 35
