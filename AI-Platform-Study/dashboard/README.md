# Cochrane AI Platform Study Dashboard

Static GitHub Pages dashboard for the Cochrane AI Platform Study. The Excel workbook is the source of truth, and `data.js` is generated from it.

## Commands

Use Node.js 22 or 24 with npm. The exporter uses built-in Node modules and calls PowerShell on Windows or the system `unzip` utility on macOS and Linux. The lockfile records an empty third-party dependency set. Run these commands in `AI-Platform-Study/dashboard/`.

```bash
npm install
npm run validate
npm run export
npm run start
```

## Update Excel

1. Edit `data/cochrane_dashboard_backend_template.xlsx`.
2. Set `DisplayInHTML` to `Yes` for rows that should appear in the dashboard.
3. Use stable `ReviewID`, `WorkflowStepID`, `TaskID`, and `LinkedTaskID` values.
4. Save and close Excel before exporting.

The exporter reads only `data/cochrane_dashboard_backend_template.xlsx`. Keep other saved copies outside the public repository.

## Generate Data

Run:

```bash
npm run export
```

The exporter validates workbook data first, creates `backups/data.backup.js`, and then overwrites `data.js`.

To validate without changing `data.js`, run:

```bash
npm run validate
```

## Run Locally

Run:

```bash
npm run start
```

On Windows, double-click [start-dashboard.cmd](start-dashboard.cmd) after setup. It changes to the dashboard directory and runs the same server as `npm run start`. Keep the terminal open while using the dashboard. Stop it with Ctrl+C.

Open:

```text
http://127.0.0.1:4173/
```

When using the local server, refreshing the dashboard also regenerates `data.js` from Excel.

## Deploy On GitHub Pages

1. Run `npm run export`.
2. Review the local dashboard.
3. Review the workbook and generated data for public release. Display flags only control the interface. Commit approved changes to the relevant files below.
   - `index.html`
   - `styles.css`
   - `app.js`
   - `data.js`
   - `export-data-js.js`
   - `serve-dashboard.js`
   - `package.json` and `package-lock.json`
   - `README.md`
   - `data/cochrane_dashboard_backend_template.xlsx`
4. Deploy the repository root with GitHub Pages.

GitHub Pages only serves static files. The live dashboard uses `index.html`, `styles.css`, `app.js`, and `data.js`; it does not run the Excel exporter online.

## Ownership

Krishna owns dashboard content updates. The regular workflow is:

```text
Update Excel -> validate/export -> review local dashboard -> commit and push
```


## Upcoming Meetings Sheet

Add meetings in the `Upcoming_Meetings` tab.

Required columns:
`MeetingID`, `Date`, `ETTime`, `UKTime`, `Title`, `Purpose`, `People`, `Owner`, `LinkedPhase`, `Status`, `LinkedReviewID`, `MeetingLink`, `Display`.

Set `Display` to `Yes` to show a meeting on the dashboard. If `LinkedReviewID` matches a review ID, the meeting card links to that review detail page.
