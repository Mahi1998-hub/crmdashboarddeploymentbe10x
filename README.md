# BusinessOS Management Dashboard

A standalone HTML dashboard for Vercel deployment.

## Deploy to Vercel
1. Extract this ZIP file.
2. Upload the `business_dashboard_recreated` folder contents to a GitHub repository (keep `index.html` at the repository root).
3. In Vercel, choose **Add New → Project** and import the repository.
4. Select **Other** as the framework preset.
5. Leave the Build Command empty and set Output Directory to `.` if Vercel asks.
6. Click **Deploy**.

## Notes
- This is a static HTML application; no build step or backend is required.
- Chart.js and Google Fonts are loaded from CDNs, so those features require internet access.
- Business data is stored in the browser's LocalStorage on each device/browser. It is not synced to the cloud. Use the dashboard's JSON backup feature regularly.
