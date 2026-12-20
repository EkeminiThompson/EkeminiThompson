# Ekemini Thompson

**AI researcher (Computer Science) · Machine learning for biomedical data · Senior Software Engineer · Founder, VerifyJobs.org**

Ekemini Thompson builds machine learning that holds up outside the lab: domain adaptation under distribution shift, calibrated and explainable models, and leakage-safe, externally validated prediction from clinical, imaging and EEG data. Ekemini also fine-tunes large language models and runs production ML systems with monitoring and drift detection. Based in Nigeria, Ekemini has more than a decade of experience applying AI and data to public problems across Africa.

**Now:** Ekemini is looking for a research position in AI for biology, genomics, and drug discovery, especially molecular foundation models and generative molecular design.

---

## 🔬 Research focus

**Researcher (Nnamdi Azikiwe University, 2023 to 2026).** Ekemini's research addressed domain-adaptive prognostic modelling of multivariate sensor time series under distribution shift. It used MMD and Wasserstein-1 distance for domain discrepancy, adversarial alignment and contrastive learning, and Weibull survival models for remaining useful life. The approach reduced domain discrepancy by **60 to 68%** and transferred to real industrial facility data. Code: [NADiP-2025](https://github.com/EkeminiThompson/NADiP-2025) · [NADiP-Corpus](https://github.com/EkeminiThompson/NADiP-Corpus) · companion benchmark NigerStress-PdM (Zenodo).

**Biomedical machine learning (2024 to present).**
- Multilevel prediction of Alzheimer's and Parkinson's disease from clinical, neuroimaging and EEG features, with leakage-safe, confound-aware evaluation and external validation on public cohorts (OASIS-3, OpenNeuro ds007526 and ds002778). [Software and data (Zenodo)](https://doi.org/10.5281/zenodo.24102101)
- A verified audit of two open Parkinson's EEG cohorts, covering composition, clinical variables, acquisition differences and data-quality notes.
- **ClinAssist Nigeria:** a study of calibration, controlled distribution shift, CORAL adaptation and TreeSHAP explanation stability on a public benchmark (explicitly not a clinical validation).

**Large language models.** Ekemini fine-tuned Llama-3-8B with LoRA for aviation question-answering on a single T4 GPU (4-bit quantisation), raising ROUGE-L from 0.352 to 0.502 and refusals on adversarial prompts from 60% to 100%. Ekemini also developed dual-encoder semantic matching with remote LoRA fine-tuning and vector-database A/B testing.

**Interests:** foundation models and parameter-efficient adaptation for scientific data · AI-guided drug discovery and molecular design (learning and moving into) · calibration and explanation stability · multimodal learning across imaging, signals and tabular data · domain adaptation for time series · global burden of disease and health metrics

---

## 🚀 What Ekemini is building

- **[VerifyJobs.org](https://verifyjobs.org):** a free tool that scores job postings 0 to 100 for fraud risk. It combines 50+ rule-based signals with XGBoost and BERT models (AUC 0.819) and has a Chrome extension. It has run over 3,000 scans and was recognised among the **Top 5 digital solutions, Northwest zone, NITDA / Digital Nigeria (Sep 2026)**.
- **vergelAI:** Ekemini leads engineering for the multi-product platform behind VerifyJobs, Clockeet and IJMD.org, covering LLM integration, backend services and deployment pipelines.

---

## 🛠️ Tech stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat&logo=tensorflow&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat&logo=huggingface&logoColor=black)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonaws&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)

**Machine learning and AI:** PyTorch, TensorFlow, scikit-learn, Hugging Face, XGBoost, LightGBM, BERT, LoRA / PEFT and 4-bit quantisation, multimodal models, vector databases (Qdrant, pgvector), semantic search  
**Robustness and evaluation:** domain adaptation (CORAL, MMD, Wasserstein, gradient reversal), calibration, SHAP, leakage-safe and externally validated evaluation, survival models, anomaly detection  
**Biomedical data:** EEG and neuroimaging feature pipelines, BIDS datasets, tabular clinical prediction, global-health metrics (DALYs, YLLs, YLDs)  
**Engineering:** Python, R, SQL, Java, JavaScript, FastAPI, Docker, CI/CD, AWS, Prometheus / Grafana, drift detection

---

## 📌 Selected projects

| Project | Description |
|---|---|
| [NADiP-2025](https://github.com/EkeminiThompson/NADiP-2025) · [NADiP-Corpus](https://github.com/EkeminiThompson/NADiP-Corpus) | Researcher code: domain adaptation for predictive maintenance |
| brain_diseases | Multilevel framework for Alzheimer's and Parkinson's prediction |
| [diabetes_risk_prediction](https://github.com/EkeminiThompson/diabetes_risk_prediction) | Stacked-ensemble diabetes model trained partly on Nigerian teaching-hospital data |
| Llama-3 aviation QA | Llama-3-8B fine-tuned with LoRA, evaluated for factuality and safety |
| [multimodal-chatbot-app](https://github.com/EkeminiThompson/multimodal-chatbot-app) | Chatbot for scientific queries using text and image analysis (BLIP, DistilBERT) |
| Real-Time-Predictive-Maintenance-System-for-Aircraft | Real-time predictive maintenance with CI/CD |
| Credit-Card-Fraud-Detection-with-FastAPI | Fraud detection served as a FastAPI microservice |
| [SmartMarketPriceTracker](https://github.com/EkeminiThompson/SmartMarketPriceTracker) | ARIMA + LSTM agricultural price prediction |
| [air-quality-prediction](https://github.com/EkeminiThompson/air-quality-prediction) | Air-quality forecasting |

---

## 📚 Selected publications

**Peer-reviewed**
- **Dual-Encoder Semantic Matching with Remote LoRA Fine-Tuning and Vector Database A/B Testing for Scalable Intelligent Recruitment Infrastructure**, *International Journal of Machines and Data* (2026)
- **A Multilevel Computational Framework for Brain Disease Prediction**, Godfrey Okoye University IT Conference (2024)
- **Development of a Predictive Machine Learning Model for Diabetes Using Stacked Ensemble Approach**, with J. Agbogun and N. Benjamin, *International Journal of Advances in Artificial Intelligence Trends* (2023)

**Preprints and open software (2025 to 2026)**
- Multilevel prediction of Alzheimer's and Parkinson's disease with external validation, v0.1.0 ([Zenodo](https://doi.org/10.5281/zenodo.24102101))
- A verified audit of two open Parkinson's disease EEG cohorts (OpenNeuro ds007526 and ds002778)
- Pre-movement EEG and subsequent action kinematics: a participant-independent modelling protocol
- ClinAssist Nigeria: calibration, domain adaptation and explanation stability benchmark
- NigerStress-PdM: an open stress-test benchmark for predictive maintenance where field data are scarce
- Domain-Adaptive Fine-Tuning of Llama-3-8B for Aviation Question-Answering (preprint)
- AI-driven automated fitness-to-fly assessment for pregnant air travelers (preprint)

**Under review:** age imbalance in clinical-metadata Parkinson's disease classification (BMJ Neurology Open).

Full list: [ORCID](https://orcid.org/0009-0006-0072-3905) · [Google Scholar](https://scholar.google.com/citations?user=Q5-GtIQAAAAJ&hl=en) · [ResearchGate](https://www.researchgate.net/profile/Ekemini_Thompson)

---

## 🎓 Education, service and community

- **Researcher, Computer Science (AI)**, Nnamdi Azikiwe University (2023 to 2026)
- **MSc, Computer Science**, Godfrey Okoye University (2021 to 2023), CGPA 4.0/5.0
- **BSc, Computer Science**, Obong University (2011 to 2015), CGPA 4.03/5.0, Outstanding Graduate Student Award
- Abstract reviewer for **CPHIA 2026** (Africa CDC / African Union); Nigeria Jubilee Fellow (2024)
- Former lecturer and data scientist at ML Tech Institute; mentor to around 100 young developers and students

---

## 📫 Connect with Ekemini

[![ORCID](https://img.shields.io/badge/ORCID-0009--0006--0072--3905-A6CE39?style=flat&logo=orcid&logoColor=white)](https://orcid.org/0009-0006-0072-3905)
[![Website](https://img.shields.io/badge/Website-ekemini--thompson.netlify.app-0A66C2?style=flat)](https://ekemini-thompson.netlify.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ekemini-thompson)
[![Google Scholar](https://img.shields.io/badge/Google_Scholar-4285F4?style=flat&logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=Q5-GtIQAAAAJ&hl=en)
[![ResearchGate](https://img.shields.io/badge/ResearchGate-00CCBB?style=flat&logo=researchgate&logoColor=white)](https://www.researchgate.net/profile/Ekemini_Thompson)
[![Email](https://img.shields.io/badge/Email-ekemini.thompson@outlook.com-D14836?style=flat&logo=gmail&logoColor=white)](mailto:ekemini.thompson@outlook.com)
