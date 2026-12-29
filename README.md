# Anas Sayed — AI/ML & FinTech Portfolio

[![Live Portfolio](https://img.shields.io/badge/Live_Portfolio-anassayed27.github.io-4f46e5?style=for-the-badge&logo=google-chrome&logoColor=white)](https://anassayed27.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-anassayed27-0077b5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/anassayed27)
[![GitHub](https://img.shields.io/badge/GitHub-AnasSayed27-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/AnasSayed27)
[![Email](https://img.shields.io/badge/Email-anas.sayed004%40gmail.com-ea4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:anas.sayed004@gmail.com)

Welcome to the repository powering my personal engineering portfolio hosted on **GitHub Pages**: [anassayed27.github.io](https://anassayed27.github.io).

---

## 👨‍💻 Professional Positioning

> **AI Engineer | FinTech & Decision Intelligence**  
> *Building explainable risk engines, autonomous agents, and production-grade financial AI.*

I specialize in **Decision Intelligence**, bridging the gap between rigorous machine learning research and high-stakes production environments. My work focuses on:
- **Credit Risk Modeling & RegTech**: Building explainable risk scoring engines with Account Aggregator integration and explainable AI (SHAP).
- **Autonomous Agent Swarms & GenAI**: Orchestrating multi-agent systems and custom RAG retrieval engines.
- **Production-Grade MLOps**: Packaging models into containerized microservices using Docker and FastAPI.

---

## 💼 Professional Experience

### Software Development and Automation Intern — Raman and Weil Pvt. Ltd.
*December 2026 – Present | Mumbai, India (Hybrid) · Reporting to Head of Supply Chain Management*

- Own the end-to-end delivery (scratch to deployment) of multiple standalone internal software projects replacing manual, Excel-driven supply chain workflows, targeted for consolidation into a single unified interface.
- Currently building a **Sales Forecasting System** with a **Python**-based backend to automate demand forecasting processes previously managed in spreadsheets.
- Partner directly with supply chain leadership to scope operational bottlenecks and select fit-for-purpose tooling for each automation module.

### Machine Learning Engineer Trainee (OJT) — Fusion Klassroom Edutech Limited
*December 2025 – May 2026 | Mumbai, India*

- Ran a Gemini-assisted extraction pipeline converting 10+ hours of long-form educational video audio into structured concept records under a fixed 20+ field training schema.
- Wrote Python (pandas, NumPy) schema-validation and cleaning scripts (null/duplicate/format checks) paired with human-in-the-loop QA against source audio/video to maintain labeling accuracy.

---

## 🚀 Featured Flagship Projects

| Project | Domain | Architecture & Highlights | Repository |
|---|---|---|---|
| **[DevDocs AI v2](https://github.com/AnasSayed27/DevDocs_AI-v2)** | GenAI / Custom RAG | An 837-LOC (`src/`, 1,146 LOC with benchmark) standalone NumPy RAG microservice (`MarkdownChunker` + cosine similarity) in non-root Dockerized FastAPI, with Gemini abstention (`threshold=0.3`), `X-API-Key` auth, OWASP LLM01 escaping, and pure-NumPy TF-IDF benchmark (`Hit@1/MRR=1.0`, `4/25` in-domain, `4/5` OOD abstained; `17` pytest, CI gates). | [GitHub](https://github.com/AnasSayed27/DevDocs_AI-v2) |
| **[DiscoveryLens Core](https://github.com/AnasSayed27/DiscoveryLens_Core)** | FinTech / Agentic AI | A 1,449-LOC 3-stage context-isolated pipeline (`Gather → Skeptic → Synthesize`) in FastAPI SSE with fail-closed Pydantic v2 contracts, a `Decimal`/canonical JSON `SHA-256` ledger, and OWASP `ASI01/02/07/08` & `LLM02` controls (`54` test functions / `77` parametrized pytest checks). | [GitHub](https://github.com/AnasSayed27/DiscoveryLens_Core) |
| **[StockLens](https://github.com/AnasSayed27/stock-screener)** | Quantitative Finance / AI Agents | Fundamental analysis and stock screening engine for Indian equities (NSE). Evaluates stocks using an 11-criteria quality score and margin-of-safety valuation, with autonomous AI research agents for in-depth company synthesis. | [GitHub](https://github.com/AnasSayed27/stock-screener) |
| **[CreditSense](https://github.com/AnasSayed27/CreditSense)** | FinTech / Credit Risk | A 2,017-LOC Dockerized credit risk scoring API (20-feature Setu FIP-2 cashflow extractor, XGBoost + SHAP) trained leakage-free on Indian CIBIL Kaggle (12-feature) and synthetic Setu FIP-2 (20-feature) profiles, with live Setu AA sandbox flows, HMAC-SHA256 webhook verification, an end-to-end STRIDE threat model, and 17/18 OWASP API security findings resolved. | [GitHub](https://github.com/AnasSayed27/CreditSense) |
| **[Multi-Crop Plant Disease Detection](https://github.com/AnasSayed27/Multi-Crop_Plant_Disease_Detection)** | Computer Vision / AgriTech | Academic mini-project: Dual-Head Vision Transformer (ViT) platform classifying across 55+ crop species and 170+ disease types. Includes MobileNetV2 comparisons, OWASP-reviewed JWT authentication, and automated PDF clinical reports via FastAPI. | [GitHub](https://github.com/AnasSayed27/Multi-Crop_Plant_Disease_Detection) |
| **[GoalsApp](https://github.com/AnasSayed27/GoalsApp)** | Mobile Development / Productivity | Gamified productivity mobile application built with React Native and Expo. Implements a 12-week goal execution methodology with nested sub-goals, weekly tasks, GitHub-style consistency heatmaps, and dynamic ranking tiers. | [GitHub](https://github.com/AnasSayed27/GoalsApp) |

---

## 🛠️ Engineered From Scratch

| Project | Focus / Domain | End-to-End Implementation | Repository |
|---|---|---|---|
| **[DevDocs AI](https://github.com/AnasSayed27/AI-ML-Portfolio/tree/main/DevDocs-AI-RAG-Chatbot)** | GenAI / Information Retrieval | RAG retrieval layer built from scratch using pure NumPy cosine similarity and Hugging Face embeddings without external vector databases. | [GitHub](https://github.com/AnasSayed27/AI-ML-Portfolio/tree/main/DevDocs-AI-RAG-Chatbot) |
| **[Enterprise Credit & Macro Engine](https://github.com/AnasSayed27/AI-Finance-Enterprise)** | Credit Risk / RegTech | Parsimonious 5-feature XGBoost model with SHAP explainability, macro ETL (yfinance/fredapi), ADF time-series stationarity tests, and Dockerized FastAPI. | [GitHub](https://github.com/AnasSayed27/AI-Finance-Enterprise) |
| **[SubSlash AI](https://github.com/AnasSayed27/AI-ML-Portfolio/tree/main/SubSlash-AI-Marketing-Agents)** | AI Agents / FinTech Marketing | 4-agent autonomous crew built with CrewAI and Google Gemini for market research, campaign strategy, and content generation. | [GitHub](https://github.com/AnasSayed27/AI-ML-Portfolio/tree/main/SubSlash-AI-Marketing-Agents) |
| **[Telco Customer Churn](https://github.com/AnasSayed27/AI-ML-Portfolio/tree/main/ClassificationProject(CustomerChurnPred))** | Supervised Classification | Binary classification pipeline with extensive EDA, categorical encoding, feature scaling, and model threshold tuning optimized for high churn recall. | [GitHub](https://github.com/AnasSayed27/AI-ML-Portfolio/tree/main/ClassificationProject(CustomerChurnPred)) |
| **[Used Car Price Regressor](https://github.com/AnasSayed27/AI-ML-Portfolio/tree/main/RegressionProject(CarPricePred))** | Supervised Regression | End-to-end regression modeling over 6,000+ vehicle records with engineered temporal features (car_age). Improved over an OLS baseline ($R^2 = 0.54$) to achieve an $R^2 = 0.69$ using Random Forest. | [GitHub](https://github.com/AnasSayed27/AI-ML-Portfolio/tree/main/RegressionProject(CarPricePred)) |

---

## 🛠️ Technical Arsenal

- **Credit Risk & Financial Intelligence**: XGBoost, SHAP (Explainable AI), Risk Modeling, Scorecards, Modern Portfolio Theory (MPT)
- **Generative AI & Autonomous Agents**: CrewAI, Multi-Agent Swarms, Custom RAG (NumPy Vector Retrieval), Hugging Face Embeddings, Google Gemini, LLMs
- **Financial Data Engineering**: Macro ETL (yfinance, fredapi), Time-Series Validation (ADF Tests), Pandas, NumPy, SQL (PostgreSQL, SQLite)
- **AI & Application Security**: OWASP Top 10 (Web & API), OWASP LLM Top 10, OWASP Agentic Top 10 (ASI 2026), MITRE ATLAS, STRIDE Threat Modeling, PortSwigger Web Security Academy, Practical Cryptography (Hashing, Signing, Encryption), Wireshark (JWT Analysis)
- **Systems, Networking & DevSecOps**: FastAPI (High-Performance REST APIs), Docker, Docker Compose, GitHub Actions CI/CD, `pip-audit`, `Trivy`, `gitleaks`, IAM Fundamentals, Secrets Management, Linux (Permissions, Services, SSH, Logs), TCP/IP, DNS, TLS/HTTPS, Sessions/Cookies, JWT, Streamlit, Next.js, React Native (Expo)

---

## 🌐 Site Architecture & Tech Stack

This website is statically deployed to GitHub Pages using:
- **HTML5 & CSS3 / SCSS**: Clean, mobile-responsive layout.
- **JavaScript**: jQuery, `jquery.scrollex` (scroll monitoring), `jquery.scrolly` (smooth scrolling).
- **Responsive Breakpoints**: Custom desktop sticky nav and mobile fixed header with scroll-padding.
- **Hosting**: GitHub Pages (`main` branch).

---

## 💻 Local Preview

To test or view the website locally on your computer:

1. **Clone the repository**:
   ```bash
   git clone https://github.com/AnasSayed27/AnasSayed27.github.io.git
   cd AnasSayed27.github.io
   ```

2. **Launch a local static server** (Python 3):
   ```bash
   python3 -m http.server 8000
   ```

3. **Open in browser**:
   Navigate to [http://localhost:8000](http://localhost:8000).

---

## 📜 Credits & License

- **Base Template**: Customized variant of *Stellar* designed by [AJ](https://twitter.com/ajlkn) for [HTML5 UP](https://html5up.net).
- **License**: Creative Commons Attribution 3.0 Unported ([CCA 3.0](https://html5up.net/license)).
- **Icons**: [Font Awesome](https://fontawesome.com).
- **Fonts**: [Source Sans Pro](https://fonts.google.com/specimen/Source+Sans+Pro) via Google Fonts.

---

&copy; Anas Sayed. All rights reserved.
