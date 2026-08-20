# 💹 FinSight AI: Real Time Financial Analysis Chatbot

A Retrieval Augmented Generation (RAG) system that answers financial questions using real time stock data and news, fine tuned for accurate, grounded responses.

## 🔎 Overview

FinSight AI combines live stock market data with financial news to answer user questions about companies and markets. Instead of relying purely on a language model's training knowledge, the system retrieves real, current information first, then generates an answer grounded in that data.

## ⚙️ How It Works

1. Stock prices are pulled from APIs such as Yahoo Finance and Alpha Vantage, and financial news is pulled from sources like Bloomberg and Reuters
2. Cloud Functions fetch and clean this data automatically, storing it in Google Cloud Storage
3. Apache Airflow, running on Cloud Composer, orchestrates the entire pipeline and keeps it synced with the latest code
4. Data is cleaned and normalized, including handling missing values, removing stop words from news text, and scaling numerical features
5. Documents and user questions are converted into embeddings using DPR (Dense Passage Retrieval)
6. FAISS indexes these embeddings and retrieves the most relevant documents for a given question
7. A DPR Reader model identifies the exact answer span within the retrieved context
8. A fine tuned GPT 4o model generates the final natural language answer using the retrieved context
9. The fine tuning was done using LoRA through the PEFT library, with quantization applied to speed up inference

## 🧰 Tech Stack

| Component | Tool |
|---|---|
| Orchestration | Apache Airflow (Cloud Composer) |
| Data Ingestion | Cloud Functions |
| Storage | Google Cloud Storage |
| Retrieval | DPR, FAISS |
| Generation | Fine tuned GPT 4o |
| Fine Tuning | LoRA (via PEFT), Quantization |
| Experiment Tracking | MLflow, PostgreSQL |
| Deployment | Docker, Artifact Registry, Cloud Run |
| CI/CD | Cloud Build, GitHub Actions |
| Secrets Management | Secret Manager |

## 📈 Evaluation

The fine tuned model was evaluated using BLEU, ROUGE L, and semantic similarity scores to measure both word level overlap and meaning level accuracy against reference answers.

## 🌟 Features

* Real time ingestion of stock prices and financial news
* Retrieval augmented answers grounded in current data
* Fine tuned generation model optimized for financial language
* Fully automated CI/CD pipeline with Docker and Cloud Run
* Drift detection to flag when model performance may be degrading
* Experiment tracking across all model versions using MLflow

## 🛡️ Monitoring and Drift Detection

The system monitors for performance drift using signals such as user feedback on answer helpfulness, changes in user prompt length, and spikes in new or unseen vocabulary in incoming news data. Users are notified if drift is detected.

## 💰 Cost

The GCP based deployment costs roughly twenty five dollars a month for the server, with fine tuned model inference costing approximately five dollars per million requests.

## 🛤️ Future Improvements

* Expanding the model's coverage to additional asset classes beyond equities
* Incorporating hybrid retrieval methods for improved recall
* Automated retraining triggered directly by drift detection signals

## 📝 Note

This project builds on the fundamentals learned in earlier RAG projects, extending them into a production style, fully automated MLOps pipeline.