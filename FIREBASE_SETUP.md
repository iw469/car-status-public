# Firebase setup for shared car status

This app can sync status, bookings, and usage history across all devices with Firebase Realtime Database.

## 1. Create a Firebase project
- Go to https://console.firebase.google.com/
- Click **Create a project**
- Finish the wizard

## 2. Enable Realtime Database
- In the Firebase project, open **Build** → **Realtime Database**
- Click **Create Database**
- Choose a region close to you
- Start in **test mode** for now

## 3. Create a web app
- In **Project settings**, click **Add app** → **Web**
- Register the app
- Firebase shows a config object

## 4. Copy the config into the site
Open [index.html](index.html) and find `FIREBASE_CONFIG`.
Paste your Firebase values into:
- `apiKey`
- `authDomain`
- `databaseURL`
- `projectId`
- `storageBucket`
- `messagingSenderId`
- `appId`

If these values are left blank, the app continues to work in local-only mode (no shared sync).

## 5. Set simple database rules
In **Realtime Database** → **Rules**, use this for now:

```json
{
  "rules": {
    ".read": true,
    ".write": true
  }
}
```

For a private production app, tighten these rules later.

## 6. Deploy again
- Commit changes
- Push to GitHub
- Let Netlify redeploy

## Result
After setup:
- current car status syncs across all devices
- bookings sync across all devices
- current reason syncs across all devices
- usage history syncs across all devices

No Netlify Functions or Blobs setup is needed for this shared sync mode.
