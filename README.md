<p align="center">
  <img src="assets/banner.svg" alt="Awesome Git-Integrated Data Notebooks Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Git-Integrated-Data-Notebooks/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Git-Integrated-Data-Notebooks?style=flat-square&logo=github" alt="GitHub_Stars"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Git-Integrated-Data-Notebooks/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome Git-Integrated Data Notebooks

**Curated List of SaaS Platforms & Open-Source GitHub Projects for Version-Controlled Data Notebooks**  
*Focused on Git-Integrated Notebooks, Plain-Text & Reactive Python/Markdown Workflows, Semantic Notebook Diffing, and CI/CD Data Analytics*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Git-Integrated Data Notebooks**. These tools solve the historical challenges of binary/JSON `.ipynb` notebook version control by offering native Git synchronization, plain-text Python/Markdown notebook serialization, semantic cell diffing and merging, automated CI/CD notebook execution, and reproducible collaborative analytics.

---

## 📑 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [⭐ Star History](#-star-history)

---

## 📊 Sector Overview & Market Dynamics

The dedicated **Data Science Notebook Platform** market reached an estimated **$2.8 billion in 2025** and continues expanding at a projected **13.2%–16.5% CAGR** through the early 2030s, with cloud-based notebooks accounting for roughly **72%–75%** of total revenue.

The sector is **highly fragmented** rather than winner-take-all: hyperscalers (Microsoft, AWS, Google) and unified data platforms (Databricks) capture massive enterprise compute workloads, while developer code-hosting giants (GitHub, GitLab, Atlassian) and specialized collaborative startups (Hex, Deepnote, Mode) compete alongside an open-source core anchored by Project Jupyter and reactive plain-text alternatives like marimo.

---

## ☁️ SaaS / Hosted Platforms

*Sorted by Company Size (Market Cap / Valuation / Revenue, descending).*

| Platform | Description | Company Size (Valuation / Revenue) | Pricing (Starting Paid Tier) | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[GitHub (Codespaces & Rich Notebook Diffs)](https://github.com)** | Industry-standard developer platform featuring native rich Jupyter notebook rendering, visual cell diffs, GitHub Actions CI/CD execution, and cloud Codespaces environments. | **~$3.47T** market cap / **$331.8B** FY26 revenue (Microsoft) | **Team:** **$4/user/month** (3,000 Actions min/mo, 2 GB Packages storage, Codespaces access) | **Free Forever:** Unlimited public/private repos, **2,000 Actions min/month** (private repos), 500 MB Packages storage, **120 Codespaces core-hours + 15 GB storage/month** (personal accounts). |
| **[Azure DevOps](https://microsoft.com)** | Microsoft's enterprise Git hosting and CI/CD suite integrating seamlessly with Azure Machine Learning, Microsoft Fabric notebooks, and automated release pipelines. | **~$3.47T** market cap / **$331.8B** FY26 revenue (Microsoft) | **Basic:** **$6/user/month** (starting from the 6th user) | **Free Forever:** **First 5 Basic users free** + unlimited free Stakeholders; **1,800 Microsoft-hosted CI/CD min/month** (1 parallel job) + **2 GiB Azure Artifacts storage**. |
| **[Databricks Git Folders (Repos)](https://databricks.com)** | Native workspace Git integration in Databricks enabling branch management, pull request reviews, CI/CD job orchestration, and `.py`/`.ipynb` notebook synchronization. | **$236B** valuation / **$8B+** ARR (2026) | Starts at **$0.07–$0.15/DBU** (ML/Jobs) and **$0.40+/DBU** (All-Purpose interactive compute) | **Free Edition:** Forever free for learning; serverless notebooks only, 1× 2X-Small SQL warehouse, max 5 concurrent job tasks. **Free Trial:** 28-day trial with ~$400 in platform credits. |
| **[Bitbucket](https://bitbucket.org)** | Atlassian's Git repository management service with pull request workflows, Bitbucket Pipelines automation, and Jira integration for data science teams. | **~$32.4B** market cap / **$6.57B** FY26 revenue (Atlassian) | **Standard:** **$3.65/user/month** (unlimited users, 2,500 build min/mo) | **Free Forever:** Up to **5 users**, unlimited private/public repos, **50 build minutes/month**, **1 GB workspace storage**. |
| **[GitLab](https://gitlab.com)** | Integrated DevSecOps platform offering cleaner markdown-backed Jupyter notebook diffs, built-in CI/CD pipelines for automated notebook testing, and container registries. | **~$8.8B** market cap / **$955.2M** FY26 revenue | **Premium:** **$29/user/month** (billed annually; 10,000 CI/CD min/mo, 500 GiB storage/project) | **Free Forever:** Max **5 users per top-level group**, **400 CI/CD compute minutes/month**, **10 GiB storage/project**. |
| **[Mode (ThoughtSpot)](https://mode.com)** | Collaborative BI and SQL/Python/R notebook platform offering GitHub integration to sync report definitions, queries, and versioned analytics code. | **~$4.2B–$4.4B** valuation / **$150M+** ARR (ThoughtSpot) | **ThoughtSpot Essentials:** **$25/user/month** (billed annually, 5–50 users, 25M rows) or **$0.10/credit** | **Mode Studio (Free Forever):** Up to **3 users**, SQL/Python/R support, private DB connections. **Paid Tiers:** **14-day free trial** (no credit card required). |
| **[dbt Cloud](https://getdbt.com)** | Managed analytics engineering platform built around Git-backed SQL/Python transformations, automated CI pull-request checks, and interactive data exploration. | **~$4.2B** valuation / **$100M+** ARR (dbt Labs) | **Starter:** **$100/user/month** (up to 5 developer seats, 15,000 model builds/mo, 1 project) | **Developer (Free Forever):** **1 developer seat**, **1 project**, up to **3,000 successful model builds/month** (Semantic Layer excluded). |
| **[Hex](https://hex.tech)** | Collaborative SQL, Python, and R data workspace featuring built-in version history, two-way GitHub/GitLab repository sync, and interactive data app publishing. | **$1.2B** valuation (Series D, Oct 2026) | **Professional:** **$36/editor/month** (30-day history, Medium compute); **Team:** **$75/editor/month** (adds GitHub sync) | **Community (Free Forever):** Up to **3 project authors**, **7-day version history**, small compute profiles, up to **5 published apps**. |
| **[Posit Connect](https://posit.co)** | Enterprise publishing platform deploying Git-backed Jupyter, Quarto, R Markdown, Streamlit, and Shiny notebooks directly from version control on commit or schedule. | Private PBC (est. tens to hundreds of $M revenue) | **Connect Cloud Basic:** **$19/month** (8 GB RAM, 2 CPUs, 100 credits, 25 apps); **Advanced:** **$249/mo** (5 seats) | **Connect Cloud Free:** Forever free with **4 GB RAM, 1 CPU, 20 monthly usage credits**. **Self-Hosted Enterprise:** **30-day full-feature free trial**. |
| **[Deepnote](https://deepnote.com)** | Cloud-native collaborative data science notebook supporting real-time multiplayer editing, GitHub/GitLab commit & push integration, and scheduled cloud jobs. | **$96M** valuation / **~$4M–$5M** ARR | **Team:** **$39/editor/month** (billed annually) or **$49/editor/month** (monthly); viewers free | **Free Forever:** Up to **3 editors** (unlimited viewers), **5 projects max**, unlimited Basic machines (5 GB RAM, 2 vCPU), **7-day revision history**. |

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending).*

- **[marimo](https://github.com/marimo-team/marimo)** [![GitHub_Stars](https://img.shields.io/github/stars/marimo-team/marimo?style=social&color=white)](https://github.com/marimo-team/marimo/stargazers)  
  Next-generation reactive Python notebook stored as pure, Git-friendly `.py` files with zero hidden state, built-in SQL cells, and instant deployment as web apps.

- **[Jupytext](https://github.com/mwouts/jupytext)** [![GitHub_Stars](https://img.shields.io/github/stars/mwouts/jupytext?style=social&color=white)](https://github.com/mwouts/jupytext/stargazers)  
  Essential open-source Jupyter plugin that pairs `.ipynb` files with clean plain-text `.py`, `.md`, or `.qmd` scripts for effortless Git diffing, merging, and IDE editing.

- **[Papermill](https://github.com/nteract/papermill)** [![GitHub_Stars](https://img.shields.io/github/stars/nteract/papermill?style=social&color=white)](https://github.com/nteract/papermill/stargazers)  
  Tool for parameterizing, executing, and analyzing Jupyter notebooks in automated CI/CD pipelines and scheduled workflows.

- **[Quarto](https://github.com/quarto-dev/quarto-cli)** [![GitHub_Stars](https://img.shields.io/github/stars/quarto-dev/quarto-cli?style=social&color=white)](https://github.com/quarto-dev/quarto-cli/stargazers)  
  Open-source scientific and technical publishing system turning plain-text `.qmd` Markdown and Jupyter notebooks into reproducible reports, websites, and presentations via Git.

- **[Pluto.jl](https://github.com/fonsp/Pluto.jl)** [![GitHub_Stars](https://img.shields.io/github/stars/fonsp/Pluto.jl?style=social&color=white)](https://github.com/fonsp/Pluto.jl/stargazers)  
  Lightweight, reactive notebook environment for Julia where notebooks are saved as pure, deterministic, version-controllable `.jl` scripts.

- **[Jupyter Book](https://github.com/executablebooks/jupyter-book)** [![GitHub_Stars](https://img.shields.io/github/stars/executablebooks/jupyter-book?style=social&color=white)](https://github.com/executablebooks/jupyter-book/stargazers)  
  Open-source tool for building publication-quality computational books and documentation directly from Git-hosted Jupyter notebooks and MyST Markdown.

- **[nbdime (Jupyter Notebook Diff and Merge)](https://github.com/jupyter/nbdime)** [![GitHub_Stars](https://img.shields.io/github/stars/jupyter/nbdime?style=social&color=white)](https://github.com/jupyter/nbdime/stargazers)  
  Official Jupyter tool providing content-aware semantic diffing and three-way merging for `.ipynb` notebooks in both terminal CLI and web UI views.

- **[nbconvert](https://github.com/jupyter/nbconvert)** [![GitHub_Stars](https://img.shields.io/github/stars/jupyter/nbconvert?style=social&color=white)](https://github.com/jupyter/nbconvert/stargazers)  
  Official Jupyter utility for converting `.ipynb` notebooks into clean `.py` scripts, HTML, PDF, and Markdown artifacts in Git CI/CD pipelines.

- **[JupyterLab Git (`jupyterlab-git`)](https://github.com/jupyterlab/jupyterlab-git)** [![GitHub_Stars](https://img.shields.io/github/stars/jupyterlab/jupyterlab-git?style=social&color=white)](https://github.com/jupyterlab/jupyterlab-git/stargazers)  
  Official JupyterLab extension providing a full graphical Git client inside the notebook interface for staging, committing, branching, visual diffing, and pushing.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit a PR with a short explanation.

⭐ Star the repo if you find it useful!

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Git-integrated data notebooks must enforce secret scanning and output stripping to prevent accidental commits of API keys, credentials, or sensitive PII in cell outputs.

---

## 💖 Support

Thank you for exploring **Awesome Git-Integrated Data Notebooks**! If you find this curated list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your data science & engineering community
- ☕ **Buying a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

---

##  Star History
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Git-Integrated-Data-Notebooks&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Git-Integrated-Data-Notebooks&type=date&legend=top-left)

## ⭐ Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Git-Integrated-Data-Notebooks&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Git-Integrated-Data-Notebooks_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Git-Integrated-Data-Notebooks_growth.svg">
  </picture>
</a>
