<div align="center">

# 🌱 Habit Tracker

**A private, offline-first streak tracker for building better habits.**
No accounts. No servers. Your data stays on your phone.

[![Build APK](https://github.com/YOUR_USERNAME/habit-tracker/actions/workflows/android.yml/badge.svg)](https://github.com/YOUR_USERNAME/habit-tracker/actions/workflows/android.yml)
[![Web preview](https://github.com/YOUR_USERNAME/habit-tracker/actions/workflows/pages.yml/badge.svg)](https://YOUR_USERNAME.github.io/habit-tracker/)

[⬇️ Download APK](../../releases/latest) · [🌐 Live web preview](https://YOUR_USERNAME.github.io/habit-tracker/)

</div>

---

## ✨ Features

| | |
|---|---|
| ⏱️ **Live streak timer** | Progress ring toward your next milestone |
| 🕒 **Timeline** | Every start, reset and beaten urge, with optional notes on triggers |
| 🗓️ **28-day heatmap** | See your consistency at a glance |
| 🏆 **Goals & badges** | 1, 3, 7, 14, 30, 60, 90, 180 and 365 days |
| 🆘 **Urge helper** | Guided breathing, a 2-minute countdown and quick tips |
| 📊 **Stats** | Best streak, average streak, urges beaten |
| 🔒 **App lock** | 4-digit PIN and a neutral app name |
| ☁️ **Google Drive backup** | Automatic, private, restores after reinstall |
| 🌐 **Bangla + English** | Switch any time. Light, dark and auto themes |

## 🔐 Privacy

- All data is stored **locally** on the device.
- Drive backups go to the app’s hidden **`appDataFolder`** (scope `drive.appdata`). The app cannot see any of your other Drive files, and nobody else can read the backup.
- The PIN is never uploaded.
- No analytics, no ads, no tracking.

## 📲 Install

1. Open the [latest release](../../releases/latest) on your phone.
2. Download `HabitTracker.apk` and allow “Install unknown apps” when asked.

## 🚀 Publish it yourself (GitHub)

1. Create a repo named `habit-tracker`, push this folder to `main`.
2. **Settings → Pages → Source: GitHub Actions** (web preview deploys automatically).
3. The **Build Android APK** workflow runs on every push. Grab the APK from the run’s *Artifacts*.
4. To make a public release: `git tag v1.0.0 && git push --tags`. The APK is attached to the release.

## ☁️ Enable Google Drive backup (one-time setup)

1. In [Google Cloud Console](https://console.cloud.google.com/) create a project and enable the **Google Drive API**.
2. Configure the **OAuth consent screen** and add the scope `.../auth/drive.appdata`. Add yourself as a test user (or publish the app).
3. Create a fixed signing key once (so the SHA-1 never changes):
   ```bash
   keytool -genkey -v -keystore debug.keystore -alias androiddebugkey \
     -storepass android -keypass android -keyalg RSA -keysize 2048 -validity 10000 \
     -dname "CN=Android Debug,O=Android,C=US"
   keytool -list -v -keystore debug.keystore -alias androiddebugkey -storepass android | grep SHA1
   base64 -w0 debug.keystore   # macOS: base64 -i debug.keystore
   ```
4. Create two OAuth client IDs:
   - **Android**: package `com.habit.tracker` + the SHA-1 from step 3
   - **Web application**: copy its client ID
5. Add these **repository secrets** (Settings → Secrets and variables → Actions):
   - `GOOGLE_WEB_CLIENT_ID`: the Web client ID
   - `DEBUG_KEYSTORE_BASE64`: the base64 output from step 3
6. Re-run the workflow. In the app: **Settings → Connect Google Drive**.

> Do not commit `debug.keystore`. It is already in `.gitignore`.

## 🧱 Tech

Plain HTML/CSS/JS in `www/` · [Capacitor](https://capacitorjs.com/) 6 for the Android wrapper · Google Drive REST API (`appDataFolder`) · GitHub Actions for builds.

```
www/index.html            the whole app
capacitor.config.json     app id, name, Google scopes
.github/workflows/        android.yml (APK) · pages.yml (web preview)
```

Run locally: `npm install && npm run serve` → http://localhost:8080

## 🇧🇩 সংক্ষেপে বাংলায়

প্রাইভেট স্ট্রিক ট্র্যাকার। সব ডেটা আপনার ফোনেই থাকে, কোনো সার্ভার নেই। গুগল ড্রাইভে অটো ব্যাকআপ হয়, তাই অ্যাপ ডিলিট করে আবার ইনস্টল করলেও ডেটা ফিরে পাবেন। ইনস্টলের জন্য **Releases** থেকে `HabitTracker.apk` নামান। গুগল ড্রাইভ সেটআপের ধাপগুলো উপরে ইংরেজিতে দেওয়া আছে।
