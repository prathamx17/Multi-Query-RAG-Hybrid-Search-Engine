# Multi-Query RAG & Hybrid Search Engine 🚀

## Overview
This repository contains a production-ready, end-to-end Retrieval-Augmented Generation (RAG) architecture built from scratch in Python. It is designed to solve the core limitations of standard LLMs—specifically hallucinations and context-window constraints—when querying massive, unstructured business documents. 

![System Architecture](pipeline.jpeg)

## 🧠 Core Architecture & Features

### 1. Ingestion & Advanced Chunking (Files 1, 5-7)
Standard recursive character splitting destroys semantic context. This pipeline evaluates and implements advanced chunking algorithms to preserve meaning:
* **Semantic Chunking:** Groups text by semantic similarity rather than arbitrary character counts.
* **Agentic Chunking:** Uses LLM agents to logically divide documents based on contextual boundaries.

### 2. The Retrieval Pipeline (Files 2-4)
* **Vectorization:** Utilizes OpenAI's `text-embedding-3-small` for dense, cost-effective vector representations.
* **History-Aware Generation:** Maintains conversational context, allowing for follow-up questions without losing the thread of the original query.

### 3. Production-Grade Search Optimization (Files 10-13)
Basic vector search often retrieves irrelevant data. This engine implements enterprise search patterns:
* **Multi-Query Retrieval:** Dynamically rewrites user queries from multiple perspectives to ensure high recall.
* **Hybrid Search:** Combines dense vector search with sparse keyword-matching algorithms to get the best of both worlds.
* **Reciprocal Rank Fusion (RRF) & Reranking:** A secondary LLM pass that scores and re-orders retrieved chunks, pushing the absolute most relevant data to the top before generating the final answer.

### 4. Multi-Modal Capabilities (File 8)
* Experimental integration of image and text processing to handle complex PDF documents containing charts and diagrams.

## 🛠️ Tech Stack
* **Language:** Python 3.x, Jupyter Notebooks
* **Embeddings:** OpenAI API (`text-embedding-3-small`)
* **Core Architecture:** Custom Routing and Retrieval Pipeline
