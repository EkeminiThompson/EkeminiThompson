# Ekemini Thompson

**Computer Science (AI) · Biomedical & Clinical Machine Learning · Senior Software Engineer · Founder, VerifyJobs.org**

I build machine learning systems that hold up outside the lab: **domain-adaptive models under distribution shift**, **calibrated and explainable clinical predictors**, and **leakage-safe, externally validated pipelines** across neuroimaging, EEG, and multimodal time-series data. Alongside my research, I fine-tune large language models, architect production ML microservices with automated drift monitoring, and write on AI governance and digital policy.

> **Open to Opportunities:** Seeking a **Postdoctoral Research position in AI for Biology, Biomedical Data Science, or Drug Discovery**—applying my background in out-of-distribution generalization, survival modeling, multimodal representation learning, and parameter-efficient adaptation (LoRA/PEFT) to **molecular foundation models**, **generative molecular design**, and **high-stakes clinical/biological systems**.

---

## 🔬 Research Focus

### Domain Adaptation & Time-Series Prognostics (2023–2026)
* **Research in Computer Science (AI), Nnamdi Azikiwe University (Completed 2026):** Developed the **NADiP** hybrid domain-adaptation framework combining spatiotemporal Transformers, SimCLR contrastive invariance, Gradient Reversal Layer (GRL) adversarial alignment, and Weibull proportional-hazards survival modeling for multivariate sensor telemetry under compound environmental stressors.
* **Key Impact:** Reduced cross-domain discrepancy (kernel MMD) by **60–68%** across four industrial benchmarks—including real offshore facility telemetry (Petrobras 3W)—raising rare-fault AUPRC from **0.54 to 0.85**.
* **Artifacts:** [NADiP-2025](https://github.com/EkeminiThompson/NADiP-2025) · [NADiP-Corpus](https://github.com/EkeminiThompson/NADiP-Corpus) · *NigerStress-PdM* benchmark (Zenodo).

### Biomedical, Clinical & Neurocomputational Machine Learning (2021–Present)
* **Neurodegenerative Disease Prediction:** Built a multilevel, confound-aware framework predicting Alzheimer’s and Parkinson’s disease from clinical, neuroimaging, and EEG features with strict external validation across **OASIS-3** and **OpenNeuro (`ds007526`, `ds002778`)** ([Zenodo Software & Data](https://doi.org/10.5281/zenodo.24102101)).
* **Electrophysiology & Data Audits:** Authored verified cross-cohort data-quality audits for open Parkinson’s EEG repositories and participant-independent, leakage-controlled modeling protocols for pre-movement EEG and action kinematics (**IACKD / OpenNeuro `ds006840`**).
* **Clinical Calibration & Explainability (*ClinAssist Nigeria*):** Evaluated probability calibration, CORAL domain adaptation, and TreeSHAP Rank-Biased Overlap (RBO) explanation stability under controlled covariate and missingness shifts.
* **Clinical Risk & Global Health Systems:** Developed stacked-ensemble diabetes risk models trained partly on Nigerian teaching-hospital data (Enugu State University Teaching Hospital), an automated maternal fitness-to-fly FastAPI/XGBoost microservice, and ongoing Global Burden of Disease modeling (`DALYs`, `YLLs`, `YLDs`).

### Large Language Models & Safety Alignment
* **Domain-Adaptive LLM Fine-Tuning:** Fine-tuned **Llama-3-8B-Instruct** with 4-bit QLoRA (rank 16, 1,730 samples) on a single T4 GPU for aviation question-answering, boosting ROUGE-L from **0.352 to 0.502** and increasing adversarial refusal accuracy from **60% to 100%** (evaluation contributed via PR #3 to `frank-morales2020/MLxDL`).
* **Semantic Retrieval at Scale:** Engineered dual-encoder semantic matching pipelines with remote LoRA fine-tuning and vector-database (`Qdrant` vs. `pgvector`) A/B testing.

---

## 🚀 What I’m Building

* **[VerifyJobs.org](https://verifyjobs.org) (Founder & Lead Engineer, 2024–Present):** A free, privacy-first web platform and Chrome extension that scores job postings (0–100) for fraud risk without storing user-submitted text. Combines 50+ rule-based signals with XGBoost and fine-tuned BERT classifiers (**AUC 0.819; precision 0.80, recall 1.00**). Processed **3,000+ live scans** (~20% flagged as high risk) and recognized among the **Top 5 Digital Solutions (Northwest Zone), NITDA / Digital Nigeria (Sep 2026)**.
* **vergelAI (Senior Software Engineer, 2025–Present):** Leading backend services, LLM integration, and deployment pipelines powering *VerifyJobs.org*, *Clockeet*, and *IJMD.org*.
* **ArtPlace Africa (Co-Founder, 2025–Present):** Cross-border marketplace connecting **100+ African artists** and **170+ artworks** with buyers across Nigeria and Ghana (`React/Vite`, `FastAPI`, `MongoDB`, `Redis`, `Atlas Search`, Paystack KYC).
* **Digital Journalism & AI Governance:** Co-Founder & Editor of **Kebbi Daily News** (3,000+ stories published since 2020) and Researcher/Writer at **TheTechPolitics.com** covering AI regulation, digital governance, and data policy across Africa.

---

## 📌 Selected Repositories

| Repository / Project | Focus & Technical Stack |
|---|---|
| **[NADiP-2025](https://github.com/EkeminiThompson/NADiP-2025)** · **[NADiP-Corpus](https://github.com/EkeminiThompson/NADiP-Corpus)** | Research dissertation code: adversarial-contrastive domain adaptation & Weibull survival modeling (`PyTorch`, `XGBoost`) |
| **[diabetes_risk_prediction](https://github.com/EkeminiThompson/diabetes_risk_prediction)** | Stacked-ensemble clinical risk prediction incorporating Nigerian teaching-hospital data |
| **[multimodal-chatbot-app](https://github.com/EkeminiThompson/multimodal-chatbot-app)** | Scientific text-and-image QA assistant (`BLIP`, `DistilBERT`, `safetensors`, `FastAPI`) |
| **[SmartMarketPriceTracker](https://github.com/EkeminiThompson/SmartMarketPriceTracker)** | Hybrid `ARIMA` + `LSTM` time-series forecasting for agricultural commodity prices |
| **[air-quality-prediction](https://github.com/EkeminiThompson/air-quality-prediction)** | Environmental time-series forecasting and anomaly monitoring |
| **brain_diseases** · **Llama-3 Aviation QA** | Multilevel Alzheimer’s/Parkinson’s pipelines & 4-bit QLoRA safety-aligned LLM fine-tuning |

---

## 📚 Selected Publications & Books

### Peer-Reviewed Journal & Conference Papers
* **Thompson, E.** (2026). Dual-Encoder Semantic Matching with Remote LoRA Fine-Tuning and Vector Database A/B Testing for Scalable Intelligent Recruitment Infrastructure. *International Journal of Machines and Data*, 12(1).
* **Thompson, E.** (2024). A Multilevel Computational Framework for Brain Disease Prediction. *Godfrey Okoye University IT Conference*, Enugu, Nigeria.
* **Thompson, E.**, Agbogun, J., & Benjamin, N. (2023). Development of a Predictive Machine Learning Model for Diabetes Using Stacked Ensemble Approach. *International Journal of Advances in Artificial Intelligence Trends*, 2.

### Preprints, Open Software & Under Review (2025–2026)
* **Under Review:** *Age imbalance in clinical-metadata Parkinson’s disease classification* — **BMJ Neurology Open** (`bmjno-2026-001997`, TRIPOD+AI revision).
* **Open Software & Data:** *Multilevel prediction of Alzheimer’s and Parkinson’s disease using clinical, neuroimaging and EEG features with external validation (v0.1.0)* — [Zenodo DOI: 10.5281/zenodo.24102101](https://doi.org/10.5281/zenodo.24102101).
* **Preprints (Zenodo / ResearchGate):** *Pre-Movement EEG and Subsequent Action Kinematics (`IACKD v1.0.0`)* · *Verified Audit of Two Open Parkinson’s Disease EEG Cohorts (`ds007526`, `ds002778`)* · *ClinAssist Nigeria: Calibration & Explanation Stability Benchmark* · *NigerStress-PdM Benchmark* · *Domain-Adaptive Fine-Tuning of Llama-3-8B for Aviation QA* · *AI-Driven Fitness-to-Fly Assessment for Pregnant Air Travelers* · *Multimodal AI Chatbot for Scientific Query Processing*.

### Books
* **Thompson, E.** (2026). *Agentic Collaboration: How Humans and AI Agents Will Change the Future of Work*. Amazon.
* **Thompson, E.** (2026). *AI Employee Hiring Protocol: Complete Guide to Building, Managing, and Profiting From an AI-Powered Workforce*. Amazon.

---

## 🛠️ Technical Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat&logo=tensorflow&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat&logo=huggingface&logoColor=black)
![R](https://img.shields.io/badge/R-276DC3?style=flat&logo=r&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonaws&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)

* **AI & Foundation Models:** PyTorch, TensorFlow, Hugging Face, LoRA / QLoRA (PEFT), 4-bit Quantisation, BERT, Multimodal Vision-Language Models (`BLIP`, `DistilBERT`), `XGBoost`, `LightGBM`, `scikit-learn`
* **Robustness & Statistical Evaluation:** Unsupervised Domain Adaptation (`CORAL`, `MMD`, `Sinkhorn Wasserstein-1`, `GRL`), Probability Calibration, `TreeSHAP` / Rank-Biased Overlap, Weibull Survival Modeling, Leakage-Safe Cross-Validation
* **Biomedical & Scientific Data:** EEG & Neuroimaging Feature Pipelines, `BIDS` Standardization, Clinical Tabular Modeling, Global Health Metrics (`DALYs`, `YLLs`, `YLDs`)
* **Production & MLOps:** Python, R, SQL, Java, JavaScript/React, FastAPI, Node.js, Vector DBs (`Qdrant`, `pgvector`), Docker, CI/CD, AWS, Prometheus/Grafana, Drift Detection

---

## 🎓 Education, Fellowships & Service

* **Research, Computer Science (AI)** — Nnamdi Azikiwe University, Awka, Nigeria *(Completed 2026)*
* **MSc, Computer Science** — Godfrey Okoye University, Enugu, Nigeria *(2021–2023)* · CGPA: **4.00 / 5.00**
* **BSc, Computer Science** — Obong University, Akwa Ibom, Nigeria *(2011–2015)* · CGPA: **4.03 / 5.00** (*Outstanding Graduate Student Award*)
* **Honours & Fellowships:** **MEST AI Ghana** Final Interview Stage (2026); **Top 5 Digital Solutions**, Northwest Zone, NITDA / Digital Nigeria (Sep 2026); **Harvard Business Review Advisory Council** Member (2024–Present); **Nigeria Jubilee Fellow** (2024, FG / EU / UNDP).
* **Academic & Community Leadership:** Scientific Abstract Reviewer for **CPHIA 2026** (Africa CDC / African Union); Invited Volunteer, **Oxford Global Think Tank**; Director of Data & Publicity, **NASME** (Kebbi Chapter); Director of Information & Data, **Arewa Female Youth Ambassadors**; Former Lecturer & Data Scientist (ML Tech Institute); Mentor to ~100 young developers and students.

---

## 📫 Connect

[![ORCID](https://img.shields.io/badge/ORCID-0009--0006--0072--3905-A6CE39?style=flat&logo=orcid&logoColor=white)](https://orcid.org/0009-0006-0072-3905)
[![Website](https://img.shields.io/badge/Website-ekemini--thompson.netlify.app-0A66C2?style=flat)](https://ekemini-thompson.netlify.app/)
[![Google Scholar](https://img.shields.io/badge/Google_Scholar-4285F4?style=flat&logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=Q5-GtIQAAAAJ&hl=en)
[![ResearchGate](https://img.shields.io/badge/ResearchGate-00CCBB?style=flat&logo=researchgate&logoColor=white)](https://www.researchgate.net/profile/Ekemini_Thompson)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ekemini-thompson)
[![DEV Community](https://img.shields.io/badge/DEV.to-0A0A0A?style=flat&logo=devdotto&logoColor=white)](https://dev.to/ekemini_thompson)
[![Medium](https://img.shields.io/badge/Medium-12100E?style=flat&logo=medium&logoColor=white)](https://medium.com/@kaemzythompson)
[![Email](https://img.shields.io/badge/Email-ekemini.thompson@outlook.com-D14836?style=flat&logo=gmail&logoColor=white)](mailto:ekemini.thompson@outlook.com)
