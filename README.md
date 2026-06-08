# GENEROUS Revenue Impact Model

**International reference pricing scenario analysis for US biopharmaceutical launches.**

Built for [NAVLIN by EVERSANA](https://www.eversana.com). A self-contained web application that models the revenue trade-off between US baseline pricing and the GENEROUS Act's international reference pricing mechanism — identifying the optimal ex-US market entry sequence.

---

## How it works

1. **Configure inputs** — scenario information, US epidemiology, US pricing, and an 8-country ex-US basket
2. **Run model** — generates the full market-entry sequence ranked by GDP-adjusted net price
3. **Read results** — peak total revenue, optimal stopping point, and impact decomposition

Once 2+ ex-US reference markets launch, Medicaid net price pegs to the lowest GDP-adjusted price in the basket. The model finds the optimal stopping point that maximizes combined US + ex-US revenue.

## Stack

- Single-file vanilla HTML + JS
- Chart.js (CDN) for visualizations
- Google Fonts (Inter, Instrument Serif, JetBrains Mono)
- No backend, no database — fully client-side
- Logo embedded as base64 (zero external assets)

---

## Deployment

### Option A — GitHub Pages (recommended, free, simplest)

1. Create a new GitHub repository (e.g. `navlin-generous-model`)
2. Push `index.html` to the `main` branch:
   ```bash
   git init
   git add index.html README.md
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/<your-org>/<repo-name>.git
   git push -u origin main
   ```
3. Go to **Settings → Pages**, select branch `main` / folder `/ (root)`, save
4. Your URL will be: `https://<your-org>.github.io/<repo-name>/`

### Option B — Railway (custom domain, more control)

1. Push to GitHub (as above)
2. Go to [railway.app](https://railway.app), **New Project → Deploy from GitHub repo**
3. Select the repo. Railway auto-detects the `package.json` and runs `npx serve`
4. Optional: add a custom domain in Railway → Settings → Networking

### Option C — Any static host (Vercel, Netlify, Cloudflare Pages)

`index.html` is self-contained. Just upload the file or connect the repo — no build step needed.

### Option D — Run locally

```bash
# Python
python3 -m http.server 8000

# Or Node
npx serve

# Then open http://localhost:8000
```

---

## Repository contents

| File          | Purpose                                          |
| ------------- | ------------------------------------------------ |
| `index.html`  | Full application (HTML + CSS + JS, self-contained) |
| `package.json`| For Railway / Node-based static hosts             |
| `README.md`   | This file                                        |
| `.gitignore`  | Standard ignores                                 |

---

## Modifying the model

All model logic is in the `<script>` block at the bottom of `index.html`:

- **`COUNTRIES`** array — basket definition (population, default price, GDP per capita)
- **`runModel()`** function — computes the market entry sequence
- **`buildCharts()`** function — chart rendering
- Constants: `REFERENCE_PRICING_THRESHOLD` (currently 2), `MEDICAID_REBATE` (0.23), `PARTD_DEFAULT_MULTIPLIER` (0.97)

Every Excel formula from the source workbook is implemented in `runModel()`. See inline comments for cross-references.

---

© NAVLIN by EVERSANA · For modeling and discussion purposes only
