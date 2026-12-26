# Anish Nadendla

**AI/ML Engineering Student | Machine Learning · NLP · Generative AI**

I build and investigate machine-learning systems that address practical challenges in model reliability, information retrieval, and intelligent applications. My current work focuses on drift-aware fraud detection, multilingual retrieval-augmented question answering, and deep-learning-based visual search.

I am a B.Tech student graduating in **2028**, with a CGPA of **8.63**, developing hands-on experience through research-oriented engineering projects and experimental system implementations.

[GitHub](https://github.com/Anish-IT-eng) · [LinkedIn](https://linkedin.com/in/anishnadendla/)

---

## Engineering Focus

My work is centered on building AI systems with an emphasis on measurable behavior, reliable retrieval, and technically explainable design decisions.

- **Adaptive Machine Learning:** Investigating data drift, concept drift, delayed feedback, and controlled model adaptation.
- **ML Reliability and Evaluation:** Designing evaluation workflows that consider model performance, false positives, latency, and deployment safeguards.
- **Multilingual NLP:** Developing retrieval and question-answering workflows for English, Hindi, Romanized Hindi, and code-mixed queries.
- **Generative AI and RAG:** Building evidence-grounded applications with local language models, hybrid retrieval, and citation validation.
- **Visual Retrieval:** Applying deep-learning embeddings and metric learning to image-based product discovery.

---

## Featured Engineering Projects

### 1. AdaptGuard AI — Drift-Aware Adaptive Fraud Detection

**Research:** Drift-Aware Adaptive Fraud Detection Under Evolving Transaction Distributions

[Repository](https://github.com/Anish-IT-eng/AdaptGuard-AI-Drift-Aware-Adaptive-Fraud-Detection)

**Problem**

Fraud-detection models operate on transaction streams whose distributions can change over time. Delayed ground-truth labels make immediate performance monitoring difficult, while indiscriminate retraining can introduce unnecessary updates or harmful model behavior.

**Engineering approach**

AdaptGuard AI investigates selective model adaptation using multiple drift signals, delayed-label monitoring, and controlled candidate-model evaluation.

**Architecture and technical highlights**

- Three-channel monitoring for data drift, prediction drift, and delayed-label performance drift.
- Statistical drift measures including PSI, Kolmogorov–Smirnov tests, and Maximum Mean Discrepancy.
- ADWIN and Page-Hinkley monitoring for performance changes when labels become available.
- XGBoost-based champion and challenger models.
- A validation gate that evaluates PR-AUC, recall, false-positive rate, and latency before model promotion.
- Model lifecycle tracking with candidate rejection and rollback mechanisms.

**Evaluation evidence**

The repository documents chronological prequential experiments comparing static, periodic-retraining, always-online, and selective-adaptation baselines. Its benchmark documentation includes a 60,342-transaction evaluation stream and reports experiment-specific results.

**Implementation status:** Research-oriented implementation with documented experiments, a FastAPI service, and a Streamlit monitoring dashboard. Results should be interpreted within the repository's simulated evaluation environment rather than as evidence of production deployment.

**Technologies:** Python, XGBoost, scikit-learn, NumPy, Pandas, River, FastAPI, Streamlit, MLflow, Pytest.

---

### 2. IndicRAG — Evidence-Grounded Cross-Lingual Question Answering

**Research:** Evidence-Grounded Cross-Lingual Question Answering for Academic Documents

[Repository](https://github.com/Anish-IT-eng/IndicRAG)

**Problem**

Academic regulations and institutional policies are distributed across lengthy PDF documents, tables, and interdependent clauses. Finding reliable answers becomes more difficult when users ask questions in different languages or scripts.

**Engineering approach**

IndicRAG is a local-first retrieval-augmented question-answering application designed to retrieve relevant document evidence and generate answers with verifiable page-level citations.

**Architecture and technical highlights**

- Supports English, Hindi, Romanized Hindi, and code-mixed Hinglish queries.
- Combines BM25 lexical retrieval with multilingual dense embeddings.
- Uses Reciprocal Rank Fusion to combine retrieval results.
- Implements bounded multi-hop reasoning over document relationships.
- Uses local Ollama inference with Qwen 2.5 3B.
- Validates generated citations against retrieved document passages.
- Uses deterministic abstention when sufficient supporting evidence is unavailable.
- Provides a FastAPI backend and browser-based interface.

**Evaluation evidence**

The repository documents retrieval-baseline comparisons and a cross-lingual evaluation involving 240 queries across four language categories. It also reports citation accuracy and abstention measurements.

**Implementation status and limitations:** The application is designed for local execution. Institutional PDF files are excluded from version control and must be supplied locally or uploaded. CPU-based LLM generation has significant latency, and the repository documents remaining cross-lingual retrieval limitations. Client-supplied user identifiers are not equivalent to production authentication.

**Technologies:** Python, FastAPI, SQLite, BM25, Sentence Transformers, NumPy, FAISS, Ollama, Pytest.

---

### 3. VisualFind — Deep-Learning-Based Visual Product Search

[Repository](https://github.com/Anish-IT-eng/Image-based-Product-Search)

**Problem**

Text-based product search can be insufficient when a user has an image of the product they want but cannot describe its visual characteristics accurately.

**Engineering approach**

VisualFind explores image-based product retrieval using deep feature extraction, metric learning, and similarity-based ranking.

**Architecture and technical highlights**

- Uses a ResNet50 backbone initialized with ImageNet weights.
- Extracts 2,048-dimensional, L2-normalized image embeddings.
- Investigates metric learning using triplet loss.
- Implements product-aware dataset grouping to reduce train/validation/test leakage.
- Supports FAISS inner-product search and an exact NumPy fallback.
- Provides a FastAPI search backend and React-based interface.

**Evaluation evidence**

The repository documents retrieval evaluation using Recall@K, Precision@K, mAP@10, NDCG@10, and confidence intervals. Its README distinguishes earlier baseline results from newer experiments that are still awaiting Colab GPU execution.

**Implementation status and limitations:** The current local dataset is restricted to the Boots/Ankle category. The newer GPU training and export experiments remain pending, and the repository documents a Windows FAISS compatibility issue with a NumPy fallback.

**Technologies:** Python, PyTorch, Torchvision, ResNet50, FastAPI, FAISS, NumPy, React, Pytest.

---

## Technical Skills

| Category | Technologies and areas |
|---|---|
| Programming Languages | Python, Java, SQL |
| Machine Learning | Classification, model evaluation, feature engineering, drift monitoring |
| Deep Learning | Neural networks, CNNs, ResNet50, metric learning |
| Natural Language Processing | Multilingual embeddings, text retrieval, query processing |
| Generative AI and LLMs | Local LLM inference, Ollama, Qwen 2.5 |
| Retrieval-Augmented Generation | Hybrid retrieval, BM25, dense retrieval, RRF, citation grounding |
| Databases | SQLite |
| Frameworks and Libraries | FastAPI, scikit-learn, XGBoost, PyTorch, Sentence Transformers, Streamlit |
| Developer Tools | Git, GitHub, Pytest, MLflow |

---

## Education

**Bachelor of Technology (B.Tech)**

- Expected graduation: 2028
- CGPA: 8.63
- Current status: Student

---

## Engineering Interests

I am particularly interested in the engineering decisions that determine whether AI systems remain useful beyond an initial experiment: how models respond to changing data, how retrieval systems establish evidence, how generated answers are validated, and how evaluation can expose failure modes.

My current exploration is concentrated on adaptive machine learning, multilingual NLP, reliable RAG architectures, and practical LLM applications.

---

## Connect

I welcome meaningful discussions about machine learning research, AI engineering, technical collaboration, and early-career opportunities.

- **GitHub:** [Anish-IT-eng](https://github.com/Anish-IT-eng)
- **LinkedIn:** [Anish Nadendla](https://linkedin.com/in/anishnadendla/)

*Building AI systems with an emphasis on evidence, evaluation, and engineering reliability.*
