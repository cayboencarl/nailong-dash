NAILONG DASH - installable web app
==================================

Files
  index.html             the game
  manifest.webmanifest   app name, icon, colours (makes it installable)
  sw.js                  service worker (makes it work offline)
  icons/                 app icons

Put it online (free, pick one)
  Netlify Drop:  go to https://app.netlify.com/drop and drag this whole folder onto the page.
                 You get a link like https://something.netlify.app - share that.
  GitHub Pages:  make a public repo, upload these files, then Settings > Pages >
                 Deploy from branch "main", folder "/ (root)".

Install it
  Phone (Android/Chrome):  open the link > menu > "Install app" / "Add to Home screen".
  iPhone (Safari):         open the link > Share > "Add to Home Screen".
  Computer (Chrome/Edge):  click the "Install" button in the game, or the install icon in the address bar.
  After it is opened once, the game works without internet.

Changing the game later
  Edit the files, then change VERSION in sw.js (e.g. 'nailong-dash-v2') and upload again,
  so people who installed it get the new version.

Note: opening index.html by double-clicking still plays the game, but installing and
offline mode only work when it is served from a real web address (https).
