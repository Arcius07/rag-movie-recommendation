# 🎬 RAG Movie Recommendation System

A **Retrieval-Augmented Generation (RAG)** based movie recommendation system that suggests movies
based on user mood or genre using **semantic search + LLM reasoning**.

---

## 🚀 Features
- Semantic movie retrieval using embeddings
- Cosine similarity–based ranking
- LLM-generated explanations for recommendations
- Secure environment variable handling
- Modular and scalable project structure

---

## 🧠 How It Works (RAG Pipeline)
1. Movie descriptions are loaded from a text dataset
2. Each movie is converted into vector embeddings using **BGE-M3**
3. User query is embedded
4. Cosine similarity retrieves top-K relevant movies
5. Azure OpenAI LLM generates human-like recommendations using retrieved context

---

## 🛠 Tech Stack
- **Python**
- **Azure OpenAI (GPT-4o / GPT-35)**
- **LangChain**
- **BGE-M3 Embeddings**
- **Scikit-learn**
- **python-dotenv**

---

## 📁 Project Structure
