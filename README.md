# Privacy Policy for Elyxora Tap

Last updated: December 14, 2026 (v2026.12.14.1)

Elyxora Tap is committed to protecting your privacy. This extension operates with a local-first architecture:

1. **Data Collection & Storage**: Elyxora Tap does NOT operate developer servers, collect analytics, or sell user data, browsing history, or identities. All bookmarks, category groups, notes, settings, and local image/video wallpapers stay strictly on your device via `chrome.storage.local`, `localStorage`, and `IndexedDB`. You can export/import a JSON backup or reset all data anytime.
2. **Permissions**:
   - `storage`: Saves your personalized dashboard preferences, bookmarks, and update status locally.
   - `geolocation`: Reads coarse device coordinates on-demand solely to show your local city, live weather, and 3-day forecast when automatic weather is enabled. Coordinates are never tracked or stored by the developer and can be disabled anytime by setting a manual city or turning off weather.
   - `host_permissions`: Strictly limited to public weather & reverse-geocoding/IP-fallback APIs (`api.open-meteo.com`, `geocoding-api.open-meteo.com`, `wttr.in`, `api.bigdatacloud.net`, `nominatim.openstreetmap.org`, `get.geojs.io`, `ipinfo.io`, `freeipapi.com`, `ipapi.co`), search autocomplete (`suggestqueries.google.com`), and shortcut favicon fetching (`www.google.com`, `*.gstatic.com`, `icons.duckduckgo.com`, `logo.clearbit.com`, `unavatar.io`, `icon.horse`, `ui-avatars.com`).
3. **Third-Party Services & Compliance**: Elyxora Tap uses no remote code, third-party analytics, or ad trackers. Direct client-side requests (weather, search suggestions, favicons, and optional CC0 lo-fi audio streams) send only the minimum functional parameters and comply with Chrome Web Store Limited Use policies.
4. **Contact**: If you have any questions, you can reach out via GitHub: https://github.com/Rizkan25
