# CLAUDE.md — Dashboard Território Penha

## Project Overview

This is a **single-file, static HTML analytics dashboard** for healthcare cost management in the Penha territory (São Paulo, Brazil). It serves the client **SAS-Seconci** and tracks material costs and attendance metrics across 36 healthcare units.

No build system, package manager, or server is required. Open the HTML file directly in any modern browser.

---

## Repository Structure

```
rdpenha2106a2007/
├── Dashboard Territorio Penha.html   # Primary dashboard (mixed-case filename)
├── dashboard territorio penha.html   # Identical copy (lowercase variant)
└── CLAUDE.md                         # This file
```

Both HTML files have identical content. The primary file to edit is `Dashboard Territorio Penha.html`.

---

## Technology Stack

| Concern       | Technology                            | Source        |
|---------------|---------------------------------------|---------------|
| Markup        | HTML5                                 | Local file    |
| Styling       | Tailwind CSS                          | CDN           |
| Charts        | Chart.js                              | CDN           |
| Data labels   | chartjs-plugin-datalabels v2.2.0      | CDN           |
| Fonts         | Inter (Google Fonts)                  | CDN           |
| Language      | Vanilla JavaScript (ES6+)             | Inline script |

All dependencies are loaded from CDN — there is nothing to install.

---

## Architecture

### Data Layer (lines 105–143)

All data is hardcoded in a JavaScript array `originalData` inside the `DOMContentLoaded` listener:

```javascript
const originalData = [
    { unidade: "HOSPITAL DIA PENHA", meta: 90, ordens: 68, material: 1753.04, total: 2105.58 },
    // 36 units total
];
```

Each record has:
- `unidade` — unit name (Portuguese, uppercase)
- `meta` — monthly attendance target
- `ordens` — actual attendance count (service orders)
- `material` — material cost in BRL
- `total` — total cost in BRL

The contract ceiling is: `const contractValue = 81525.68;` (line 144).

Data is **aggregated** immediately after definition to merge duplicate unit names (line 146–154), producing `aggregatedData`.

### View / Page System

Eight pages are driven by buttons (`#btnPage1` through `#btnPage8`) and page containers (`#page1` through `#page8`). The `showPage(n)` function toggles the `active` CSS class on both buttons and containers, then calls `updateDashboard(n)` to render the relevant chart.

```
Page 1 — Individual unit analysis (bar chart, dual y-axis)
Page 2 — Contract value vs. realized cost (bar chart)
Page 3 — Ranking by attendance count (horizontal bar)
Page 4 — Ranking by total cost (horizontal bar)
Page 5 — Goal attainment % (horizontal bar, green/red coloring)
Page 6 — Scatter: cost vs. attendance (correlation)
Page 7 — Pareto analysis / 80-20 rule (bar + line combo)
Page 8 — Radar comparison of two selected units
```

### Chart Management

Charts are tracked in `chartInstances` object (keyed by canvas ID). The `createChart(canvasId, config)` helper always destroys any existing instance before creating a new one, preventing canvas reuse errors.

Render logic for pages 2–7 lives in the `renderFunctions` object; pages 1 and 8 respond to `<select>` change events.

### Formatting

Brazilian Real formatting via `Intl.NumberFormat`:
```javascript
const formatCurrency = (value) =>
    new Intl.NumberFormat('pt-BR', { style: 'currency', currency: 'BRL' }).format(value);
```

---

## Conventions

- **Language**: All UI text, labels, and analysis copy is in **Brazilian Portuguese (pt-BR)**.
- **Currency**: Brazilian Real (BRL), formatted as `R$ 1.234,56`.
- **Styling**: Tailwind utility classes only; avoid inline `style=""` attributes except where Tailwind cannot reach (e.g., `.card`, `.chart-container` in the `<style>` block).
- **Chart colors**: Consistent palette — blue (`#2563eb`), green (`#047857`, `#16a34a`), red (`#dc2626`), pink (`#be185d`), gray (`#d1d5db`, `#4b5563`).
- **No external JS logic**: All logic is in a single `<script>` block at the bottom of the file. Keep it that way.

---

## How to Make Changes

### Update data for a new period

Edit the `originalData` array (lines 105–143). Update `meta`, `ordens`, `material`, and `total` for each unit. Do not change property names — they are referenced throughout.

Also update `contractValue` (line 144) if the contract amount changed.

### Add a new page

1. Add a button: `<button id="btnPage9" class="page-btn">9. Nova Página</button>`
2. Add a container: `<div id="page9" class="page-content">...</div>` with a `.card` div and a `<canvas>` inside.
3. Register the render function in `renderFunctions`:
   ```javascript
   9: () => { createChart('myNewChart', { /* config */ }); }
   ```
4. Update the button and page arrays initialization (they use `Array.from({length: 8}, ...)` — change `8` to `9`).

### Modify analysis text

Each page card ends with a `<p class="analysis-text">` block. Edit the text directly in the HTML. Keep the `<strong>` highlights around key metrics.

### Add a new unit

Append an entry to `originalData`. The aggregation step (via `Map` keyed on `unidade.trim()`) will merge it correctly if the name matches an existing entry exactly.

---

## Running / Previewing

No server required. Options:

```bash
# Option 1: Open directly in the default browser
xdg-open "Dashboard Territorio Penha.html"   # Linux
open "Dashboard Territorio Penha.html"        # macOS

# Option 2: Use a simple local server (avoids potential CORS issues)
python3 -m http.server 8080
# Then visit http://localhost:8080/Dashboard%20Territorio%20Penha.html
```

---

## Known Quirks

- **Filename has spaces**: Always quote the filename in shell commands.
- **Duplicate file**: Both filenames (`Dashboard Territorio Penha.html` and `dashboard territorio penha.html`) contain identical content. Keep them in sync when editing.
- **No tests**: There is no test suite. Validate changes by opening the file in a browser and verifying all 8 pages render correctly.
- **CDN dependency**: The dashboard requires internet access to load Tailwind CSS, Chart.js, and fonts. It will not render correctly offline without hosting those assets locally.
- **Duplicate unit names in data**: `originalData` intentionally contains duplicate unit names (e.g., `UBS CANGAIBA DR. CARLOS GENTILE DE MELLO` appears twice). The aggregation step merges these by summing `ordens`, `total`, and `material`.
