# Day 02 — Reflection Questions (FAISS & Vector Search)

### Q1: What is the difference between `IndexFlatL2` and `IndexFlatIP` in FAISS? When would you use each?
* **`IndexFlatL2` (Euclidean / L2 Distance):** Measures the straight-line distance between two vector points in space. A **smaller** distance (closer to `0`) means higher similarity.
  * **When to use:** When spatial distance matters (such as image embeddings), or when vectors are already normalized to unit length (where L2 distance produces the exact same ranking as cosine similarity).
* **`IndexFlatIP` (Inner Product / Dot Product):** Multiplies matching coordinates of two vectors and sums them up, measuring how strongly they align in direction and magnitude. A **higher** score means higher similarity.
  * **When to use:** When working with dense retrieval models trained specifically for dot-product scoring, or when computing **Cosine Similarity** directly on L2-normalized vectors.

---

### Q2: Why do we normalise embeddings before adding to FAISS when we want cosine similarity?
* **Cosine similarity** cares only about the **angle (direction)** between two vectors—ignoring how long (large) the vectors are.
* Normalizing (`faiss.normalize_L2`) scales every vector so its total length (magnitude) equals **1.0**.
* Once all vectors have a length of `1.0`, the mathematical formula for both Euclidean distance (`IndexFlatL2`) and Inner Product (`IndexFlatIP`) depends strictly on the angle between them. This eliminates text-length bias (e.g., comparing a short user query against a longer sentence) and guarantees true cosine similarity ranking.

---

### Q3: FAISS uses ANN (Approximate Nearest Neighbour) search. What does "approximate" mean here and why is it acceptable?
* **What "approximate" means:** Instead of comparing a user's query vector against every single stored vector one by one (brute-force exact search, which has $O(N)$ complexity), ANN algorithms (such as HNSW or IVF) organize vectors into smart clusters or graphs and search only the most promising neighborhoods. Because it skips distant regions, it may occasionally miss the #1 mathematical match by a tiny fraction.
* **Why it is acceptable:**
  1. **Massive Speed Gains:** Searching millions of vectors takes milliseconds instead of several seconds.
  2. **Negligible Accuracy Loss:** ANN typically achieves **95%–99% recall** (finding almost the exact same Top-K results). In RAG and semantic search applications, retrieving a relevant chunk with 0.94 similarity instead of 0.95 still gives the LLM the exact context it needs to answer accurately.