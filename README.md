# RAG Hallucination Analysis

A technical and ethical evaluation of Retrieval-Augmented Generation (RAG) as a method for reducing hallucinations in Large Language Models (LLMs).

This project compares a baseline LLM against a RAG-based pipeline in a controlled, small-scale experimental setup to analyse factuality, grounding, and residual risks.

---

## 📌 Motivation

LLMs often generate fluent but factually incorrect or unsupported outputs, known as hallucinations.  
This is especially dangerous in knowledge-intensive and high-stakes domains (e.g. healthcare, law).

RAG aims to mitigate hallucinations by grounding responses in retrieved external documents rather than relying solely on model parameters.

---

## 🧠 Research Questions

- RQ1: Does a RAG pipeline reduce hallucinated answers compared to a pure LLM baseline?
- RQ2: Does retrieval-based grounding improve answer faithfulness?
- RQ3: What ethical risks remain despite retrieval-based grounding?

---

## 🏗️ System Architecture

### Baseline

User Query → LLM → Answer

---

### RAG Pipeline

User Query → Retriever → Context Documents → LLM → Grounded Answer

---

## 🧪 Experimental Design

- **Corpus**: Curated textual data on RAG, hallucination, retrieval methods, and ethics
- **Queries**: Knowledge-intensive questions prone to hallucination
- **Comparison**:
  - LLM-only (no retrieval)
  - RAG-enabled generation
- **Evaluation Criteria**:
  - Correct & Supported
  - Correct but Unsupported
  - Hallucinated

---

## 📊 Results Summary

| Answer Category        | LLM-only | RAG |
|-----------------------|---------|-----|
| Correct & Supported   | 0       | 5   |
| Correct but Unsupported | 2     | 0   |
| Hallucinated          | 3       | 0   |

RAG successfully eliminated hallucinated responses in this controlled experimental setup by grounding generation in retrieved evidence.

---

## 🔍 Qualitative Observations

- Baseline LLM responses frequently misinterpreted technical terms or fabricated explanations
- RAG responses were more precise, context-aware, and aligned with source material
- Retrieval quality played a critical role in output reliability

---

## ⚠️ Ethical Considerations & Limitations

- RAG does not guarantee correctness
- Vulnerable to:
  - Biased or incomplete knowledge sources
  - Poor retrieval quality
  - Over-reliance by users
- Human oversight and transparency remain essential in real-world deployments

---

## 📁 Repository Structure

data/ → Curated knowledge corpus
notebooks/ → RAG experimentation and evaluation
screenshots/ → Key outputs and result visualisations

---

## 🖼️ Screenshots

### Baseline vs RAG Comparison
![Baseline vs RAG](Screenshots/baseline_vs_rag.png)

### Baseline vs RAG Quality Comparison
![Baseline vs RAG Quality Comparison](Screenshots/baseline_vs_rag_quality.png)

### Evaluation Results
![Results Table](Screenshots/results_table.png)

---

## 🚀 How to Run

bash
pip install -r requirements.txt

Open the experiment notebook:

notebooks/rag_experiment.ipynb

---

👤 Author
Mayank Pareek

GitHub: https://github.com/Mayank-Pareek30/RAG_Hallucination_Analysis

---

📚 References
Lewis et al. (2020) — Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks
Karpukhin et al. (2020) — Dense Passage Retrieval
Shuster et al. (2021) — Retrieval Reduces Hallucination in Language Models
