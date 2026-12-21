# Cochrane AI Platform Study — research workflow dashboard

A static dashboard supporting coordination of an international study of AI-assisted and conventional evidence-synthesis workflows.

**Krishna Kishore Pandalaneni** · [Research portfolio](https://pkrishnakishore.github.io/)

[Dashboard](https://pkrishnakishore.github.io/Cochrane/AI-Platform-Study/dashboard/) · [Detailed workflow guide](AI-Platform-Study/dashboard/README.md)

## Research context and contribution

The wider study compares AI-assisted and conventional screening and data-extraction workflows. My responsibilities include research implementation, procedure and decision-log documentation, coordination of data-quality checks and adjudication, and planned manuscript drafting.

This repository contains a **study-coordination artifact**, not a completed comparative analysis or final study-results package.

## Repository structure

All dashboard files are in `AI-Platform-Study/dashboard/`:

| File | Role |
| --- | --- |
| `index.html` | Dashboard entry point |
| `app.js`, `styles.css` | Interface logic and presentation |
| `data.js` | Generated static dashboard data |
| `data/cochrane_dashboard_backend_template.xlsx` | Workbook input |
| `export-data-js.js` | Workbook validation and export |
| `serve-dashboard.js` | Local server with export-on-refresh |

## Run locally

Use Node.js 22 or 24 with npm. The exporter uses built-in Node modules and calls PowerShell on Windows or the system `unzip` utility on macOS and Linux. The lockfile records an empty third-party dependency set. From the repository root:

```sh
cd AI-Platform-Study/dashboard
npm install
npm run validate
npm run export
npm run start
```

On Windows, double-click [start-dashboard.cmd](AI-Platform-Study/dashboard/start-dashboard.cmd) after setup. It changes to the dashboard directory and runs the same server as `npm run start`. Keep the terminal open while using the dashboard. Stop it with Ctrl+C.

Open `http://127.0.0.1:4173/`. Validation checks workbook structure and records; it is not scientific validation of study outcomes.

## Data flow

Excel workbook → validation → generated data.js → static dashboard.

Edit the workbook, close Excel, validate, export, inspect the dashboard, and review the diff before committing. The only workbook input is `data/cochrane_dashboard_backend_template.xlsx` relative to the dashboard folder. File timestamps never determine which workbook is used.

GitHub Pages serves committed static files; it does not run the exporter online. The local server regenerates data on dashboard refresh, which can modify `data.js`.

## Scope and limitations

This deposit documents research infrastructure. It is not a preregistration, complete study dataset, or statistical-analysis package. Operational progress records are not findings. Published claims require the study protocol, appropriate analysis, and eventual report. Study materials and third-party outputs retain their respective rights.

## Related publications

These ESIC papers are separate outputs, not results of the dashboard study:

- **Pandalaneni, K. K., & Working Group 2 (2026).** Data sharing and reuse in evidence synthesis. *Journal of Clinical Epidemiology*, 112526. [Published article](https://doi.org/10.1016/j.jclinepi.2026.112526).
- **Saran, A., Macleod, M., and colleagues, including Pandalaneni, K. K. (2026).** Safe and responsible use of AI in evidence synthesis. *Journal of Clinical Epidemiology*, 112520. [Published article](https://doi.org/10.1016/j.jclinepi.2026.112520).

## Citation and reuse

[Citation](CITATION.cff) · [ORCID](https://orcid.org/0009-0001-3479-3649) · [MIT license for original code](LICENSE). Study data and third-party materials are excluded.
