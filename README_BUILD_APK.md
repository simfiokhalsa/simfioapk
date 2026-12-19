# How to Build Your Simfio Studio `.apk` for Free (Zero Coding Needed)

## Option 1: Free Cloud APK Build via GitHub Actions (No Android Studio Needed!)
1. Go to **github.com** and create a free repository (e.g., `simfio-studio-app`).
2. Upload all files from this folder (including the `.github` folder).
3. Open the **Actions** tab in your GitHub repository → click **Build Simfio Studio Android APK** → click **Run workflow**.
4. Wait ~3 minutes for the green checkmark, click the completed run, and download **SimfioStudio-APK** (`app-debug.apk`).
5. Transfer `app-debug.apk` to your Android phone and tap it to install!

## Option 2: Instant 1-Minute APK via PWABuilder (After Hosting on `simfio.com`)
1. Deploy `simfio_studio_deployable.zip` to Cloudflare Pages so your site is live at `https://simfio.com`.
2. Visit **pwabuilder.com**, paste `https://simfio.com`, and click **Start**.
3. Click **Package For Stores → Android** to download a ready-to-install `.apk` (and `.aab` for Google Play Store).

## Option 3: Build Locally on Your Computer (Optional)
If you have Node.js and Android Studio installed:
```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```
Then click **Build → Build Bundle(s) / APK(s) → Build APK(s)** inside Android Studio.
