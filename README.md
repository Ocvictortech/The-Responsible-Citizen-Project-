# The Responsible Citizen Project website prototype

A responsive, single-page website prototype with a cascading desktop navigation, expandable mobile navigation, programme and resource pages, local demonstration forms, participant learning area, administration workspace, sponsor workspace and PWA foundation.

## Deploy with GitHub Pages
1. Upload the contents of this folder to the root of a GitHub repository.
2. In repository Settings → Pages, choose Deploy from a branch.
3. Select `main` and `/ (root)`, then Save.
4. Open the published HTTPS URL. The PWA service worker and install support require HTTPS.

## Deploy with Vercel
Import the repository into Vercel. Choose Other as framework preset and leave build command/output directory empty. No `vercel.json` is required for this static app.

## Demonstration limitations
- Forms save sample submissions to localStorage on the current browser only. They do not send data to a server.
- The learning progress and commitments are local to the current browser.
- Admin and sponsor workspaces are demonstration views, not secure authenticated areas.
- Do not enter real personal, financial or sensitive information.
- No real payments, scholarship approvals, certificates or participant accounts are processed.
- Constitutional explanations are educational summaries. Review the official constitutional text and subsequent amendments before public release.

## PWA test
Deploy to HTTPS, open once in Chrome, wait for the service worker to install, then use the browser menu to install the app. Open once online before testing offline.


## Brand assets added
- `icons/trcp-emblem.svg` scalable emblem used in the site identity.
- `icons/trcp-horizontal.svg` horizontal logo lockup.
- `icons/favicon.svg` browser favicon.
- `icons/icon-192.png`, `icon-512.png`, `icon-512-maskable.png` PWA icons.
- `icons/apple-touch-icon.png` iOS home-screen icon.
- `icons/splash-screen.svg` and `splash-screen.png` branded launch artwork. The website also displays a brief in-page splash screen on load.
- `icons/logo-concept-original.png` original generated concept image.

The SVG assets are a clean, simplified vector interpretation of the approved generated crest concept. Review the logo artwork before public launch, especially small text and brand reproduction. The browser/OS native PWA splash screen is partly controlled by the platform. The in-page splash screen is included for a consistent branded opening.


## Brand assets added
- `icons/trcp-emblem.svg` scalable emblem used in the site identity.
- `icons/trcp-horizontal.svg` horizontal logo lockup.
- `icons/favicon.svg` browser favicon.
- `icons/icon-192.png`, `icon-512.png`, `icon-512-maskable.png` PWA icons.
- `icons/apple-touch-icon.png` iOS home-screen icon.
- `icons/splash-screen.svg` and `splash-screen.png` branded launch artwork. The website also displays a brief in-page splash screen on load.
- `icons/logo-concept-original.png` original generated concept image.

The SVG assets are a clean, simplified vector interpretation of the approved generated crest concept. Review the logo artwork before public launch, especially small text and brand reproduction. The browser/OS native PWA splash screen is partly controlled by the platform. The in-page splash screen is included for a consistent branded opening.
