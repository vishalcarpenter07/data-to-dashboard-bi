# Data-to-Dashboard BI Visualizer

A zero-setup, single-file interactive Business Intelligence dashboard built with **HTML, CSS, Vanilla JavaScript, Chart.js, and SheetJS**.

Upload any **CSV**, **Excel (`.xlsx` / `.xls`)**, or **JSON** file and it automatically detects columns, generates KPI scorecards, builds interactive charts, and lets you filter, remap, and export your data — all **100% locally in your browser**.

## Features

- **Drag & Drop File Upload:** Supports `.csv`, `.xlsx`, `.xls` (including multi-sheet workbooks), and `.json` files.
- **Smart Auto-Detection:** Automatically identifies numeric metrics (`Sales`, `Revenue`, `Profit`, `Quantity`, `Discount`), dates (including Excel serial dates), IDs, grouping columns (`Region`, `Category`, `Segment`, `Sub-Category`), and currency symbols (`$`, `₹`, `€`, `£`).
- **Live Column Mapper:** Click **Map Columns** to override any auto-detected field, switch Excel sheets, or change the display format on the fly.
- **Interactive Slicers:** Filter everything simultaneously by Year, Quarter, Region, Category, Segment, and table search keyword, with a one-click **Reset Slicers** button.
- **Dynamic KPI Cards & Visuals:**
  - 4 adaptive KPI cards with progress bars and margin health indicators
  - Monthly trend dual line/area chart (auto-switches to Top-12 bar chart when no date column is present)
  - Breakdown doughnut chart with percentage share list
  - Category comparison bar chart & regional horizontal bar chart
  - Searchable, sortable detail breakdown table
- **Theme & Exports:** Toggle **Light / Dark Mode**, **Export Filtered CSV**, or **Print / Save as PDF**.
- **Built-in Demo:** Includes **Try Sample Superstore Data** and **Download Sample CSV** buttons for instant testing.

## Quick Start

1. Download or clone this repository.
2. Open [`index.html`](./index.html) in any modern web browser. *(No build tools, server, or `npm install` required.)*
3. Drop in your data file — or click **Try Sample Superstore Data**.

> **Note:** Internet access is needed to load `Chart.js` and `SheetJS` from jsDelivr CDN. CSV/JSON parsing, KPIs, and the sortable table work offline too.

## Deploy Free with GitHub Pages

1. Push this repository to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment → Branch**, select `main` and `/ (root)`, then click **Save**.
4. Your live dashboard URL will be ready at `https://<your-username>.github.io/<repo-name>/`.

## Privacy

All data parsing, column detection, filtering, and chart rendering run strictly client-side in your browser. Uploaded files are never sent to any external server.
