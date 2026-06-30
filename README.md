<p align="center">
  <img src="./assets/banner.png" width="900" alt="DataGuard Banner">
</p>

<div align="center">

# DataGuard

[![Marketplace](https://vsmarketplacebadges.dev/version-short/dataguard-team.dataguard-ext.svg?label=Marketplace&style=flat-square)](https://marketplace.visualstudio.com/items?itemName=dataguard-team.dataguard-ext)
[![Downloads](https://vsmarketplacebadges.dev/downloads-short/dataguard-team.dataguard-ext.svg?label=Downloads&style=flat-square&color=teal)](https://marketplace.visualstudio.com/items?itemName=dataguard-team.dataguard-ext)<br>
[![License](https://img.shields.io/badge/License-Proprietary-gold?style=flat-square)](./LICENSE)
[![VS Code](https://img.shields.io/badge/VS_Code-Latest_Stable-blue?style=flat-square)](https://code.visualstudio.com/download/)

### AI-Assisted Dataset Analysis & Cleaning Inside Visual Studio Code

Inspect • Visualize • Clean • Generate Insights

Stay inside your editor. Explore datasets faster.

</div>

---

# Table of Contents

* [Overview](#-overview)
* [Why DataGuard](#-why-dataguard)
* [Features](#-features)
* [Design Goals](#-design-goals)
* [Supported Formats](#-supported-formats)
* [Smart Activation](#-smart-activation)
* [Screenshots](#-screenshots)
* [Demonstration](#-demonstration)
* [Dataset Attribution](#-dataset-attribution)
* [Workflow](#-workflow)
* [Installation](#-installation)
* [Requirements](#-requirements)
* [Tech Stack](#-tech-stack)
* [Privacy](#-privacy)
* [Performance](#-performance)
* [Distribution](#-distribution)
* [Security](#-security)
* [License](#-license)
* [Team](#-team)

---

# 📗 Overview

DataGuard is a Visual Studio Code extension designed to make dataset exploration feel native to the editor experience.

Open a supported dataset to instantly access an interactive workspace for analysis, visual inspection, visualization, and safe cleaning operations — without switching to notebooks, or external tools.

Core processing runs locally.

> [!TIP]
> AI capabilities can be enabled for deeper dataset insights.

---

# 🎯 Why DataGuard

Traditional dataset workflows usually involve unnecessary context switching:

```text
Open Dataset
→ Launch Notebook
→ Inspect
→ Clean
→ Export
→ Return to Editor
```

DataGuard reduces that workflow into a single environment.

### 📓 Principles

- Local-first execution
- Fast feedback loops
- Minimal context switching
- Safe modification workflow
- Optional AI augmentation

---

# ✨ Features

## 📊 Dataset Analysis

- Automatic dataset profiling
- Dataset overview and metadata
- Row and column inspection
- Column type detection
- Missing value analysis
- Duplicate discovery
- Statistical summaries

---

## 📈 Interactive Visualizations

- Dataset composition
- Numerical distributions
- Missing value breakdown
- Column exploration
- Interactive charts

---

## 🧹 Data Cleaning

Perform cleaning operations directly inside VS Code:

- Remove duplicates
- Fill missing values
- Convert data types
- Column operations
- Safe save workflow

> [!NOTE]
> Changes are applied locally.

---

## 🤖 Optional AI Insights

Configure an AI provider to generate:

- Dataset summaries
- Pattern discovery
- Cleaning suggestions
- High-level observations

Compatible with configurable AI providers:

- OpenAI
- Anthropic
- Google Gemini
- Groq
- Cohere

> [!NOTE]
> AI features are optional and remain disabled until explicitly configured.

---

# 🎯 Design Goals

- [x] Fast startup  
- [x] Local-first processing  
- [x] Minimal workflow interruption  
- [x] Safe cleaning operations  
- [x] Optional AI assistance

---

# 🧩 Supported Formats

| Format | Supported |
| ------ | --------- |
| CSV    | ✅        |
| TSV    | ✅        |
| JSON   | ✅        |

---

# ⚡ Smart Activation

DataGuard activates only for supported dataset files.

To avoid unnecessary interruptions during development workflows, common project and configuration JSON files are intentionally ignored.

Examples:

```text
package.json
package-lock.json
tsconfig.json
jsconfig.json
launch.json
settings.json
extensions.json
tasks.json
manifest.json
devcontainer.json
```

---

# 📸 Screenshots

## Profile Dataset

<p align="center">
<img src="./screenshots/overview.jpg" width="900" alt="Dataset Overview Screen">
</p>

---

## Explore Dashboard

<p align="center">
<img src="./screenshots/dashboard.jpg" width="900" alt="Dashboard Screen">
</p>

---

## Clean Data

<p align="center">
<img src="./screenshots/cleaning.jpg" width="900" alt="Data Cleaning Screen">
</p>

---

## AI Insights (Optional)

<p align="center">
<img src="./screenshots/ai_insights.jpg" width="900" alt="Ai Insights Screen">
</p>

---

# 🎥 Demonstration

Watch the demo on YouTube:

<p align="center">
  <a href="https://www.youtube.com/watch?v=omgiFJSrM9E">
    <img
      src="https://img.youtube.com/vi/omgiFJSrM9E/maxresdefault.jpg"
      alt="Watch Demo"
      width="900">
  </a>
</p>

---

# 🗃️ Dataset Attribution

Screenshots, demonstrations, and promotional materials shown in this repository may include examples generated using the `googleplaystore.csv` dataset.

Dataset source:

- L. Gupta, "Google Play Store Apps," Feb 2019. [Online]. Available: [Kaggle](https://www.kaggle.com/lava18/google-play-store-apps)

Usage purpose:

- Product demonstration
- Dashboard showcase
- Visualization examples
- Documentation screenshots

> [!IMPORTANT]
> DataGuard is not affiliated with, endorsed by, or associated with the dataset maintainers.

> [!NOTE]
> The extension itself is dataset-agnostic and supports analysis of user-provided datasets in supported formats.

---

# 🔄 Workflow

```text
Open Dataset
      ↓
Automatic Detection
      ↓
Local Processing
      ↓
Interactive Dashboard
      ↓
Visualize • Inspect • Clean
      ↓
Save Changes
```

---

# 🚀 Installation

## 🏬 Option 1 — Visual Studio Code Marketplace (Recommended)

1. Open Visual Studio Code
2. Open Extensions tab
3. Search for [DataGuard](https://marketplace.visualstudio.com/items?itemName=dataguard-team.dataguard)
4. Click Install
5. Open a supported dataset

---

## 📦 Option 2 — Install via GitHub Release (.vsix)

Repository releases include installable extension packages.

1. Open the [GitHub Releases page](https://github.com/DataGuard-team/DataGuard/releases)
2. Download the available `.vsix`
3. Open Visual Studio Code
4. Extensions → Install from VSIX
5. Select downloaded package

---

# ⚙️ Requirements

| Requirement | Version       |
| ----------- | ------------- |
| VS Code     | Latest Stable |
| Python      | 3.10+         |

DataGuard automatically detects required Python dependencies.

If manual installation is needed:

```bash
pip install pandas numpy
```

If Python path detection does not work:

Open Command Palette → `DataGuard: Set Python Path`

---

# 🏗️ Tech Stack

| Layer              | Technology            |
| ------------------ | --------------------- |
| Extension Platform | VS Code Extension API |
| Runtime            | TypeScript            |
| Processing         | Python                |
| Data Engine        | Pandas                |
| Visualization      | Chart.js              |
| Packaging          | VSCE                  |

---

# 🔒 Privacy

DataGuard processes datasets locally.

AI features require explicit configuration.

No data leaves your machine unless an AI provider is enabled.

---

# 📈 Performance

Performance depends on:

- Dataset size
- Available memory
- Python environment

> [!NOTE]
> Designed to support analysis across datasets of varying sizes.

---

# 📦 Distribution

DataGuard is available through:

## 🏬 Visual Studio Code Marketplace

Primary installation channel.

Install and update directly inside Visual Studio Code.

---

## 📦 GitHub Repository

This repository serves as a project showcase and distribution companion for the extension.

### 🧺 Repository contents

- README
- Branding assets
- Screenshots
- Demonstration material
- License
- Security policy
- VSIX release packages

> [!NOTE]
> This repository does not contain the extension source code. It is intended for distribution assets and release artifacts only.

> [!IMPORTANT]
> Release policy: Additional releases are published only when a new version of the extension is available.

---

# 🛡️ Security

Security practices and responsible reporting guidance are available in: [SECURITY.md](./SECURITY.md)

---

# 📄 License

Usage rights and restrictions are documented in the [LICENSE](./LICENSE) file.

> [!NOTE]
> Commercial use and redistribution are prohibited unless explicitly permitted by the license.

---

# 🤝 Team

Built and maintained by the DataGuard Team.

## Individuals Behind DataGuard

### Krishna Yadav

Lead Developer

[See Profile ↗](https://github.com/kr1shna-yadav)

---

### Sachin Vishwakarma

Developer

[See Profile ↗](https://github.com/Sachin213-stack)

---

### Nikhil Vishwakarma

Developer

[See Profile ↗](https://github.com/nikhill-vishwakarma)

---

## Explore the Team

[View all team members ↗](https://github.com/orgs/DataGuard-team/people)

---

<div align="center">

Made for faster dataset workflows inside Visual Studio Code.

</div>