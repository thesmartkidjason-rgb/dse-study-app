# DSE 2027 Countdown 📚⏰

A study app for iPhone and iPad (hosted free on GitHub Pages).

## Features
- **A new motivational quote every hour** (changes on the hour, HKT), with a reminder of how many days you have left
- **A countdown for each subject**: English 1 & 2, English 3, Maths, Physics, Economics, BAFS
- **A 12-hour round clock** set to Hong Kong Time (HKT)
- **A study timer you can adjust**: hours, minutes and seconds, plus presets (5, 15, 25, 45, 60, 90, 120 min) and an alarm
- **Editable subjects**: change dates and start times, or add and delete subjects
- Works **offline** and opens full-screen once added to the Home Screen

## Put it on GitHub (one-time setup, about 5 minutes)
1. Sign in at https://github.com (create a free account if needed).
2. Click **+** (top right) → **New repository**. Name it `dse-countdown`, set it to **Public**, then click **Create repository**.
3. On the new repo page, click **uploading an existing file**. Drag in **all** of these files:
   `index.html`, `manifest.json`, `sw.js`, `icon-180.png`, `icon-192.png`, `icon-512.png`, `icon.svg`, `README.md`
   Then click **Commit changes**.
4. Go to **Settings** → **Pages**. Under *Build and deployment*, set **Source = Deploy from a branch**, **Branch = main**, folder **/ (root)**, then click **Save**.
5. Wait 1–2 minutes and refresh. Your link will show at the top:
   `https://<your-username>.github.io/dse-countdown/`

## Install on iPhone / iPad
1. Open the link in **Safari** (it must be Safari).
2. Tap the **Share** button (square with an up arrow).
3. Tap **Add to Home Screen** → **Add**.
4. Open it from the Home Screen icon. Do this on both your iPhone and your iPad.

## Updating later
Edit or re-upload `index.html` on GitHub. In `sw.js`, change `dse-v1` to `dse-v2` so your devices fetch the new version. Then close and reopen the app.

## Notes
- Default exam start time is **8:30 AM HKT**. You can change each paper's time in the **Subjects** tab once HKEAA releases the timetable.
- iOS doesn't let Home Screen web apps run in the background. The timer keeps correct time if you switch apps, but the alarm only sounds while the app is open. Leave "Keep screen on" ticked during study sessions.
- Settings are saved separately on each device.
