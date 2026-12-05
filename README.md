# Weekly Attendance (offline app)

A simple attendance register that works without internet once it has been opened one time.

## Files

- `index.html` – the whole app
- `manifest.webmanifest` – lets phones install it like an app
- `sw.js` – stores the app on the phone so it opens offline
- `icon-192.png`, `icon-512.png` – app icons

## Put it online with GitHub Pages (one time)

1. On github.com, create a new **public** repository (for example `attendance`).
2. Click **Add file → Upload files**, upload all five files above (not the zip), then **Commit changes**.
3. Go to **Settings → Pages**. Under **Build and deployment**, set **Source** to *Deploy from a branch*, choose branch `main` and folder `/ (root)`, then **Save**.
4. After a minute or two the address appears at the top of that page: `https://YOUR-USERNAME.github.io/attendance/`

## Install on a phone

1. Open the address in Chrome while connected to the internet, and let it load fully.
2. Open the Chrome menu (⋮) and tap **Install app** (or **Add to Home screen**).
3. Open it from the home screen. From now on it works with no internet.

## Good to know

- Students and attendance are saved **on that phone, in that browser**. They are not shared between phones.
- Clearing the browser’s site data or uninstalling the app erases the records.
- Each address keeps its own records, so data typed anywhere else (for example in a chat preview) does not carry over.

## Updating the app later

Replace the changed file(s) in the repository, and in `sw.js` change `attendance-v1` to `attendance-v2` (then v3, and so on). Phones pick up the new version the next time they open it online.
to be sure 
