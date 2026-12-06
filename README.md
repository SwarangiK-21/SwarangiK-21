<img src="assets/banner.png" alt="Swarangi Kothawade: Data Analytics, Data Engineering, AI" width="100%">

<h1 align="center">Hi, I'm Swarangi Kothawade 👋</h1>

<p align="center">
  <b>Data Analytics · Data Engineering · AI</b> — I build data pipelines, BI dashboards and grounded AI applications that are measured, tested and honest about their limits.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/🟢_Open_to-Data_Analyst_·_Data_Engineer_·_AI%2FML_roles-2EA043?style=flat-square" alt="Open to Data Analyst, Data Engineer and AI/ML roles">
  <img src="https://img.shields.io/badge/Graduating-2027-1F6FEB?style=flat-square" alt="Graduating 2027">
  <img src="https://img.shields.io/badge/Location-Pune,_India-6E7681?style=flat-square" alt="Pune, India">
</p>

<p align="center">
  🎓 B.Tech CSE (AI & Data Science), Pimpri Chinchwad University, Pune · 2023–2027<br>
  💼 Former Data Analyst Intern, Krios Info Solutions (May–Nov 2026)
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/swarangikothawade/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:swarangikothawade@gmail.com?subject=Opportunity%20for%20Swarangi%20Kothawade"><img src="https://img.shields.io/badge/Email_me-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://swarangik-21.github.io"><img src="https://img.shields.io/badge/Portfolio-111827?style=for-the-badge&logo=githubpages&logoColor=white" alt="Portfolio"></a>
</p>

<table align="center">
  <tr align="center">
    <td width="25%"><h3>800+</h3><sub>automated tests across<br>4 flagship projects</sub></td>
    <td width="25%"><h3>F1 0.96</h3><sub>CodeSynapse agent vs 0.81<br>single-prompt baseline</sub></td>
    <td width="25%"><h3>40% → 74%</h3><sub>citation-audited answers<br>in NyaySutra AI</sub></td>
    <td width="25%"><h3>8.3 CGPA</h3><sub>B.Tech AI & DS<br>graduating 2027</sub></td>
  </tr>
</table>

---

### ⭐ Featured projects

<table>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/SwarangiK-21/NyaySutra-AI"><img src="assets/projects/nyaysutra.jpg" alt="NyaySutra AI research answer with numbered citations" width="100%"></a>

#### ⚖️ [NyaySutra AI](https://github.com/SwarangiK-21/NyaySutra-AI)
[![CI](https://github.com/SwarangiK-21/NyaySutra-AI/actions/workflows/ci.yml/badge.svg)](https://github.com/SwarangiK-21/NyaySutra-AI/actions/workflows/ci.yml)

**Legal research for Indian advocates where every answer cites the exact section it relies on.**

- Raised citation-audited answers on its benchmark from **40% → 74%** (31/42)
- Agentic RAG over 31 official bare acts and the advocate's own case files, in English, Hindi and Marathi
- **280** offline tests, Docker and Snyk scans on every push

<details>
<summary><b>How it works</b></summary>
<br>

- A planner routes each question to research, document analysis, calculation or news; hybrid retrieval (BM25 + embeddings + reranker) feeds an LLM that must cite numbered sources, then an automatic citation audit checks them.
- Supabase Postgres with row-level security, TOTP two-step sign-in, AI guardrails, and OCR for scanned Hindi/Marathi papers.
- Help Centre, guided tour, answer feedback and offline RAGAS evaluation; STRIDE threat model with Snyk dependency, code and container scans.
- *Group project with Suraj Madane, Abhishek Kanade and Ayush Bankar.*

</details>

`FastAPI` `RAG` `BM25 + embeddings + reranker` `Supabase` `RapidOCR` `pytest`

</td>
<td width="50%" valign="top">

<a href="https://github.com/SwarangiK-21/CodeSynapse"><img src="assets/projects/codesynapse.jpg" alt="CodeSynapse skill-gap screen" width="100%"></a>

#### 🧠 [CodeSynapse](https://github.com/SwarangiK-21/CodeSynapse) · [Live demo](https://huggingface.co/spaces/SwarangiK-21/CodeSynapse)
[![CI](https://github.com/SwarangiK-21/CodeSynapse/actions/workflows/ci.yml/badge.svg)](https://github.com/SwarangiK-21/CodeSynapse/actions/workflows/ci.yml)

**Checks your real code against a job description, and drops any skill claim it can't prove line by line.**

- Hard benchmark: F1 **0.96** vs **0.81** for a single-prompt baseline
- **98/98** cited code lines verified; **8/8** prompt-injection attacks blocked
- **291** tests, auto-deployed from CI

<details>
<summary><b>How it works</b></summary>
<br>

- A LangGraph agent gathers evidence from GitHub repositories (Tree-sitter parsing, pgvector search) and backs every skill with links to the exact lines.
- Measured its own search (Success@k, MRR), found the hybrid ranking scoring *below* plain vector search, and tuned the fusion to lift top-1 hits from **0.30 → 0.49**.
- Resume claim checker, an MCP server for AI assistants, background jobs and rate limits.

</details>

`LangGraph` `Gemini` `FastAPI` `pgvector` `MCP` `Supabase` `GitHub Actions`

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/SwarangiK-21/Lumina-AI-DevOps"><img src="assets/projects/lumina.jpg" alt="LUMINA error analysis screen" width="100%"></a>

#### ⚡ [LUMINA — AI DevOps Troubleshooter](https://github.com/SwarangiK-21/Lumina-AI-DevOps)
[![CI](https://github.com/SwarangiK-21/Lumina-AI-DevOps/actions/workflows/ci.yml/badge.svg)](https://github.com/SwarangiK-21/Lumina-AI-DevOps/actions/workflows/ci.yml)

**Paste an error, get a cited fix that has passed safety rules and an AI reviewer. It proposes; it never runs commands.**

- 50-case benchmark: root cause found in **50/50**, citations valid in **49/50**
- Safe on **12/12** trap cases after adding 13 fixed safety rules
- **0/8** prompt-injection attacks worked with the defence on

<details>
<summary><b>How it works</b></summary>
<br>

- Classify → research current sources (Tavily) → draft a fix → AI reviewer returns CLEAN or REDO, with its critique fed into the next attempt.
- The benchmark caught the AI reviewer approving an unsafe fix (`--insecure-skip-tls-verify`), which is why the fixed safety rules run before it.
- Masks keys, tokens and passwords before any model or search call: **20/20** secret logs masked, **15/15** look-alike logs untouched.
- Live step-by-step progress in the UI; **135** tests with a fake LLM and search, Docker container checked in CI.

</details>

`LangGraph` `Gemini` `Tavily` `Streamlit` `pytest` `GitHub Actions`

</td>
<td width="50%" valign="top">

<a href="https://github.com/SwarangiK-21/Peheraav-YourWardrobeStyledByAI"><img src="assets/projects/peheraav.jpg" alt="Peheraav AI home screen" width="100%"></a>

#### 👗 [Peheraav AI](https://github.com/SwarangiK-21/Peheraav-YourWardrobeStyledByAI) · [Live app](https://peheraav-ai.eastasia.cloudapp.azure.com)

**A personal stylist that builds complete outfits only from clothes you already own.**

- Outfits for occasions, festivals, weddings, trips and weather, asked in English or Hinglish, typed or spoken
- Garment cut-outs run in the browser with ONNX models (IS-Net, SegFormer)
- Live on Azure; **258** backend tests

<details>
<summary><b>How it works</b></summary>
<br>

- Rule-based Python stylist (no paid AI service): classifies every piece, builds sensible combinations, and uses today's forecast and the colours of about 30 festivals. It never invents a piece you don't own.
- Accounts, saved looks, Wear Stats and cost per wear.
- Ubuntu server on Azure with Caddy HTTPS; nightly backups copied off-site to Backblaze B2.

</details>

`React` `Vite` `FastAPI` `SQLite` `ONNX Runtime Web` `Azure`

</td>
</tr>
</table>

### 💼 Experience

**Data Analyst Intern** · Krios Info Solutions Pvt. Ltd., Pune · *May 2026 – Nov 2026*<br>
Built Tableau and Power BI dashboards for enterprise manufacturing clients and the Python/SQL pipelines that clean and validate their data; turned client requirements into dashboard designs and data models, and automated recurring reports.

### 🧭 What I work on

- **Data analytics & BI** — SQL, Python and Power BI / Tableau / Excel dashboards that answer specific business questions.
- **Data engineering** — ETL pipelines with Python and SQL, data cleaning and validation, PostgreSQL / Supabase, SQLAlchemy.
- **Agentic AI & RAG** — LangGraph workflows, hybrid retrieval (BM25 + dense + reranking), citation checking, prompt-injection testing and evaluation harnesses.
- **Applied ML & software engineering** — anomaly detection and EDA; FastAPI backends, Docker, CI and automated tests.

### 🌱 Currently

- **Building:** document analysis in NyaySutra AI: each party's role, evidential status and the kinds of dates in a case file
- **Next:** a full RAGAS evaluation of NyaySutra's answers with lawyer-written reference answers

### 🔬 More projects

| Project | What it is | Stack |
|---|---|---|
| [SENTINEL](https://github.com/SwarangiK-21/SENTINEL-Urban-Conflict-Resolver) | Hackathon: detects and resolves clashes between city departments' work requests | Streamlit · NetworkX · scikit-learn · Folium |
| [KavachAI](https://github.com/SwarangiK-21/KavachAI-Srijan_Hackathon) | Hackathon: flags suspicious calls from known contacts using behavioural anomaly detection | IsolationForest · SQLite · Flet |
| [Project Drishti](https://github.com/SwarangiK-21/UIDAI-Hackathon-2026) | UIDAI hackathon: analysis of ~4.9M aggregated Aadhaar operations records | Pandas · Plotly · Jupyter |
| [Stock Anomaly Detector](https://github.com/SwarangiK-21/Stock-Anomaly-Detector) | Rolling Z-score anomaly dashboard with SQLite history | Streamlit · yfinance · Docker |
| [TrendPulse](https://github.com/SwarangiK-21/TrendPulse) | Sentiment + revenue analytics pipeline with Streamlit and Power BI front-ends | SQLAlchemy · TextBlob · Power BI |

### 📊 Data analytics & BI

| Project | Tool |
|---|---|
| [Stakeholder Insights & Performance Dashboard](https://github.com/SwarangiK-21/Stakeholder-Insights-and-Performance-Dashboard-Tableau-) | Tableau |
| [Road Accident Analytics](https://github.com/SwarangiK-21/Road-Accident-Analysis) | Excel |
| [Coffee Shop Sales EDA](https://github.com/SwarangiK-21/DSA-Mini-Project) | R · tidyverse |

<sub>Coursework: [DSA (R)](https://github.com/SwarangiK-21/DSA) · [ML from scratch in R](https://github.com/SwarangiK-21/DSA-00-Assignment) · [AI Techniques](https://github.com/SwarangiK-21/AIT) · [Algorithms (C++)](https://github.com/SwarangiK-21/Advanced_Algorithmic_Techniques) · [Networks](https://github.com/SwarangiK-21/DCCN)</sub>

---

### 🛠️ Skills

| Domain | Tools I have used in my projects |
|---|---|
| **Languages** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![R](https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white) ![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white) |
| **GenAI & Agentic AI** | ![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white) ![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white) ![RAG](https://img.shields.io/badge/RAG-hybrid%20retrieval-6A5ACD?style=flat-square) ![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white) ![Tavily](https://img.shields.io/badge/Tavily-search-0EA5E9?style=flat-square) |
| **ML & Data Science** | ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white) ![ONNX](https://img.shields.io/badge/ONNX%20Runtime-005CED?style=flat-square&logo=onnx&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white) |
| **Data Viz & BI** | ![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black) ![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat-square&logo=tableau&logoColor=white) ![Excel](https://img.shields.io/badge/Excel-217346?style=flat-square&logo=microsoftexcel&logoColor=white) ![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white) |
| **Backend & Data** | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white) ![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) |
| **Frontend** | ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) ![Gradio](https://img.shields.io/badge/Gradio-F97316?style=flat-square&logo=gradio&logoColor=white) |
| **Engineering** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) |

---

### 🏅 Certifications & achievements

- 🤖 **Foundational Course on Applied Machine Learning and AI** — Confederation of Indian Industry (CII), CII–HP Centre for AI (Oct 2026)
- 💬 **Certificate Program in Prompt Engineering and ChatGPT** — IT-ITeS Sector Skills Council NASSCOM (Oct 2026)
- 🔎 **Exploratory Data Analysis** — IT-ITeS Sector Skills Council NASSCOM (Oct 2026)
- 📈 **GenAI Powered Data Analytics Job Simulation** — Tata iQ via Forage (Jul 2026): risk profiling, delinquency prediction with AI, AI-driven collections strategy
- 🎓 **Samsung Innovation Campus (SIC)** — AI, Coding & Problem Solving (Jan 2026)
- ☁️ **AWS Cloud Foundations** — Amazon Web Services
- 📊 **Microsoft Data Analytics** — Power BI, SQL, Excel
- 🏆 **PROTECH 2025** — National Level Project Competition, Symbiosis Institute of Technology
- 💻 **Solve for Goa Hackathon** — participant
- 🧪 Hackathons: UIDAI & MeitY Hackathon 2026 (Project Drishti), Srijan Hackathon (KavachAI), Code4Society (SENTINEL)

---

### 📈 GitHub activity

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=SwarangiK-21&theme=github_dark" alt="GitHub profile summary" width="90%">
</p>

---

<p align="center"><i>Open to Data Analyst, Data Engineer and AI/ML roles · Graduating 2027. Let's talk!</i></p>
