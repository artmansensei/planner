# Campus Planner PWA

A lightweight, installable university planner for CTs, exams, presentations, assignments, labs, viva and other academic events.

## Features
- Separate sidebar pages: Overview, Calendar, My Events and Settings.
- Add, edit and delete events with event name, subject, topic, date, time, reminder and notes. There is no event-type field.
- Chronological event list, monthly calendar, upcoming-event overview and countdowns.
- Preparation checklist for each event.
- Local browser storage, five themes (Light, Dark, Forest, Rose and Violet), and a global vibration setting.
- Browser notifications, best-effort alarms, PWA installation and offline app shell.
- Optional private Google Drive app-data backup.

## Run locally
PWA service workers require HTTPS or localhost; do not open `index.html` directly.
1. Open a terminal in this folder.
2. Run `python -m http.server 8000`.
3. Open `http://localhost:8000`.
4. For phone installation, deploy the folder to an HTTPS host and open it in Chrome. Choose **Install app** / **Add to Home screen**.

## Enable Google Drive backup
The app uses Google Identity Services and the Google Drive `appDataFolder` (private app data, not visible as ordinary Drive files).
1. Open Google Cloud Console: https://console.cloud.google.com/
2. Create a project and enable **Google Drive API**.
3. Configure the OAuth consent screen. Add your Google account as a test user if the app is in Testing.
4. Create an OAuth Client ID of type **Web application**.
5. Add your deployed HTTPS origin (and `http://localhost:8000` for local testing) to **Authorized JavaScript origins**.
6. Copy the Client ID and replace `PASTE_YOUR_GOOGLE_OAUTH_CLIENT_ID_HERE` in `app.js`.
7. Reload the app, open **Settings**, choose **Sign in with Google**, approve access, then use **Sync now** if needed.

The app backs up the current local schedule to one JSON file in the private Drive app-data area. If local events are empty and a backup exists, signing in restores it. If local events already exist, the local list is uploaded; schedules are not automatically merged. Google access tokens expire, so sign in again when sync stops working.

## Important limitations
- Local events are saved in the browser on the current device. Uninstalling the PWA or clearing browser data can remove that local copy; use Google Drive backup for a second copy.
- Browser alarms use in-page timers. They are best-effort and can be delayed or stopped if the browser/app is closed, Android kills background activity, or battery optimization intervenes. This is not equivalent to a native Android exact alarm.
- Vibration and notifications depend on browser/device support and granted permission.
- Keep the OAuth client ID configured only for your intended app origins. Never put a Google client secret in frontend code.
