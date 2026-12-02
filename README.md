# Dotpad

Tasks, grocery list and linked notes with an Obsidian-style graph view. Everything is stored on the device (localStorage). Export or import a markdown backup from Settings.

## Install on Android (no APK needed)

A PWA must be served over HTTPS (or localhost) to install. The easiest free options:

1. Upload the contents of `www/` to any static host (GitHub Pages, Netlify Drop, Cloudflare Pages).
2. Open the URL in Chrome on your phone.
3. Menu (three dots) > **Install app** (or **Add to Home screen**).

It then runs full screen, works offline, and long-pressing the icon offers New task / New grocery item / New note shortcuts.

## Want a real APK?

Wrap `www/` with Capacitor:

    npm i -g @capacitor/cli && npm init -y && npm i @capacitor/core @capacitor/android
    npx cap init Dotpad com.you.dotpad --web-dir=www
    npx cap add android && npx cap open android

Then build the APK in Android Studio. Note: in a Capacitor WebView, the Settings "Export" download may need the Share button instead (use SHARE BACKUP, which uses the Android share sheet).

## Using it

- Link notes with `[[Note title]]`, tag anything with `#tag`.
- Graph tab: tap a node for details, drag nodes, pinch to zoom. Dashed circles are links to notes you haven't written yet; tap one to create it.
- Grocery: type several items separated by commas; they sort into aisles automatically.
- Backup: Settings > Export Markdown. The file is plain markdown (hidden comments carry metadata so Import restores everything).
