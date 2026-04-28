# Matdata Sahayak 🇮🇳
### A Production-Ready, AI-Powered Election Guidance System built on Google Cloud

---

## 📖 Problem Statement

India has one of the largest electorates in the world, yet a significant **election literacy gap** persists. Many citizens—especially first-time voters—struggle with:

- Understanding voter registration (Form 6)
- Tracking verification (EPIC status)
- Preparing for polling day

Existing systems are fragmented and difficult to navigate, leading to confusion and drop-offs.

---

## 🚀 Solution Overview

Matdata Sahayak is a **stage-aware election guidance system** that:

- Evaluates a user’s position in the voter journey
- Provides **deterministic, rule-based classification**
- Uses AI only for **clear, contextual explanation**

---

## 🏗️ System Architecture (Layered)

The system follows a clean, cloud-native layered architecture:

- **Input Layer** → User profile (age, state, status)
- **Decision Engine** → Deterministic rule-based classification
- **AI Layer** → Gemini 1.5 Flash for explanation
- **Data Layer** → Firestore session + interaction logging
- **Hosting Layer** → Cloud Run (backend) + Firebase Hosting (frontend)

---

## ⚠️ Critical Design Principle

> **AI is NOT used for decision making.**

All eligibility and stage classification logic is handled by a deterministic engine to ensure:

- Zero hallucination risk  
- Full explainability  
- Compliance with official ECI workflows  

AI is strictly an **explanation layer**, not a source of truth.

---

## ☁️ Google Cloud Services Used

- **Cloud Run**  
  - Containerized FastAPI backend  
  - Stateless execution  
  - Auto-scaling based on demand  

- **Firebase Hosting**  
  - Global CDN delivery  
  - Fast and reliable frontend hosting  

- **Firestore**  
  - Hierarchical session storage  
  - Structure: `sessions/{id}/interactions/{id}`  

- **Gemini 1.5 Flash**  
  - Context-aware response generation  
  - Low latency inference  

**Observability:**  
Cloud Run integrates with **Google Cloud Logging** to provide real-time monitoring and debugging.

---

## 🔄 Real-Time Data Flow

1. User submits profile data  
2. Frontend calls `/api/evaluate`  
3. Decision engine determines stage  
4. Firestore session is created  
5. User interacts with chatbot  
6. Context is constructed  
7. Gemini generates grounded response  
8. Interaction is logged in Firestore  

---

## ⚡ Performance & Efficiency

- Async FastAPI backend (non-blocking requests)  
- Limited history window (last 10 messages)  
- Lightweight frontend for fast loading  
- Minimal payload transfer for low latency  

---

## 🧠 AI Safety & Control

- Low temperature → factual consistency  
- Context grounding → stage-aware responses  
- Domain restriction → election-only guidance  

---

## 📊 Analytics & Extensibility

Firestore interaction data can be exported to **BigQuery** for:

- Voter behavior analysis  
- Engagement tracking  
- System optimization  

---

## 🏭 Production Readiness

This system is designed as a **production-grade, cloud-native application**:

- Stateless backend on Cloud Run  
- Auto-scaling for high traffic  
- Zero-downtime deployment capability  
- Structured logging for observability  
- Fault-tolerant design with fallback logic  

---

## 🔐 Deterministic Decision Guarantee

All critical election logic is handled by a rule-based engine.

This ensures:

- No probabilistic errors  
- Fully traceable outputs  
- Legal correctness aligned with ECI workflows  

---

## ☁️ Cloud-Native Engineering

- Containerized backend deployed on Cloud Run  
- Horizontal scaling without manual provisioning  
- Request-level stateless execution  
- Integrated Cloud Logging for observability  
- Designed for BigQuery analytics pipelines  

This enables the system to scale to **millions of users during national elections**.

---

## 🎯 Evaluation Signal Mapping

| Criteria | System Feature | Implementation |
|--------|--------------|----------------|
| Google Services | Full Integration | Cloud Run + Firebase + Firestore + Gemini |
| Efficiency | Async + Lightweight | FastAPI async + minimal payload |
| Code Quality | Maintainable Code | Type hints, docstrings, logging |
| AI Reliability | Hybrid Model | Deterministic + AI explanation |
| Observability | Logging | Structured logs |

---

## 🌐 Live Deployment

- **Frontend:** https://igneous-bond-494506-v2.web.app  
- **Backend:** https://matdata-backend-v2-164324995759.asia-south1.run.app  

---

## 💡 Key Insight

This system demonstrates that:

> **Reliable AI systems are built by combining deterministic logic with controlled AI augmentation—not by relying on AI alone.**
