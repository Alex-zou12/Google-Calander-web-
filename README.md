# Vivo Y13L Google Dashboard

A lightweight, phone-friendly web dashboard for Google Calendar and Google Tasks.

## What it does

- Reads upcoming events from your primary Google Calendar for the next 7 days.
- Reads unfinished tasks from your Google Tasks lists.
- Adds new tasks to your Google Tasks account.
- Marks tasks completed in Google Tasks when you tick them on the dashboard.
- Refreshes automatically every 5 minutes while the page is open.
- Uses Google OAuth. It never asks for or stores your Google password.

Calendar access is read-only. Task access allows the dashboard to read and update tasks.

## Important: Google setup is required

This is a working starter application, but it cannot connect to your Google account until you create your own OAuth Client ID and enable the APIs. Do not send anyone your Google password or OAuth access token.

### 1. Create a Google Cloud project

1. Open https://console.cloud.google.com/
2. Create a project, for example `Vivo Dashboard`.
3. In **APIs & Services > Library**, enable:
   - Google Calendar API
   - Google Tasks API

### 2. Configure the OAuth consent screen

1. Open **Google Auth Platform** (or **APIs & Services > OAuth consent screen**).
2. Choose External if this is a personal Google account and configure the app name and support email.
3. Add these scopes:
   - `.../auth/calendar.events.readonly`
   - `.../auth/tasks`
4. If the app is in Testing mode, add your own Google account as a test user.

Google may show an unverified-app warning because this is your own personal project. Only proceed if you created and trust the Cloud project.

### 3. Create an OAuth Client ID

1. Go to **Google Auth Platform > Clients** (or **APIs & Services > Credentials**).
2. Create an OAuth client ID of type **Web application**.
3. Under **Authorized JavaScript origins**, add the exact HTTPS origin where you will host this dashboard, for example:
   `https://your-site.example`
4. Save and copy the Client ID. It ends in `.apps.googleusercontent.com`.

Do not create a client secret for this browser-only app. The Client ID is designed to be public.

### 4. Host the files

Google sign-in requires HTTPS, except when testing on `localhost`. Upload `index.html`, `manifest.webmanifest`, and `sw.js` to a static HTTPS host. You can use a static hosting service such as GitHub Pages or Cloudflare Pages.

The hosting address must match the authorized JavaScript origin exactly. For example, `https://username.github.io` and `https://username.github.io/project/` have the same origin, but a custom domain is a different origin.

### 5. Connect on the Vivo

1. Open the hosted dashboard in the phone browser.
2. Tap **Connection settings** if the setup panel is not already open.
3. Paste your OAuth Client ID and save it.
4. Tap **Connect Google** and choose your Google account.
5. Approve the requested Calendar and Tasks permissions.

Add the page to the phone's home screen using the browser menu. Keep the phone connected to Wi-Fi.

## Old Android compatibility

The Vivo Y13L is an older device. Its browser may be too old for Google's current sign-in library or modern HTTPS requirements. Update its browser if possible. If Google sign-in does not load, use a newer device to test the hosted page first; the dashboard itself is deliberately lightweight, but Google controls the sign-in compatibility.

## Privacy and limitations

- The Client ID is stored in this browser's local storage.
- The short-lived Google access token is kept in memory only and is not saved to local storage.
- The app calls Google APIs directly from the browser.
- No backend server is included.
- The app does not have a background sync process when the browser is closed.
- The Calendar view is read-only. Task creation and task completion are written back to Google Tasks.
- A token may expire; reconnect when prompted.
- For a personal project in OAuth Testing mode, Google may require periodic reauthorization.

## Files

- `index.html`: dashboard and Google API integration
- `manifest.webmanifest`: installable web app metadata
- `sw.js`: small service worker for app-shell caching

## Troubleshooting

- **`origin_mismatch`**: Add the exact website origin under Authorized JavaScript origins in your OAuth client.
- **`access_denied`**: Check that your Google account is listed as a test user while the consent screen is in Testing mode.
- **API not enabled**: Enable both Google Calendar API and Google Tasks API in the same Cloud project as the OAuth Client ID.
- **Google sign-in does not load**: Update the phone browser. Very old Android browser versions may no longer support Google's sign-in library.
