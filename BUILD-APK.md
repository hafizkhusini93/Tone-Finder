# How to Build an Android APK from ToneFinder Pro

This folder is **ready to turn into a real Android `.apk`** using either method below.

## Method 1: Easiest — PWABuilder (No Coding, No Android Studio)
1. Upload this entire folder to **GitHub Pages** or drag it onto **[app.netlify.com/drop](https://app.netlify.com/drop)** to get an `https://` link.
2. Open **[pwabuilder.com](https://www.pwabuilder.com/)** and paste your live link.
3. Click **Package for stores → Android → Generate Package**.
4. Download the generated **`.apk`** file and install it on your Android phone (or share with friends!).

## Method 2: Capacitor + Android Studio (PC / Mac)
1. Install Node.js and Android Studio.
2. Inside this folder, run:
   ```bash
   npm install @capacitor/core @capacitor/cli @capacitor/android
   npx cap add android
   npx cap sync android
   npx cap open android
   ```
3. In Android Studio, click **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
