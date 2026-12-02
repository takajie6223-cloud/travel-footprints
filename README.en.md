<div align="center">

# travel-footprints

**Light up the scenic spots, hotels, and restaurants you have visited on a map of China**

[![License: MIT](https://img.shields.io/github/license/takajie6223-cloud/travel-footprints)](LICENSE)
[![Language](https://img.shields.io/github/languages/top/takajie6223-cloud/travel-footprints)](https://github.com/takajie6223-cloud/travel-footprints)
[![GitHub Stars](https://img.shields.io/github/stars/takajie6223-cloud/travel-footprints?style=social)](https://github.com/takajie6223-cloud/travel-footprints/stargazers)
[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Live-brightgreen)](https://takajie6223-cloud.github.io/travel-footprints/)

[简体中文](README.md) | **English**

</div>

![National footprint map](docs/preview.png)

![Province / city / county drill-down view](docs/preview-drilldown.png)

> A pure-frontend travel journal with zero build and zero backend. Fork it, swap in your own data, and you have your own footprint map.

## Quick Start

1. Click **Use this template** (or Fork) at the top right of this repository to copy it to your account;
2. Open **Settings → Pages**, set Source to **Deploy from a branch**, choose `main / (root)`, and save;
3. Download the repository to your computer and **double-click `index.html`** to start adding entries;
4. Export a backup, convert it with `tools/publish.html`, replace `data/records.js`, and push to publish.

> The `data/records.js` shipped in this repository is the author's own scenic-spot list (names only). Please replace it with your own data following step 4 before publishing.

## Features

- **Map drill-down**: Country → province → city → county. Click a province to zoom in level by level; visited provinces are auto-colored by record count, and the county view includes a mini-map for quick navigation back
- **Three record types**: Scenic spots, hotels, and restaurants, each with star rating, per-person cost (ticket for scenic spots, per night for hotels, per person for restaurants), phone, address, tags, photo links, and recommendation notes
- **Dual mode**: Opening `index.html` locally enables editing mode with data stored in browser `localStorage` plus JSON import/export backup; once published to GitHub Pages it becomes a read-only snapshot that visitors cannot modify
- **Zero build, ready to use**: Vanilla HTML / CSS / JavaScript with ECharts bundled in `lib/` — no dependencies to install and no CDN needed
- **Dual map-boundary loading**: Local cache in `data/geo/` first, with Aliyun DataV online API as fallback, so cached provinces still render during network hiccups
- **Publish helper**: `tools/publish.html` converts an exported backup JSON into `data/records.js` with field validation and auto-completion
- **One-file rebranding**: Edit `data/config.js` to change the site title, tagline, and logo
- **Template-ready**: Works with Use this template / Fork as a long-lived personal travel homepage

## Live Demo

👉 **https://takajie6223-cloud.github.io/travel-footprints/**

The live site is the author's read-only snapshot. Click through provinces to try the drill-down and county record views. Append `?edit` to the URL to temporarily preview editing mode online.

## Deployment

No development tools required — suitable for complete beginners.

### Option 1: Publish to GitHub Pages (recommended)

1. **Copy the repository**: Click **Use this template → Create a new repository**, or click **Fork**;
2. **Enable Pages**: Go to **Settings → Pages**, under Build and deployment set Source to **Deploy from a branch**, Branch to `main` and folder to `/ (root)`, then Save. Within about a minute your site is live at `https://<your-username>.github.io/travel-footprints/`;
3. **Add entries locally**: Click **Code → Download ZIP** (or `git clone`), unzip, and double-click `index.html`. Drill down from province to district, then click "＋ Add record" to enter details;
4. **Export and publish**: Click "Export backup" to download a JSON file, open `tools/publish.html` in the repository to generate a new `records.js`, replace `data/records.js` with it, commit and push to `main` — GitHub Pages updates automatically;
5. **Rename your site**: Edit `siteName`, `tagline`, and `logo` in `data/config.js`, save, and push.

See [docs/CUSTOMIZE.md](docs/CUSTOMIZE.md) for theming, image hosting tips, and FAQs, and [docs/DATA-FORMAT.md](docs/DATA-FORMAT.md) for the data schema (both in Chinese).

### Option 2: Local use only

Download and unzip the repository ZIP, then double-click `index.html`. Data lives in your current browser, so export a JSON backup regularly to avoid losing it if browser data is cleared.

## Tech Stack

| Category | Technology |
| --- | --- |
| Frontend | Vanilla HTML / CSS / JavaScript (no framework, no build tool) |
| Map visualization | ECharts (local copy at `lib/echarts.min.js`, Apache-2.0) |
| Map boundaries | Local cache `data/geo/` + Aliyun DataV GeoAtlas online API |
| Data storage | Browser `localStorage` (editing mode) / static snapshot `data/records.js` (published mode) |
| Hosting | GitHub Pages |

## Project Structure

```
travel-footprints/
├── index.html              # Entry page (double-click locally = editing mode)
├── css/
│   └── style.css           # Styles (:root variables control site colors)
├── js/
│   ├── app.js              # Main logic: navigation, drill-down, forms, import/export
│   ├── map.js              # Map rendering: local boundaries first, DataV fallback
│   └── store.js            # Data layer: localStorage / snapshot dual mode
├── data/
│   ├── records.js          # Footprint data snapshot (replace with your own)
│   ├── config.js           # Site title / tagline / logo
│   ├── regions.js          # National region tree with adcodes (do not edit)
│   └── geo/                # Local map-boundary cache
├── lib/
│   └── echarts.min.js      # Bundled ECharts
├── tools/
│   └── publish.html        # Backup JSON → records.js publish helper
└── docs/
    ├── CUSTOMIZE.md        # Customization guide
    ├── DATA-FORMAT.md      # Data format documentation
    ├── preview.png         # National map screenshot
    └── preview-drilldown.png  # Drill-down screenshot
```

## Acknowledgements

- [ECharts](https://echarts.apache.org/) — map visualization (Apache-2.0)
- [Aliyun DataV GeoAtlas](https://datav.aliyun.com/portal/school/atlas/area_selector) — administrative region data and map boundaries

## License

Released under the [MIT](LICENSE) License.

## Support

If this project helps you, a Star ⭐ is always appreciated — and feel free to Fork it to record your own footprints.

Questions or suggestions? Please open an issue via [GitHub Issues](https://github.com/takajie6223-cloud/travel-footprints/issues).

---

Author: Jason ([@takajie6223-cloud](https://github.com/takajie6223-cloud))
