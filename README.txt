MY SPACE V2
Files:
- index.html: the app
- manifest.json: install metadata
- sw.js: offline cache service worker
- icon.svg: app icon

PUBLISH:
Upload all four files to the root of your existing GitHub repository and commit.
GitHub Pages: Settings > Pages > Deploy from a branch > main > /(root) > Save.
Wait for the site to publish, then open the Pages URL while online.

OFFLINE:
Open the published app once while online and allow it to finish loading.
The service worker caches the app shell for later offline launches.
Offline availability is not guaranteed until that first online load completes.
Your app data is stored locally in the browser on this device.
Use Settings > Export backup regularly. Keep the backup somewhere safe.
Clearing browser/site data can erase local app data.
