<h1 align="center">🛡️ Watheeq: AI-Driven Cybersecurity Compliance Platform</h1>

<p align="center">
  <a href="https://watheeq.fuzte.com" target="_blank">
    <img src="https://img.shields.io/badge/Live_Platform-watheeq.fuzte.com-00C7B7?style=for-the-badge&logo=Vercel&logoColor=white" alt="Live Link" />
  </a>
  <img src="https://img.shields.io/badge/Status-Private_Repository-red.svg?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/AI_Engine-RAG_%7C_LangChain-purple.svg?style=for-the-badge" alt="AI Engine" />
  <img src="https://img.shields.io/badge/Database-PostgreSQL_%7C_FAISS-4479A1.svg?style=for-the-badge" alt="Databases" />
</p>

> **🌐 Live Platform:** This AI-driven compliance engine is actively deployed. You can visit and test the platform at **[watheeq.fuzte.com](https://watheeq.fuzte.com)**.
> 
> **🔒 Security Note:** The source code is strictly private to protect proprietary AI evaluation prompts, enterprise security rules, and governmental compliance logic. This repository serves as a technical architecture showcase.

## 📌 Project Overview
**Watheeq** is an advanced AI-driven compliance management system engineered to automate the evaluation of organizational cybersecurity practices against national Saudi standards, specifically **NCA (ECC & NCS)** and **SAMA (CSF)**[cite: 5]. By leveraging a **Retrieval-Augmented Generation (RAG)** pipeline and Large Language Models (LLMs), the system automates document analysis, control mapping, and gap identification[cite: 5].

## 🚀 Engineering Achievements
* **Advanced RAG Architecture:** Architected an intelligent retrieval pipeline utilizing **FAISS** vector storage for high-dimensional embeddings, integrating **LangChain** and **OpenAI GPT-4o** to ground AI responses strictly in regulatory contexts[cite: 5].
* **Hybrid Search Optimization:** Implemented a robust hybrid retrieval mechanism combining dense vector similarity (FAISS) with keyword-based retrieval (BM25). This optimization achieved a **100% hit rate, 98% recall, and 93% MRR** across complex framework queries[cite: 5].
* **Token Optimization & Cost Efficiency:** Engineered a dynamic assessment model (Demo vs. Detailed modes) to intelligently route prompts based on user needs, significantly reducing LLM token consumption and API costs for large organizational documents[cite: 5].
* **Secure Data Infrastructure:** Built a dual-layer storage system utilizing **PostgreSQL** for relational metadata and **FAISS** for vector embeddings[cite: 5]. Enforced strict security measures including JWT authentication, UUID user identifiers, and Bcrypt hashing to prevent ID enumeration and secure sensitive compliance data[cite: 5].

## 🛠️ Technical Stack
* **Frontend:** React.js, Tailwind CSS[cite: 5]
* **Backend:** Django (Python)[cite: 5]
* **AI & Machine Learning:** Retrieval-Augmented Generation (RAG), LangChain, OpenAI GPT-4o, OpenAI Embeddings[cite: 5]
* **Databases:** PostgreSQL (Relational), FAISS (Vector Database)[cite: 5]
* **Security:** JWT, Bcrypt, UUIDs[cite: 5]

---
**Developed by:** [Basel Alhumaily](https://github.com/basil960) | Software Engineer
