# CRM Funnel Dashboard

A self-contained, static web dashboard for the Data Analyst Intern assignment (CP profiling, CRM funnel, CP leaderboard, locality and RM views). It needs no internet connection, no build step and no installs.

## What is in the ZIP

| File | Purpose |
| --- | --- |
| `index.html` | The dashboard (HTML, CSS and JavaScript in one file) |
| `data.js` | The data, loaded by `index.html` with a normal script tag. This is what lets the dashboard open straight from disk |
| `data.json` | The same data as plain JSON. Used only as a fallback when a web host serves it and `data.js` is missing |
| `README.md` | This file |

Keep `index.html` and `data.js` in the same folder.

## 1. Extract

- Windows: right-click `CRM_Dashboard.zip`, choose Extract All, then Extract.
- macOS: double-click the ZIP.
- Linux or terminal: `unzip CRM_Dashboard.zip`

You get a folder called `CRM_Dashboard`. Do not run the dashboard from inside the ZIP preview; extract it first.

## 2. Run it

**Option A (simplest): open the file.** Double-click `index.html`. It opens in your default browser (current Chrome, Edge, Firefox or Safari). It works from `file://` because the data is loaded as `data.js`, not fetched.

**Option B: local web server.** If your browser or company policy blocks local files, run from the extracted folder:

```
cd CRM_Dashboard
python3 -m http.server 8000
```

then open http://localhost:8000/index.html. (Any static server works, for example `npx serve`.)

## 3. Use it

- Filters at the top (Locality, RM, CP segment) apply to every tab: KPIs, funnel, charts, segment table, CP leaderboard, and the locality and RM tables. Use Reset filters to clear them. In the segment table, CP counts show all CPs in each segment when no locality/RM filter is active; with a locality or RM filter, they show distinct CPs with visits in that filtered slice. Segment membership itself remains fixed using the full-period CP profile.
- **Funnel tab:** the funnel shows Offer/Done (offers / Done visits) and Offer/Revisit (all offers / visits with 1+ revisits). With no filters these are 8.0% and 26.4%. Only 83 of the 141 offers come from revisited visits, so offers per revisit visit is 15.5%; the footnote under the funnel states this.
- **CP leaderboard and segments tab:** all 240 CPs. Search by CP ID, name, type, city, locality or segment; sort by clicking a column; choose 25, 50, 100 or 240 rows per page. Click a segment row to filter by that segment. CP metrics follow the locality and RM filters, so a CP with no visits in the selected slice shows zeros.
- **Locality and RM tab:** visits, no-show, Done, booked, registered, forfeited and rates per locality and per RM (Unassigned = RM field blank).

## 4. Host it

The dashboard is static files only, so any static host works. Upload the whole folder contents (`index.html`, `data.js`, optionally `data.json`).

- **Netlify Drop:** drag the `CRM_Dashboard` folder onto https://app.netlify.com/drop. You get a public link.
- **GitHub Pages:** put the files in a repository, then Settings, Pages, deploy from the branch root (or `/docs`).
- **Any web server or object storage (S3, Azure Static Web Apps, nginx, Apache):** copy the files to the web root. No server-side code is needed and the MIME types are standard.
- **Google Drive or email:** send the ZIP; the recipient extracts it and follows Option A.

Check after hosting: open the URL, confirm the KPI cards show 2710 scheduled visits and the leaderboard tab shows 240 CPs.

## 5. Definitions

- Source: Data Intern Assignment - CRM Sample Data.xlsx. 60 identical duplicate Visits rows were removed (2,770 to 2,710 unique visits); locality spelling was normalised from the Properties sheet. Nothing else was altered.
- Done = visit status Done. Revisit = Done with 1+ revisits. Offer = offer price filled. Booked = booking date filled.
- Conversion = booked / Done. Forfeit rate = forfeited / booked. Days to book = median days from visit date to booking date.
- Segments are fixed per CP from the full period and use this priority: D2 never active, D1 inactive 60+ days, C hidden high-potential, A many visits few bookings, B fast closer, otherwise Core. CP113 and CP122 meet both C and B and are placed in C.
- As of 30 Nov 2026. Oct and Nov bookings have not had time to register.

## Troubleshooting

- Page shows "Could not load data.js or data.json": `data.js` is missing or not next to `index.html`. Re-extract the ZIP.
- Blank page from a ZIP preview: extract the ZIP first.
- Old numbers after replacing files: hard refresh (Ctrl+Shift+R, or Cmd+Shift+R on macOS).

The data is fictional sample data.
