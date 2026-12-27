# EU SOAR Academy — Android installable PWA

## Included
Daily lessons and checklists, daily quizzes with feedback, revision queue, analytics, study-session logging, career checklist, portfolio milestone tracking, embedded AI tutor UI, local backup/restore, offline PWA shell.

## Deploy frontend
Upload the CONTENTS of `public/` to the root of your GitHub repository. In GitHub: Settings → Pages → Deploy from a branch → main → /(root) → Save. Open `https://YOUR-USERNAME.github.io/REPOSITORY/` in Android Chrome, then menu → Install app.

## Activate embedded AI
GitHub Pages cannot run the Node backend. Deploy the `backend/` folder to a Node 18+ hosting provider. Set server environment variables:
- OPENAI_API_KEY: your secret API key (never commit it)
- OPENAI_MODEL: gpt-4.1-mini (or a model enabled for your API account)
- ALLOWED_ORIGIN: your GitHub Pages origin, e.g. https://YOUR-USERNAME.github.io
Then edit `public/config.js` and set `apiBase` to the deployed backend HTTPS URL. Commit that config change. The AI tab will then use the backend.

## Reminders and tracking
18:30 is the default. Browser notification checks work while the app is open. Reliable notifications with the app fully closed require Web Push and a push service; this package does not pretend to provide that. Progress automatically records app activity. It cannot verify external Udemy playback; use lesson checklists and study logging.

## Privacy
Progress is stored locally in this browser. Export JSON backups. Keep your OpenAI key only in backend environment secrets, never in frontend code or GitHub.
