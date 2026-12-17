# Smart Recharge Finder

A static, client-side prepaid plan finder that can be hosted on GitHub Pages. It uses no database, backend, build step, or API key. Existing plan data and regional network rankings are bundled in `index.html`; village-level readings are loaded from `village-data.csv`.

## Village coverage data

Edit `village-data.csv` and commit the verified records to this repository. Keep the header row and use one village per row. The required columns are:

`District`, `Taluk`, `Village_Name`, `Village_Code`, `Latitude`, `Longitude`, `Jio_4G`, `Jio_5G`, `Airtel_4G`, `Airtel_5G`, `Vi_4G`, `Vi_5G`, `BSNL_4G`, `BSNL_5G`, `Best_Network`, `Download_Speed`, `Upload_Speed`, `Last_Verified`

An optional `State` column is included in the template. Use it to preselect the state for plan matching. Coordinates must be decimal latitude/longitude; speed values are displayed as entered and should be recorded in Mbps. Record your measurement method and date consistently, and do not treat an untested operator as unavailable.

The committed CSV is a header-only template; it contains no fabricated village coverage readings. Village-specific recommendations become available after you add real records.

The site can also import a CSV in the browser for the current visit. That import is temporary; to publish updated records, update and push `village-data.csv` to GitHub. GPS selects a saved village only when its coordinates are within 5 km. The browser asks before accessing location, and the coordinates are not saved or sent by the app. If no nearby village record exists, use a village search or the existing state-level network ranking.

## Publish on GitHub Pages

1. Push `index.html`, `village-data.csv`, and this README to your GitHub repository.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select the branch and `/ (root)`, then save.
4. Open the published HTTPS URL. Browser geolocation requires HTTPS (GitHub Pages provides it).

There is no server-side write path: updates to the permanent dataset are made by editing the CSV in the repository and publishing the change.
