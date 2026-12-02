CEFR AI Academy — Japanese PWA starter

Files:
- index.html: app interface and beginner lessons
- manifest.json: installable web app metadata
- sw.js: service worker for basic offline caching
- icon.svg: app icon

Publish:
1. Create a GitHub repository.
2. Upload all four files to the repository root (not inside a subfolder).
3. In Settings > Pages, select Deploy from a branch, branch main, folder /(root).
4. Open the published HTTPS site in Chrome on Android.
5. Chrome menu (⋮) > Add to Home screen / Install app.

Important:
- This is a starter prototype, not a complete production learning platform.
- XP and progress are stored locally in the browser, not synced to an account.
- AI speaking, real user-to-user speaking, admin dashboard, payments and account login are not implemented.
- Service workers require HTTPS or localhost.
- After updating files, change CACHE in sw.js (e.g. v1 to v2) to help devices fetch new offline assets.
