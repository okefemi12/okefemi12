# Hi, I'm Oke Precious Oluwanifemi 👋🏽
**Machine Learning Engineer | Production ML Systems, Technical Design Docs & Model Evaluation**

I design, deploy, and audit end-to-end machine learning systems—bridging data ingestion contracts, API specifications, model evaluation harnesses, cloud deployment, and production monitoring. My work emphasizes **deterministic reliability, explainability, and clear engineering documentation** so teams can build and operate systems safely.

---

## 🛠️ Core Stack & Engineering Strengths

- **Architecture & Technical Writing:** Technical design documents, architecture decision records (ADRs), FastAPI/REST API specifications, data pipeline/ETL documentation, and rollback runbooks.
- **ML & Evaluation Harnesses:** Out-of-sample calibration (Brier, log-loss, ECE), Population Stability Index (PSI) drift monitoring, SHAP explainability, static security evaluation (Bandit), LLM/VLM fine-tuning (LoRA/QLoRA, 4-bit NF4).

### Machine Learning and AI
![Deep Learning](https://img.shields.io/badge/Deep%20Learning-PyTorch%20%7C%20TensorFlow-blue)
![Recommender Systems](https://img.shields.io/badge/Recommender%20Systems-SASRec%20%7C%20DQN-purple)
![NLP](https://img.shields.io/badge/NLP%20%26%20LLMs-RAG%20%7C%20LangChain%20%7C%20HuggingFace-yellow)
![XAI](https://img.shields.io/badge/Explainable%20AI-SHAP-success)

### Backend, Cloud, and MLOps
![FastAPI](https://img.shields.io/badge/FastAPI-Production-009688?logo=fastapi)
![Flask](https://img.shields.io/badge/Flask-Backend-000000?logo=flask)
![Docker](https://img.shields.io/badge/Docker-Containerization-2496ED?logo=docker)
![Azure](https://img.shields.io/badge/Azure-Container_Apps-0089D6?logo=microsoft-azure&logoColor=white)
![GCP](https://img.shields.io/badge/GCP-Cloud_Computing-4285F4?logo=google-cloud&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-CI%2FCD-2088FF?logo=github-actions&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-Tracking-blueviolet)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Relational_DB-4169E1?logo=postgresql&logoColor=white)
![Vector DB](https://img.shields.io/badge/Databases-Pinecone%20%7C%20Firestore-lightgrey)

### Languages and Tools
![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-Deep_Learning-EE4C2C?logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-ML_Systems-FF6F00?logo=tensorflow&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-Gradient_Boosting-189AB4)
![Data Science](https://img.shields.io/badge/Data_Science-Pandas%20%7C%20NumPy%20%7C%20Scikit--learn-150458)

---

## 🚀 Featured Production Systems

### Hitrate — Sports Prediction SaaS & Automated Drift-Gated Pipeline *(Live on Railway)*
`Python` `Elo/xG` `PostgreSQL` `Azure Container Apps` `Railway` `GitHub Actions` `Drift Monitoring`
- Originally deployed on **Azure Container Apps** with **PostgreSQL**, migrated to **Railway** ([hitrate-production-d2428c5b.up.railway.app](https://hitrate-production-d2428c5b.up.railway.app)) after credit exhaustion without losing ingestion or calibration guarantees.
- Engineered a production prediction pipeline with **idempotent PostgreSQL upserts** and **completeness gates** (row-count deltas and 95th-percentile freshness thresholds) to block bad upstream feeds before recalibration.
- Implemented **immutable snapshot manifests** (table version tag, schema hash, row-count checksum, weights digest, Git SHA) for atomic rollback on schema shifts.
- Logs out-of-sample **PSI (<0.2), Brier score, log-loss, and calibration buckets** for automated CI/CD regression diffs and Telegram alerts.

### Credit-Scout — AI Risk Engine & Compliance Reporter *(Live on Hugging Face Spaces)*
**FastAPI | TensorFlow (LSTM) | SHAP | Groq LLMs | PostgreSQL | Azure Container Apps | Hugging Face Spaces | Docker**
- Architected a real-time financial risk assessment platform (originally on **Azure Container Apps**, migrated to **Hugging Face Spaces**) with an optimized **~630ms average end-to-end response latency**.
- Integrated an asynchronous FastAPI backend with **PostgreSQL (`SQLAlchemy`)** to automate transactional risk classification and log immutable compliance audit trails.
- Combined **SHAP Explainable AI** feature attributions with Groq-powered LLMs to dynamically generate automated regulatory "Notices of Adverse Action".
- 🔗 **[GitHub Repo](https://github.com/okefemi12/credit-scout-risk-engine)** | 🌐 **Live HF Space** *([LIVE LINK](https://huggingface.co/spaces/oke39/Credit-Scout-Live))*

### Multi-Model AI E-Commerce Recommender System
`From-Scratch Transformer (SASRec)` `Offline RL (DQN)` `TFLite` `FastAPI` `Docker` `MLflow` `GitHub Actions`
- Built a multi-stage recommendation pipeline combining collaborative filtering, content-based models, sequential Transformers built from scratch, and a Transformer-DQN decision layer (**<10ms / sub-50ms inference** via TFLite & FastAPI).
- Standardized **CI/CD gating, Dockerized serving, and MLflow experiment tracking** for reproducible benchmark comparison.
- 🔗 [GitHub Repo](https://github.com/okefemi12/ecommerce-recommender-system) | 🔗 Live Demo

### Alpha Trader — Automated Crypto Execution & Circuit-Breaker System *(Private Repo · Live on Render)*
`Python` `PostgreSQL` `Azure Container Apps` `Render` `Gemini Flash` `FinTech` `Monitoring`
- Built a live automated trading dashboard backed by **PostgreSQL** (originally on **Azure Container Apps**, migrated to **Render**), featuring a **Gemini Flash news-sentiment circuit breaker**.
- Tracks **trigger precision, false-halt rate, and realized-vs-expected volatility** during halted market windows to keep execution risk auditable.


### Student Success Chatbot (ACE Bot)
**LangChain RAG | Pinecone Vector DB | XGBoost | Flask | Docker**
- Architected a Dockerized LangChain/Pinecone RAG pipeline and XGBoost predictor (**94.4% accuracy, 0.88 AUC**) supporting 30+ students at Babcock University; co-authored the peer-reviewed journal manuscript.
- Engineered sub-200ms TTS streaming with automated API-rotation failover and Bloom’s Taxonomy calibration.
- 🔗 [GitHub Repo](https://github.com/okefemi12/student-success-chatbot)

---

## 🔬 Evaluation Harnesses, Security & Research

### Secure Code Agent — `oke39/llama3-8b-secure-code` (Jack)
`LLM Fine-Tuning` `Unsloth/TRL` `Bandit Static Analysis` `Security Eval`
- Fine-tuned Llama-3 8B on paired vulnerable-vs-fixed Python code and evaluated outputs with automated **Bandit static-analysis harnesses** (**88% pass rate**), publishing quantized GGUF weights.
- 🤖 [Hugging Face Model](https://huggingface.co/oke39/llama3-8b-secure-code)

### MedGemma Forensic Agent — Detecting Medical Deepfakes
`MedGemma 1.5 (4B)` `PEFT/LoRA` `4-bit NF4` `Hugging Face Spaces`
- Fine-tuned Google’s MedGemma 1.5 (4B) VLM on **3,945 labeled CT scans** to detect generative injections (**94.3% accuracy, 3.2% FPR, 0.34s inference**) with reproducible evaluation manifests and a deployed clinical dashboard.
- 📊 Kaggle Writeup & Code | 🤖 [Hugging Face Model](https://huggingface.co/oke39) | 🖥️ Live Dashboard

### NFL Big Data Bowl 2027 — *What a Tenth of a Second at the Combine Buys on Sundays*
`Tracking Analytics` `Statistical Audits` `Stress Testing` `Reproducibility`
- Audited 10 Hz Combine sensor tracking vs. NFL game speed across **510 rookies** (2023–2025 classes), showing WR/TE top speed carries into games (partial r = 0.54, route-standardized 0.45, +0.08 out-of-sample R²) while linemen show no detectable speed/get-off link.
- Built a self-auditing public notebook with permutation noise checks, ~122-test accounting, and explicit null-result reporting rather than overclaiming.
- 📝 [Kaggle Writeup](https://www.kaggle.com/competitions/nfl-big-data-bowl-2027/writeups/what-a-tenth-of-a-second-at-the-combine-buys-on-su) | 💻 [Kaggle Notebook](https://www.kaggle.com/code/okeoluwanifemi/bdb-2027-combine-speed-vs-nfl-game-speed)

### NFL Big Data Bowl (Prior) — Ball Pursuit Efficiency (BPE)
`XGBoost` `LSTM` `Transformers` `Spatial Tracking`
- Designed the custom **Ball Pursuit Efficiency (BPE)** metric and ensemble pipeline (4.425 RMSE) on 10 Hz player tracking data, backed by an analytical technical writeup.
- 🔗 [GitHub Repo](https://github.com/okefemi12/ball-pursuit-efficiency-nfl) | 📊 [Kaggle](https://www.kaggle.com/okeoluwanifemi)

---

## 📜 Certifications & Education
- **B.Sc. Computer Science** — Babcock University
- **IBM Machine Learning Professional Certificate** — Coursera

---

## 📫 Connect
[LinkedIn](https://www.linkedin.com/in/oluwanifemi-precious-oke-135623321) · [Portfolio](https://my-portfolio-phi-one-10.vercel.app/) · [Kaggle](https://www.kaggle.com/okeoluwanifemi) · [Hugging Face](https://huggingface.co/oke39)

*Building reliable, well-documented ML systems—not just models.*
