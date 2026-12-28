<p align="center">
  <img src="icons/icon128.png" width="96" height="96" alt="LinkedIn Commute Time" />
</p>

# LinkedIn Commute Time

A Chrome and Firefox extension that shows commute times directly on job cards as you browse LinkedIn, and keeps track of jobs you view or apply to.

## What it does

When looking for jobs on LinkedIn, checking commute times for dozens of listings means constantly opening Google Maps and typing in city names. This extension checks your travel time automatically and attaches a small badge (for example, `35m` or `1h 10m`) to each job card on the search page.

It also tracks your job hunting activity so you don't lose track of where you've applied.

## Main features

Works right after installing if you live in Rotterdam: public transport and car times from central Rotterdam to about 570 Dutch towns are built in, shown side by side on every job (🚆 41m 🚗 56m). Anywhere else, use Auto-Calculate or upload your own times. Places you have no time of your own for still show the built-in time from Rotterdam, per transport mode; untick a mode under "Show commute by" to hide it.

### 1. Auto-Calculate (Maps API)
Instead of preparing a file yourself, you can let the extension calculate travel times automatically:
- Supports OpenRouteService (free tier: 2000 directions/day, 3000 geocoding requests/day, no credit card needed)
- Supports Google Maps API (requires billing, supports transit/trains). It uses Google's [legacy](https://developers.google.com/maps/legacy) Directions API, which new Google Cloud projects normally can't enable, so you need a project that already has it
- Comes bundled with coordinates for over 19,000 cities across 246 countries and territories (islands included), so it only needs 1 API request per city instead of geocoding everything from scratch
- Only fetches cities within a distance of home (100 km by default), so big countries don't use up the daily API quota on places you'd never commute to
- With OpenRouteService, waits and retries when the per-minute rate limit is hit
- Transport options: car, cycling, walking, or transit (which can be activated only via Google Maps)
- Times are kept per transport mode, so you can have several side by side: fetch car times and each job shows both, e.g. 🚆 42m 🚗 25m. Pick which ones to show under "Show commute by" in the Jobs tab. "Fade commutes over X min by …" lets you choose which mode the limit applies to (train by default, car, bike, walking, or the fastest)
- Shows a live log of calculations as they happen
- Lets you export the calculated times as a CSV file so you can calculate once and reuse the file without using your API quota again

### 2. Manual CSV Upload
If you already have commute data (from NS, 9292, or a previous export), you can just upload a `.csv` file:
- File format: `Origin,Destination,Travel_Time` plus an optional `Mode` column (`transit`, `car`, `cycling`, `walking`; public transport if missing)
- Automatically detects your home city from the file and treats it as a 0m commute
- Runs 100% locally from browser storage with zero API calls

### 3. Application Tracker
Works on job search results and on the Jobs home page (including "More jobs for you"). Every job is tracked by its LinkedIn job ID.
- Thin color bar on each job card:
  - Faint green: jobs you haven't opened; stronger green with a **New** tag: first seen today
  - Amber: jobs you viewed or saved
  - Red (faded): jobs you applied to
- Date tag next to LinkedIn's own status, e.g. `Applied 28 Sep` or `Viewed 28 Sep ×3`. Hover it for the full history (every day you opened the job, when it was saved, when it was first seen)
- `Applied before 12 Aug`: you already applied to the same title at the same company under an older posting
- `↻ 3 wks`: the posting has kept showing up in your lists for weeks (often hard to fill or repeatedly reposted)
- Follow-up reminder: applications turn orange after 14 days and are listed in the popup
- Commute badges are colored by duration (up to 45 min / up to 90 min / longer)
- Popup settings: fade or hide applied jobs, fade jobs over a maximum commute, turn the New tag on/off
- Company notes and blocklist: right-click any job card → **Hide this company** or **Note on this company…**. Notes show on every card from that company; manage both in the popup
- Title filter: fade jobs whose title contains words you choose (e.g. `senior, lead, german`)
- Export your history to CSV (dates, every view date, link to the job)

If LinkedIn changes its layout and the extension can't find job cards on a page that clearly lists jobs, the toolbar icon shows a red **!**. See `tests/README.md` for how to check and fix it.

### 4. Privacy
Everything is stored locally on your machine using the browser's local storage. There are no tracking servers, analytics, or accounts. Network requests go to the routing provider you choose when you fetch times, and to Google Fonts when you open the popup. Details are in the [privacy policy](PRIVACY_POLICY.md).

## Installation

- **Chrome, Edge, Brave and other Chromium browsers:** [Chrome Web Store](https://chromewebstore.google.com/detail/linkedin-commute-time/aacgfgggpgmfjneebkpppcmekobbhmfk)
- **Firefox (142 or newer):** [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/linkedin-commute-time/)

Then open LinkedIn Jobs. If badges don't show up after clicking there from another part of LinkedIn, reload the page.

### Manual install (Chromium browsers)

1. Download `linkedin_commute_extension.zip` from the Releases section and unzip it.
2. Open Chrome and go to `chrome://extensions/`.
3. Enable "Developer mode" in the top right.
4. Click "Load unpacked" and select the unzipped folder.
5. Open LinkedIn Jobs.

## Setup

Open the extension popup from your toolbar and choose how you want to set it up:

### Method A: Calculate with Maps API (easiest)
1. In the popup, open "Commute setup", then the "Auto-Calculate" tab.
2. Choose your provider (OpenRouteService is free; sign up at openrouteservice.org to get a key).
3. Paste your API key and enter your home address or postal code.
4. Pick your country and travel method, set how far from home to look (clear it to fetch every city), then click "Fetch & Apply".
5. When it finishes, click "Export CSV" if you want to keep a local backup of the times.

### Method B: Manual CSV
1. In the popup, open "Commute setup", then the "Upload File" tab.
2. Set your home city.
3. Upload a CSV file structured like this:
   ```csv
   Origin,Destination,Travel_Time
   Rotterdam,Amsterdam,45m
   Rotterdam,Utrecht,30m
   Rotterdam,Den Haag,25m
   ```

## Supported countries for auto-calculation

Every country and territory, including islands and overseas regions (Faroe Islands, Åland, Greenland, Iceland, Malta, Cyprus, Réunion, Guadeloupe, Puerto Rico, Isle of Man, Jersey…). Each country lists its larger towns and cities, up to a few hundred of them.

## License

[MIT](LICENSE)
