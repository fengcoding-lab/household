# Household Planner: step 1 (week view)

## Host it (free, about 10 min)
1. Create a GitHub repo, upload these files, and turn on Settings → Pages (branch: main).
   Your app URL will look like https://<you>.github.io/<repo>/
2. In Google Cloud Console: create a project, enable the **Google Calendar API**,
   set up the OAuth consent screen (External, Testing, add your own Gmail as a test user),
   then create an **OAuth client ID → Web application** with your Pages URL origin
   (https://<you>.github.io) under "Authorized JavaScript origins".
3. Open the app on your phone, then Share → Add to Home Screen.
4. Settings: turn off demo data, paste the client ID, set her calendar ID (usually her email),
   then tap Connect & refresh.

It only asks for the `calendar.freebusy` scope, so Google never sends titles, attendees or notes.
All data stays in the phone's local storage.
