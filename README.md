# খরচের খাতা — Android অ্যাপ

GitHub নিজেই APK বানিয়ে দেবে। আপনার কম্পিউটারে Android Studio লাগবে না।

## প্রথমবার

1. GitHub-এ একটা নতুন **private** repo খুলুন (যেমন `khoroch-app`)।
2. এই ফোল্ডারে টার্মিনাল খুলে:

   ```bash
   git init
   git add .
   git commit -m "Khoroch app"
   git branch -M main
   git remote add origin https://github.com/<আপনার-username>/khoroch-app.git
   git push -u origin main
   ```

3. repo-র **Actions** ট্যাবে যান — "Build APK" চলতে শুরু করবে (৫–৮ মিনিট)।
4. সবুজ ✓ হলে run-এ ঢুকুন → নিচে **Artifacts** → **khoroch-apk** ডাউনলোড করুন।
5. zip খুলে `khoroch-vN.apk` ফোনে পাঠান, ইনস্টল করুন ("Unknown sources" অনুমতি দিন)।

## পরে কিছু বদলাতে চাইলে

`www/index.html` বদলান, তারপর:

```bash
git add .
git commit -m "update"
git push
```

নতুন APK আবার Actions-এ পাবেন। পুরনো অ্যাপের উপরেই ইনস্টল হবে, ডেটা থাকবে।

হাতে চালাতে চাইলে: Actions → Build APK → **Run workflow**।

## ফাইলগুলো কী

| ফাইল | কাজ |
|---|---|
| `www/index.html` | পুরো অ্যাপ (এটাই বদলাবেন) |
| `www/fonts/` | বাংলা ফন্ট, অফলাইনে চলার জন্য |
| `android/` | Android প্রজেক্ট (সাধারণত হাত দিতে হবে না) |
| `.github/workflows/build-apk.yml` | GitHub-এ APK বানানোর নিয়ম |

## মনে রাখবেন

- ব্রাউজারের পুরনো খরচ নিজে থেকে আসবে না: ব্রাউজারে **ক্যাটাগরি → ব্যাকআপ / রিস্টোর → কপি**, তারপর অ্যাপে পেস্ট করে **রিস্টোর**।
- অ্যাপে "ফাইলে সেভ করুন" চাপলে share মেনু আসবে — Drive / Files / WhatsApp-এ রাখতে পারবেন।
- `android/app/debug.keystore` হলো অ্যাপের সাইনিং চাবি। এটা মুছবেন না — মুছলে নতুন APK পুরনোর উপর ইনস্টল হবে না।
- এটা নিজের ব্যবহারের APK। Play Store-এ দিতে আলাদা release সাইনিং লাগবে।
