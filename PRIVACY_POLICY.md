# Privacy Policy for LinkedIn Commute Time

Last updated: December 28, 2026

**LinkedIn Commute Time** ("we", "our", or "the extension") is committed to protecting your privacy. This Privacy Policy explains what information is processed by the extension, how it is handled, and your rights regarding your data.

---

### 1. Overview and Core Principle

The extension operates on a **local-first** principle. We do not operate tracking servers, analytics services, or user databases, and nothing is ever sent to us. What the extension stores stays on your device; the few network requests it makes are listed in section 3.

---

### 2. Information We Process and Where It Is Stored

#### A. Information You Provide
* **Home address and home city**: The address or postal code used for Auto-Calculate, and the home city shown as a 0 minute commute.
* **API key (optional)**: Your OpenRouteService or Google Maps key.
* **Settings**: Provider, transport mode, country, fetch distance, display options, title filter words, and which popup tab you last used.
* **Company rules**: Names of companies you chose to hide or annotate, and your notes about them.

#### B. Commute Times
* Commute times that were calculated, or that you uploaded in a CSV file, are stored per transport mode. CSV files are parsed on your device.

#### C. Application Tracker Data
* For every job card shown to you on LinkedIn Jobs, and every job you open, the extension stores the LinkedIn job ID, job title, company and location (where it can read them).
* It also stores dates: when the job was first and last seen and on how many days, when you viewed it (up to the last 30 days of viewing), and when it was marked saved or applied.
* When the history grows past 6,000 jobs it is trimmed to 5,000, removing jobs you only scrolled past first.

#### D. Fetch Log
* While times are being fetched, and until the browser session ends, the extension keeps a progress log. It includes the home address you entered and its coordinates.

#### Storage Mechanism
All of this is kept in the browser's extension storage on your computer (`storage.local`; the fetch log in `storage.session`). The API key and address are stored as plain text there. Files you export (commute times or application history as CSV) are saved where your browser puts downloads.

---

### 3. Network Requests

#### Routing providers
These are contacted only when you click **Fetch & Apply**, and only the provider you selected:

* **OpenRouteService (`api.openrouteservice.org`)**
* **Google Maps API (`maps.googleapis.com`)**

The provider receives:
* your API key,
* the home address or postal code you entered, to turn it into coordinates,
* for each destination city, your home coordinates, the city's coordinates and the transport mode. City coordinates come with the extension; if one were missing, the city name would be sent to look it up.

Your LinkedIn data (jobs, companies, history, notes) is never sent. Please refer to the OpenRouteService and Google privacy policies for how they handle these requests.

#### Google Fonts
Opening the extension popup loads its font from `fonts.googleapis.com` and `fonts.gstatic.com`. Google receives the usual web request information, such as your IP address and browser version. None of the data listed in section 2 is included.

The extension contains no third-party trackers, advertisements, or analytics SDKs.

---

### 4. LinkedIn Data Handling

The extension runs a content script only on `https://www.linkedin.com/jobs/*`. It reads job listings on the page (job ID from links, job title, company name, location, and status labels such as Viewed, Saved or Applied) to display commute badges, apply color highlights and keep the tracker described above.

* The extension **does not** access, collect, or store your LinkedIn credentials, passwords, session tokens, or personal account details.
* The extension **does not** modify any data on LinkedIn servers.

---

### 5. Data Sharing and Sale

We **do not sell, rent, monetize, or transfer** any personal information or browsing data to any third parties, data brokers, or advertising networks under any circumstances.

---

### 6. User Control and Data Deletion

You have control over your data at all times:
* **Clear Data** or **Clear saved data** removes all stored commute times. It does not remove your API key, home address or settings.
* **Clear history** removes all tracked job history.
* Company rules are removed one by one with the **×** next to each company.
* Uninstalling the extension deletes everything it stored in the browser, including the API key and home address. Files you exported stay on your computer.

---

### 7. Changes to This Policy

If this Privacy Policy is updated, the revised version will be published in this repository with an updated date.

---

### 8. Contact

If you have any questions or feedback regarding this Privacy Policy, please open an issue on GitHub:
https://github.com/Desu403/linkedin-commute-extension/issues
