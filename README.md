# BusinessOS – Business Management Dashboard

A static HTML, CSS and vanilla JavaScript dashboard. No build command or backend is required.

## Deploy to Vercel
1. Extract this ZIP.
2. Create a GitHub repository and upload the five files in this folder.
3. In Vercel, choose **Add New → Project** and import that repository.
4. Set Framework Preset to **Other**.
5. Leave Build Command and Install Command empty. Set Output Directory to `.` (or leave the default for a static project).
6. Select **Deploy**.

## Run locally
Open `index.html` in a modern browser. Chart.js, Font Awesome and Google Fonts load from CDNs, so an internet connection is required for those assets.

## Data storage
User-entered records are saved in browser LocalStorage. Data is specific to the browser/device and is not automatically synced. Export a JSON backup from Settings before clearing browser data.
