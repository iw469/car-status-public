# Car Status

A lightweight web app to track whether a car is currently in use, manage bookings, and keep recent usage history.

## Features
- Live car status toggle (Available / In Use)
- Booking creation and management
- Current usage reason display
- Recent usage history with archive support
- Optional Firebase Realtime Database sync across devices
- Local-only mode when Firebase config is empty

## Project structure
- `index.html` — main app (UI + logic)
- `FIREBASE_SETUP.md` — Firebase setup instructions
- `netlify.toml` — Netlify publish config

## Run locally
Because this is a static app, you can open `index.html` directly in your browser.

For best results, use a local static server:
- VS Code Live Server extension, or
- any static server (for example with Python or Node)

## Firebase setup (optional)
1. Follow [FIREBASE_SETUP.md](FIREBASE_SETUP.md).
2. Add your own Firebase values to `FIREBASE_CONFIG` in `index.html`.
3. Do **not** commit personal Firebase credentials unless you want them public.

If `FIREBASE_CONFIG` stays blank, the app uses local storage only.

## Publish to GitHub
1. Create a new GitHub repository.
2. In this folder, initialize and push:
   - `git init`
   - `git add .`
   - `git commit -m "Initial commit"`
   - `git branch -M main`
   - `git remote add origin <your-repo-url>`
   - `git push -u origin main`

## Deploy on Netlify
This repo is already configured as a static site via `netlify.toml`:
```toml
[build]
  publish = "."
```

Deploy options:
- Connect your GitHub repo in Netlify and deploy from `main`, or
- Drag-and-drop the project folder into Netlify.

## Security notes
- Never commit private keys or personal secrets.
- Firebase web config is generally public, but still tied to your project. Use proper Firebase security rules.
- Restrict API usage in Firebase and monitor your project activity.

## License
This project is licensed under the MIT License.
