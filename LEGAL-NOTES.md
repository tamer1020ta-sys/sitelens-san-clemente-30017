# SiteLens - Legal notes: licenses, right to use, patents
San Clemente 30017 Site Navigator and the SiteLens generator. Written Dec 15, 2026 (Pacific) for U.S. Builders & Consultants Inc. Public copy: internal and private details removed.

**This is not legal advice.** It's a plain-language record of what was checked on the box and what the owner was told. Before selling, licensing or publicly distributing SiteLens, have an attorney review it (an IP/licensing attorney, plus a patent attorney for patents).

Versions and licenses below come from installed package metadata (importlib.metadata), the LICENSE files in node_modules, dpkg, and the public npm registry (for Pyodide). Checked Dec 15, 2026.

---

## 1. What the owner was told (record), with corrections

| # | Told to the owner | Checked result |
|---|---|---|
| 1 | Leaflet is BSD-2, Three.js is MIT, notices kept in the file | **License names correct.** Leaflet 1.9.4 is BSD-2-Clause, Copyright (c) 2010-2023 Volodymyr Agafonkin, (c) 2010-2011 CloudMade. three.js 0.187.0 (r187, with OrbitControls) is MIT, Copyright (c) 2010-2026 three.js authors. **Correction:** v4 had only short header comments, not the full license texts. BSD-2 asks for the notice, conditions and disclaimer to be reproduced, and MIT asks for the permission notice. **v4.1 now carries both full texts** in the Credits & licenses panel, and the three.js header comment points to them. |
| 2 | Esri World Imagery is free for non-revenue use with attribution; switch to USGS public-domain imagery or buy an Esri license if the tool is sold | **Correction, stricter than told.** Esri's current terms summary for Esri-owned ArcGIS Online content (esri.com/content/dam/arcgisonline/docs/tou_summary.pdf, last updated Apr 21, 2025) says: use it with Esri software or an ArcGIS Online subscription ("If you do not have Esri software, you must purchase an ArcGIS Online subscription"); give attribution to Esri and its data providers; **do not** systematically harvest tiles, redistribute tiles, or download, redistribute or self-host Esri content. Esri's developer docs also require the text "Powered by Esri" on the map or in a menu or window. So even non-revenue use of the keyless tile URLs is not clearly covered. The navigator also loads **Esri World Street Map**, not only World Imagery. v4 showed only "Tiles (c) Esri" for that layer. **v4.1 adds "Powered by Esri" and the full source lines to both layers.** Advice: for plan registration on future jobs, use public-domain USGS / USDA NAIP imagery, or get an Esri subscription. |
| 3 | OSM needs attribution | **Correct, plus more.** OpenStreetMap data is under ODbL 1.0. On the box, OSM was used through Overpass (street centerlines for registration) and Nominatim. The nearest-street names in data/streets.json come from OSM and **are shipped inside the HTML**. v4 showed no OSM credit; **v4.1 adds "Street names (c) OpenStreetMap contributors"** to the map and the panel. ODbL share-alike can apply if a derived *database* is publicly used. The street-name list is small, but **uncertain**; ask the attorney if the tool is sold. |
| 4 | PyMuPDF is AGPL (or a commercial license from Artifex), used only on the box, not in the HTML; bundling it in the product or running it on a server users access would trigger AGPL source release for the whole product | **Correct.** PyMuPDF 2.2, metadata: "Dual Licensed - GNU AFFERO GPL 3.0 or Artifex Commercial License". Used in v3/work (vector tracing) and research-tests only. Not in the public HTML (checked). See section 4 for the private Local Full edition. |
| 5 | RapidOCR Apache-2.0 | **Correct license; version detail.** OCR in v1-v3 used **rapidocr_onnxruntime 1.2.3** (Apache-2.0) in _tooling/venv-com. INSTALLED.md calls it "1.4.4", but the metadata says 1.2.3. rapidocr 3.10.1 (Apache-2.0) is installed in the shared venv. It runs on ONNX Runtime 1.32.0 (MIT). |
| 6 | OpenCV Apache-2.0 | Correct: opencv-python 5.1.0.95 (and -headless), Apache-2.0. |
| 7 | scipy BSD | Correct: SciPy 1.18.1, BSD-3-Clause. |
| 8 | shapely BSD | Correct: Shapely 2.2.0, BSD-3-Clause. |
| 9 | pyproj MIT | Correct: pyproj 3.8.0, MIT (it bundles the PROJ library, also MIT). |
| 10 | No patent clearance done; get a freedom-to-operate search from a patent attorney before selling or licensing | **Still true.** No patent search of any kind has been done. |
| 11 | Project model, generator and 3D scene are custom code written for the owner | True. All navigator JS (navigator_parts_v4/v41), the Python generators and the 3D scene are custom. Only Leaflet and three.js are third-party code inside the HTML. Who owns custom, AI-assisted code is an open legal question; note this for the attorney if the tool is sold. |

Tools used that were **not** in the list told to the owner: NumPy, Pillow, openpyxl, Poppler utilities (GPL), Node.js/esbuild, Chrome/Puppeteer (testing). All run on the box only. See section 2.

## 2. Every tool, library and data source actually used

"Where": **HTML** = code shipped inside the navigator file; **runtime** = fetched from the internet while the page is open; **box** = used only to prepare the data, not in the file.

| Name | Version | License | Where | Obligations now | If bundled into the product |
|---|---|---|---|---|---|
| Leaflet | 1.9.4 | BSD-2-Clause | HTML (inlined) | Keep the copyright, conditions and disclaimer (full text now in the panel) | Fine; keep the notice |
| three.js + OrbitControls (bundled with esbuild) | 0.187.0 (r187) | MIT | HTML (inlined) | Keep the copyright and permission notice (full text now in the panel) | Fine; keep the notice |
| SiteLens navigator code, generator, 3D scene, data model | v4.1 | Custom, not open source | HTML + box | None | Yours to license; check that no third-party code gets copied in later |
| Esri World Imagery tiles | live service | Esri terms (Master License Agreement / ArcGIS Online terms) | runtime (server.arcgisonline.com) | Attribution incl. "Powered by Esri"; Esri says use requires Esri software or an ArcGIS subscription; no harvesting or self-hosting | Commercial use: Esri subscription/license, or swap to USGS/NAIP public-domain imagery |
| Esri World Street Map tiles | live service | Esri terms | runtime | Same as above; attribution includes "(c) OpenStreetMap contributors" | Same as above |
| "Open in Google Maps" link | - | Google terms (for the user) | link only | None in the file | None; it's a link |
| Fonts | - | - | none loaded | The CSS names system fonts only (Segoe UI, Noto Sans Arabic, Tahoma, Arial); no web fonts or CDNs | None |
| City of San Clemente plan sets (June 2026; June 2021 rev. 2025-10-14), specs, addenda | - | Project documents (rights held by the City / design engineer) | box (source); derived data in HTML | Report facts accurately; credited in the panel | Public posting of plan-derived data or files: confirm with the City if unsure |
| OpenStreetMap data (Overpass + Nominatim) | queried Dec 2026 | ODbL 1.0 | box; street names shipped in HTML | "(c) OpenStreetMap contributors" (added in v4.1) | Attribution; possible share-alike for derived databases (uncertain) |
| PyMuPDF (fitz) | 2.2 | AGPL-3.0 or Artifex commercial | box only | None while it stays on the box | Whole product under AGPL-3.0 with source, or an Artifex commercial license |
| rapidocr_onnxruntime (and rapidocr 3.10.1 installed) | 1.2.3 | Apache-2.0 | box only | None | Keep the license and NOTICE; fine for commercial |
| ONNX Runtime | 1.32.0 | MIT | box only | None | Keep the notice |
| OpenCV (opencv-python) | 5.1.0.95 | Apache-2.0 | box only | None | Keep the license and NOTICE |
| SciPy | 1.18.1 | BSD-3-Clause | box only | None | Keep the notice |
| Shapely | 2.2.0 | BSD-3-Clause | box only | None | Keep the notice |
| pyproj (+ PROJ) | 3.8.0 | MIT | box only | None | Keep the notice |
| NumPy | 2.5.5 | BSD-3-Clause AND 0BSD AND MIT AND Zlib AND CC0-1.0 | box only | None | Keep the notices |
| Pillow | 13.0.0 | MIT-CMU | box only | None | Keep the notice |
| openpyxl (reads the estimate workbook) | 3.1.5 | MIT | box only | None | Keep the notice |
| Poppler utilities (pdftotext, pdftoppm) | 25.03.0 (Debian) | GPL-2.0/GPL-3.0 | box only (run as separate programs) | None | Don't ship them inside a closed product; running them as separate tools is fine |
| Python | 3.13 | PSF-2.0 | box only | None | Keep the notice if bundled |
| Node.js / esbuild | 24.22.3 / 0.28.2 | MIT | box only (build) | None | Keep the notice if bundled |
| Google Chrome / puppeteer-core | 157 / 26.2.0 | Chrome terms / Apache-2.0 | box only (testing, screenshots) | None | Not part of the product |
| pdfplumber, Cesium, deck.gl, MapLibre, IfcOpenShell, web-ifc, etc. | see INSTALLED.md | various | installed/tested only | Not used in the navigator | Check each one before use |

## 3. The two evaluated repos: is their code in the product?

| Repo | License | Used how | Code in generator or HTML? |
|---|---|---|---|
| rawsushies/sitelens (sitelens-tools/sitelens) | **No LICENSE file**; package.json is "react-example", private. With no license, default copyright applies (all rights reserved). | Evaluated only (EVALUATION.md: "don't build on it") | **No.** Different stack (React, MapLibre, Gemini). A grep of the generators, navigator parts and HTML for its libraries and identifiers found 0 matches. Don't copy code from it without the author's written permission. |
| Mike-Copeland/construct-o-matic (sitelens-tools/construct-o-matic) | MIT, Copyright (c) 2025 Mike-Copeland | Installed in _tooling/venv-com; **never run** (needs a paid Gemini key) | **No.** Ideas only (phase structure, station parsing). Our station parser and model are our own; grep for its functions and names found 0 matches. If any of its code is copied later, keep its MIT notice. |

## 4. Private "Local Full" edition (PyMuPDF inside the HTML) - for the owner's own private use only

The owner asked for a separate local edition that bundles PyMuPDF (as a WebAssembly build run through Pyodide) inside the HTML so it can read plan PDFs by itself. He said it's for his own private use on his own computer. Another worker builds it in a separate generator and file; this note covers the license side.

- **Private use is allowed.** The AGPL-3.0 lets you run and modify PyMuPDF for your own use without publishing anything, as long as you don't convey (give, post or distribute) it to others.
- **Do not post it or give it to anyone.** That includes the public GitHub repo (tamer1020ta-sys/sitelens-san-clemente-30017), GitHub Pages, email, USB sticks, subcontractors, the City, or clients. Posting or sharing that file would count as distributing it. Unless one of the two options below is done first, it would likely require releasing **the whole navigator** (all of its custom code) under AGPL-3.0 with full source, letting anyone copy, change and resell it.
  - Option A: release the whole navigator under AGPL-3.0 with complete source.
  - Option B: buy an **Artifex commercial license** for PyMuPDF (Artifex quotes prices privately).
- Sharing with company staff: whether giving it to other employees counts as distribution is not settled. Keep it on the owner's own computer, and ask the attorney before sharing even inside the company.
- **Pyodide**: latest is 314.0.8 per the npm registry; license **MPL-2.0** (confirmed in the pyodide/pyodide GitHub LICENSE). It's not yet installed on the box. MPL-2.0 is file-level copyleft: if Pyodide files are distributed, keep its notices, and publish the source of any Pyodide files you modify. Your own separate files stay yours. Pyodide also bundles CPython (PSF-2.0) and other packages, each under its own license.
- **Wheels bundled into the Local Full edition:** the PyMuPDF WebAssembly wheel is AGPL-3.0 or Artifex commercial, the same as desktop PyMuPDF. Any other wheel (NumPy is BSD-3-Clause, for example) must be checked from its own metadata when it's added. The worker building that edition should list the exact wheel names, versions and licenses in that file's own credits panel, and add them to this note.
- Add a visible label in that edition: "Private local edition - contains AGPL software (PyMuPDF). Do not distribute."

## 5. Going commercial checklist

Before selling, licensing, or giving SiteLens to outside users:

1. **PyMuPDF**: buy an Artifex commercial license, **or** remove PyMuPDF from anything distributed or hosted and replace it with **pdf.js** (pdfjs-dist, Apache-2.0, already installed: 6.5.438) for reading vectors and text in the browser. Also replace or license any other AGPL tool (Ultralytics, xeokit, MinerU, subsola; see CODE-RESEARCH.md section 3).
2. **Map imagery**: get an Esri subscription/license that covers the use, **or** switch the base map and registration imagery to USGS / USDA NAIP public-domain imagery. Keep "Powered by Esri" and the source credits while Esri tiles are used. Don't download or cache Esri tiles.
3. **OpenStreetMap**: keep "(c) OpenStreetMap contributors"; have the attorney check ODbL share-alike for any OSM-derived data you ship.
4. **Patents**: have a patent attorney run a freedom-to-operate search on the main features (PDF plan extraction, aerial registration, station-based cross-sections, 3D trench/shoring sequence, labor forecasting). None has been done.
5. **Keep notices**: keep the Credits & licenses panel and full license texts for every shipped library (Leaflet BSD-2, three.js MIT, plus anything added later). Add each new library with its version and license before release.
6. **Project documents**: confirm the right to show plan content and documents for each client or job.
7. **Code ownership**: have the attorney confirm ownership of the custom code (AI-assisted), and whether to register a copyright or trademark for "SiteLens". The rawsushies repo uses the same name, so a trademark check is worth doing.
8. **Never copy** code from repos without a license (for example rawsushies/sitelens).

## 6. What changed in v4.1 (public edition)

- New "Credits & licenses" panel in English and Arabic (RTL). Open it with the "(c)" button at top right or the "Credits & licenses" link in the map's attribution line. It lists:
  - shipped code with licenses and copyrights;
  - runtime map services with attribution;
  - data sources;
  - box-only tools, labeled "used to prepare the data, not included in this file";
  - the full Leaflet and three.js license texts.
- Map attribution now includes "Powered by Esri", full Esri source lines, and the OSM credit.
- Generator: _tooling/build_navigator_v41.py, parts in _tooling/navigator_parts_v41/ (new credits.js; app.js attribution edits). v4 parts and build_navigator_v4.py are unchanged; rebuilding v4 reproduces md5 c6bbd6cd1071f629163e0d467316b0c0.
- Backup: navigator/"San Clemente 30017 - Site Navigator (v4 backup).html".
