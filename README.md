# QuantLens · Monte Carlo Risk Engine

> A zero-dependency, single-file quant dashboard for interactive Monte Carlo simulation, risk analysis, and 3D P&L probability surface visualization — built for any stock, index, or asset CSV data.

![QuantLens Dashboard](https://img.shields.io/badge/version-3.0-00f5d4?style=flat-square) ![License](https://img.shields.io/badge/license-MIT-7b2fff?style=flat-square) ![Zero Dependencies](https://img.shields.io/badge/dependencies-zero-06d6a0?style=flat-square) ![Single File](https://img.shields.io/badge/build-single--file-ffd60a?style=flat-square)

---

## What is this?

QuantLens is a **single HTML file** quant risk dashboard that runs entirely in the browser — no server, no npm, no Python. Drop it in a repo, open it in a browser, and you have a full institutional-grade Monte Carlo engine.

Built with the **NIFTY Oil & Gas** index (Oct 2025 – Feb 2026) baked in as the default dataset. Upload any CSV to analyze your own data instantly.

---

## Features

### Monte Carlo Engine
- **Geometric Brownian Motion (GBM)** simulation with fat-tail correction (κ multiplier)
- Up to **1000 paths** over a configurable horizon (21 – 504 days)
- Calibrated drift (μ) and volatility (σ) auto-extracted from real data
- Live confidence bands, median path, and GBM expected value overlay
- Final price distribution histogram (green = profit, red = loss)

### Price Analysis
- Close price with **EMA-20 and EMA-50** overlays
- Daily returns distribution histogram with skew visualization
- Rolling 20-day realized volatility (annualized)

### Risk & VaR
- **Value at Risk (VaR)** at 99% and 95% confidence — historical parametric
- **CVaR / Expected Shortfall** — average loss beyond VaR
- Skewness and excess kurtosis (fat-tail detection)
- Peak-to-trough **drawdown curve**
- Rolling **Sharpe Ratio** (20-day window, RBI 6.5% risk-free rate)

### 3D P&L Probability Surface
- Full **WebGL Three.js** surface: X = time horizon, Y = price target, Z = probability
- 32×32 resolution grid with **3-pass Gaussian smoothing**
- Clean row/column grid lines (not raw wireframe)
- 4-light rig: key, fill, rim, and bottom bounce
- Smooth heat-map gradient: red → amber → cyan
- **Drag to rotate**, scroll to zoom, touch-enabled
- Auto-rotate toggle, rebuild on demand

### Multi-Dataset Support
- Upload **any CSV** — NSE, BSE, Yahoo Finance, Alpha Vantage, Zerodha, Upstox
- Intelligent **column mapper** — works even if columns are named differently
- Unlimited datasets — each gets a color-coded tab in the header
- **Compare panel** — overlay all datasets: raw prices, normalized returns (base 100), rolling vol
- Remove datasets with one click

---

## Live Demo

Deploy to **Netlify Drop** in 30 seconds:
1. Go to [app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag `quant_dashboard_v3.html` onto the page
3. Share the live URL

Or enable **GitHub Pages**:
1. Rename `quant_dashboard_v3.html` → `index.html`
2. Push to your repo
3. Go to **Settings → Pages → Deploy from `main` branch → root**
4. Your dashboard is live at `https://yourusername.github.io/your-repo`

---

## Quick Start

```bash
# Clone the repo
git clone https://github.com/yourusername/quantlens.git
cd quantlens

# Open directly in browser — no install needed
open quant_dashboard_v3.html        # macOS
start quant_dashboard_v3.html       # Windows
xdg-open quant_dashboard_v3.html    # Linux
```

Or serve locally (recommended for CSV uploads on some browsers):

```bash
# Python
python -m http.server 8080
# then open http://localhost:8080/quant_dashboard_v3.html

# Node
npx serve .
# then open http://localhost:3000/quant_dashboard_v3.html
```

---

## Using Your Own Data

### Step 1 — Get a CSV

| Source | How to Export |
|--------|--------------|
| **Yahoo Finance** | Search ticker → Historical Data → Download |
| **NSE India** | nseindia.com → Historical Data → Download CSV |
| **Screener.in** | Company page → Export |
| **Zerodha / Upstox** | Platform → Reports → P&L / Holdings CSV |
| **Alpha Vantage** | API export or web download |

### Step 2 — Upload

Click **Upload CSV** (top-right) or go to the **Upload Data** panel and drag your file in.

### Step 3 — Map Columns

A column mapper appears. Tell QuantLens which column is:
- **Date** — any date format works
- **Close** — required
- **Open / High / Low** — optional

### Step 4 — Analyze

Hit **Apply & Analyze**. The dashboard:
- Auto-calibrates drift (μ) and volatility (σ) from your data
- Updates all MC parameter sliders
- Makes the dataset available in all panels and the Compare view

---

## CSV Format

QuantLens auto-detects columns. It works with any of these formats out of the box:

```
# Yahoo Finance
Date,Open,High,Low,Close,Adj Close,Volume

# NSE India
Index Name,Date,Open,High,Low,Close

# Generic OHLC
date,open,high,low,close,volume

# Minimal (just what you need)
Date,Close
```

The column mapper handles everything else — rename, skip, or remap as needed.

---

## Dashboard Panels

| Panel | Description |
|-------|-------------|
| **Monte Carlo** | GBM simulation paths, confidence band, final distribution |
| **Price Analysis** | OHLC close, EMA overlays, returns histogram, rolling vol |
| **Risk & VaR** | VaR, CVaR, drawdown, rolling Sharpe |
| **3D Surface** | P&L probability surface — drag, zoom, rotate |
| **Compare** | Multi-dataset overlay, normalized returns, vol comparison |
| **Upload Data** | CSV import with column mapper and dataset cards |
| **Insights** | Auto-generated quant analysis from real data stats |

---

## MC Parameters (Sidebar)

| Parameter | What it controls |
|-----------|-----------------|
| **Horizon (days)** | How far forward to simulate (21 – 504) |
| **Simulations** | Number of random paths (100 – 1000) |
| **Confidence** | Width of the confidence band (50 – 99%) |
| **Ann. Drift %** | Expected annualized return — auto-set from data |
| **Ann. Vol %** | Annualized volatility — auto-set from data |
| **Fat-tail κ** | Multiplier on random shocks — 1.0 = pure GBM, 1.4 = realistic fat tails |

---

## The Math

### Geometric Brownian Motion

Each simulated path follows:

```
S(t+1) = S(t) × exp( (μ - σ²/2)·Δt + σ·κ·Z·√Δt )
```

Where:
- `μ` = daily drift (annualized / 252)
- `σ` = daily volatility (annualized / √252)
- `κ` = fat-tail multiplier (corrects for excess kurtosis)
- `Z` = standard normal random variable (Box-Muller transform)

### VaR / CVaR

```
VaR(α)  = -quantile(returns, 1-α) × S₀
CVaR(α) = -mean(returns below VaR threshold) × S₀
```

### Sharpe Ratio (Rolling)

```
Sharpe = (μ_window - RF) / σ_window × √252
```

RF = 6.5% annualized (RBI repo rate proxy)

### 3D Surface

For each (horizon T, target price P) cell:

```
prob(T, P) = count(S_T ≥ P) / N_simulations
```

Smoothed with 3-pass 5-tap Gaussian kernel before rendering.

---

## Tech Stack

| Library | Version | Purpose |
|---------|---------|---------|
| [Three.js](https://threejs.org) | r128 | 3D WebGL surface |
| [Chart.js](https://chartjs.org) | 4.4.1 | 2D charts |
| [Google Fonts](https://fonts.google.com) | — | Syne + JetBrains Mono |

Zero npm dependencies. Zero build step. Zero server required.

---

## File Structure

```
quantlens/
├── quant_dashboard_v3.html   ← entire app (rename to index.html for GitHub Pages)
└── README.md
```

Everything — HTML, CSS, JS, data — is in one file. The CSV you upload is processed entirely client-side and never leaves your browser.

---

## Roadmap

- [ ] Export simulation results as CSV
- [ ] Options pricing (Black-Scholes overlay)
- [ ] Backtesting mode — replay historical signals
- [ ] Correlation heatmap for multi-dataset view
- [ ] Dark/light theme toggle
- [ ] PWA support (offline mode)

---

## Default Dataset

The dashboard ships with **NIFTY Oil & Gas** index data:

| Field | Value |
|-------|-------|
| Period | 01 Oct 2025 – 27 Feb 2026 |
| Sessions | 102 trading days |
| Start | ₹11,304.20 |
| End | ₹12,264.90 |
| Return | +8.50% |
| Ann. Volatility | 15.53% |
| Sharpe Ratio | 1.375 |
| Max Drawdown | -8.37% |
| Excess Kurtosis | 1.800 |

---

## License

MIT — use it, fork it, build on it.

---

## Author

Built with [Claude](https://claude.ai) · Anthropic

---

> **Disclaimer:** This tool is for educational and research purposes only. Nothing in this dashboard constitutes financial advice. Always do your own research before making investment decisions.
