# RAG-Pipeline


# Multi-Branch Retrieval-Augmented Generation (RAG) Pipeline

**Author:** Lan Chi (Lacey) Dinh
**Last Updated:** July 8, 2025

## Overview

This repository contains the implementation of a **multi-branch Retrieval-Augmented Generation (RAG) pipeline** designed for **multi-task question answering** using internal datasets.
The system integrates **semantic retrieval, re-ranking, question rewriting, chunk-based summarization, and intelligent routing** to optimize both accuracy and efficiency.

The pipeline supports:

* *Information Retrieval* from internal datasets (long documents, reports, news).
* *Content Summarization* for concise and coherent synthesis from multiple sources.
* *Bilingual Translation* (Vietnamese ↔ English) for flexible data usage.

---

##  Architecture

The system is modular, with each component operating as an independent bot:

1. **Routing bot**

   * Classifies incoming queries into: `rag` | `translation` | `direct_llm` | `fallback`
   * Hybrid rule-based + GPT classification for robustness against ambiguous queries.

2. **Question rewriter**

   * Uses GPT to rewrite unclear queries into more explicit forms.
   * Improves semantic embeddings and retrieval precision.

3. **Retriever bot**

   * Embeds documents & queries using *Sentence-BERT* (`paraphrase-multilingual-MiniLM-L12-v2`).
   * Stores embeddings in *FAISS* (`IndexFlatL2`) for fast semantic search.
   * Retrieves *top-k* candidates.

4. **Re-ranker**

   * Uses *Cross-Encoder* (`ms-marco-MiniLM-L-6-v2`) to re-score top-k results.
   * Improves semantic relevance beyond vector similarity.

5. **Summarizer bot**

   * Splits long texts into chunks (≤1500 characters).
   * Summarizes each chunk individually using GPT-4o.
   * Combines chunk summaries into a final, coherent context.
   * Automatically compresses overly long summaries.

6. **Translation bot**

   * Translates between Vietnamese and English using GPT-4o with dedicated translation prompts.

7. **Answer bot**

   * Generates concise, fact-grounded answers from summarized context.
   * Optionally translates the output.

---

## Processing Flow

**For `rag` queries:**

```
[User Query]
   ↓
Routing Bot → Question Rewriter (if needed)
   ↓
Retriever Bot → Re-ranker
   ↓
Summarizer Bot
   ↓
Answer Bot (optionally + Translation Bot)
```

**For `translation` queries:**

```
[User Query]
   ↓
Routing Bot → Translation Bot
```

**For `direct_llm` queries:**

```
[User Query]
   ↓
Routing Bot → Direct LLM Answer
```

---

## Key Features & Improvements Across Versions

### v1 – Basic RAG Pipeline

* Sequential flow: `Embed → Retrieve (FAISS) → Summarize (GPT)`
* Limitations:

  * No re-ranking → sometimes wrong top-1 result.
  * No query rewriting → embeddings suffer on ambiguous queries.
  * Token overflow issues with long contexts.

### v2 – Improved Accuracy with Re-ranker

* Added Cross-Encoder reranking.
* Better semantic matching for Vietnamese queries.
* +70% improvement in top-1 relevance on test set.

### v3 – Query Rewriting & Chunk-Based Summarization

* GPT-based Question-rewriting for clearer embeddings.
* Chunk summarization reduces redundancy & improves coherence.
* +85% accuracy in real-world test set of 30 queries.

### v4 – Intelligent Multi-Branch Routing

* *Routing bot* directs queries to optimal pipelines.
* Avoids heavy RAG processing for direct answers or translations.
* Achieved 90% classification accuracy (Confusion Matrix validated).
* GPT fallback boosts accuracy by +14% over pure rule-based routing.

---

## Performance Metrics

| Metric                  | Value |
| ----------------------- | ----- |
| Accuracy (Routing)      | 90.0% |
| Precision (rag)         | 93.3% |
| Recall (rag)            | 87.5% |
| Precision (translation) | 100%  |
| Precision (direct\_llm) | 83.3% |
| Avg. F1-score           | 90.3% |

---

## Tech Stack

* Embeddings: [Sentence-BERT](https://www.sbert.net/) (`paraphrase-multilingual-MiniLM-L12-v2`)
* Search Index: [FAISS](https://github.com/facebookresearch/faiss)
* Re-ranking: [Cross-Encoder](https://huggingface.co/cross-encoder/ms-marco-MiniLM-L-6-v2)
* LLM: GPT-4o for rewriting, summarization, translation, and answering
* Language: Python 3.x
* Frameworks: `sentence-transformers`, `faiss`, `transformers`, `openai`



---

## Example

**Query:**
`"Tình hình thiên tai ở Việt Nam"`

**Flow:**

* Routing → RAG branch
* Rewrite → `"Cập nhật tình hình thiên tai tại Việt Nam"`
* Retrieve top-5 docs → Re-rank → Chunk Summarization → Final Answer

**Answer:**

> *"Vietnam has recently faced multiple floods and landslides in the central region, causing significant infrastructure damage. Relief efforts are ongoing, focusing on relocating affected residents and repairing roads."*

