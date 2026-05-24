# 🧪 Policy Simulation Engine

[![MIT License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![HTML](https://img.shields.io/badge/HTML-5-orange)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS-3-blueviolet)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6-yellow)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Status](https://img.shields.io/badge/status-BETA-yellow)]()

> Agent-based policy impact simulation and scenario analysis for governance decision support — model the effects of policy decisions before implementation.

**Part of the [Axel Dev Group (ADG)](https://axeldevlab.com) portal ecosystem.**

---

## 🚀 Live Demo

Visit **[portal.axeldevlab.com](https://portal.axeldevlab.com)** → Navigate to **Policy Simulation Engine**

> ⚠️ Portal access requires login credentials. Contact the ADG team for access.

![Policy Simulation Engine Screenshot](docs/screenshot.png)

---

## ✨ Features

- 🧪 **Scenario Modeling** — Create and compare policy scenarios
- 📊 **Impact Analysis** — Quantitative impact assessment across multiple dimensions
- 🎯 **Agent-Based Simulation** — Model stakeholder behavior and policy response
- 📈 **Projection Charts** — Visualize policy outcomes over time
- 🔄 **Scenario Comparison** — Side-by-side scenario performance comparison
- 📋 **Policy Recommendations** — Data-driven policy suggestions
- 📅 **Time Horizon** — Short, medium, and long-term projections
- 🌙 **Dark Theme** — Analytical dashboard aesthetic
- 📱 **Responsive** — Desktop, tablet, and mobile ready

---

## 🏗️ Architecture

```
┌──────────────┐     ┌──────────────────────┐     ┌──────────────────┐
│   Browser    │────▶│   Portal API         │────▶│   PostgreSQL     │
│  (Vanilla    │     │   (Python FastAPI)   │     │   (datasci_db)   │
│   HTML/CSS/  │◀────│                      │◀────│                  │
│   JS)        │     │  /api/data/          │     │  policy.*        │
│              │     │  policy/*            │     │  simulation.*    │
└──────────────┘     └──────────────────────┘     └──────────────────┘
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| **Frontend** | Vanilla HTML5, CSS3 (custom properties), JavaScript (ES6+) |
| **Charts** | Chart.js (via CDN) |
| **Icons** | Font Awesome (via CDN) |
| **Backend** | Python FastAPI |
| **Database** | PostgreSQL 15 (`datasci_db`) |
| **Simulation** | Python + agent-based modeling framework |
| **Deployment** | Portal module viewer on `portal.axeldevlab.com` |

---

## 🎯 API Endpoints

| Endpoint | Description |
|----------|-------------|
| `/api/data/policy/scenarios` | Available policy scenarios |
| `/api/data/policy/simulate` | Run a policy simulation |
| `/api/data/policy/outcomes` | Historical simulation outcomes |
| `/api/data/policy/indicators` | Policy impact indicators |

---

## 📁 Repository Structure

```
policy-simulation-engine/
├── README.md               # This file
├── LICENSE                 # MIT License
├── CHANGELOG.md            # Version history
├── CONTRIBUTING.md         # How to contribute
├── src/
│   └── index.html          # Single-file app (production HTML)
├── docs/
│   └── screenshot.png      # App screenshot
├── data/
│   └── schema.md           # Database schema reference
├── scripts/
│   └── deploy.sh           # Deployment script
└── .github/
    └── workflows/          # GitHub Actions (future)
---

## 📄 License

MIT License — see [LICENSE](LICENSE).
