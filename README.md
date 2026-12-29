# Hi, I'm Oke Precious Oluwanifemi 👋🏽
**Machine Learning Engineer | Production ML Systems, Technical Design Docs & Model Evaluation**

I design, deploy, and audit end-to-end machine learning systems—bridging data ingestion contracts, API specifications, model evaluation harnesses, cloud deployment, and production monitoring. My work emphasizes **deterministic reliability, explainability, and clear engineering documentation** so teams can build and operate systems safely.

---

## 🛠️ Core Engineering & Documentation Strengths
- **Architecture & Technical Writing:** Technical design documents, architecture decision records (ADRs), FastAPI/REST API specifications, data pipeline/ETL documentation, and rollback runbooks.
- **ML & Evaluation Harnesses:** Out-of-sample calibration (Brier, log-loss, ECE), Population Stability Index (PSI) drift monitoring, SHAP explainability, static security evaluation (Bandit), LLM/VLM fine-tuning (LoRA/QLoRA, 4-bit NF4).
- **Backend, Cloud & MLOps:** Python, PyTorch, TensorFlow, XGBoost, FastAPI, Flask, Docker, Azure Container Apps, GCP, GitHub Actions, MLflow, PostgreSQL / Supabase, Pinecone.

---

## 🚀 Featured Production Systems

### Hitrate — Sports Prediction SaaS & Automated Drift-Gated Pipeline *(Private Repo / Live)*
`Python` `Elo/xG` `Supabase Postgres` `GitHub Actions` `Drift Monitoring`
- Engineered a production prediction pipeline with **idempotent Supabase Postgres upserts** and **completeness gates** (row-count deltas and 95th-percentile freshness thresholds) to block bad upstream feeds before recalibration.
- Implemented **immutable snapshot manifests** (table version tag, schema hash, row-count checksum, weights digest, Git SHA) for atomic rollback on schema shifts.
- Logs out-of-sample **PSI (<0.2), Brier score, log-loss, and calibration buckets** as queryable Postgres rows for automated CI/CD regression diffs and Telegram alerts.

### Credit-Scout — AI Risk Engine & Compliance Reporter
`FastAPI` `TensorFlow (LSTM)` `SHAP` `Groq LLMs` `PostgreSQL` `Azure Container Apps` `Docker`
- Architected and deployed a real-time financial risk engine on Azure Container Apps (~630ms average end-to-end latency) with documented **FastAPI contracts** and persistent **PostgreSQL audit trails** (SQLAlchemy).
- Paired **SHAP feature attributions** with Groq-powered LLMs to generate deterministic, regulatory-compliant *Notices of Adverse Action*—bridging model outputs with stakeholder-ready explanations.
- 🔗 [GitHub Repo](https://github.com/okefemi12/credit-scout-risk-engine) | 🌐 Live Azure Application

### Multi-Model AI E-Commerce Recommender System
`From-Scratch Transformer (SASRec)` `Offline RL (DQN)` `TFLite` `FastAPI` `Docker` `MLflow` `GitHub Actions`
- Built a multi-stage recommendation pipeline combining collaborative filtering, content-based models, sequential Transformers built from scratch, and a Transformer-DQN decision layer (**<10ms / sub-50ms inference** via TFLite & FastAPI).
- Standardized **CI/CD gating, Dockerized serving, and MLflow experiment tracking** for reproducible benchmark comparison.
- 🔗 [GitHub Repo](https://github.com/okefemi12/ecommerce-recommender-system) | 🔗 Live Demo

### Alpha Trader — Automated Crypto Execution & Circuit-Breaker System *(Live)*
`Azure Container Apps` `Gemini Flash` `FinTech` `Monitoring`
- Built a live automated trading dashboard with a **Gemini Flash news-sentiment circuit breaker**, tracking **trigger precision, false-halt rate, and realized-vs-expected volatility** during halted market windows.

### Student Success Chatbot (ACE Bot)
`LangChain RAG` `Pinecone` `XGBoost` `Flask` `Docker`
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
