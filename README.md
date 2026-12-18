Flipkart Two-Stage Hybrid Product Recommender
Project Overview, Architecture, Benchmark Evaluation & Production Scaling Notes
An end-to-end, zero-API-key catalog discovery and re-ranking system built on flipkart_data.csv
(1,029 listings across 30 fields). Designed to reduce variant repetition, surface seller and assurance trust
signals, and handle cold-start listings with SQLite audit logging and automated verification tests.
1. Customer & Business Problems Solved
Variant fatigue: Penalizes near-identical listings during Stage-2 re-ranking so shoppers see distinct
choices instead of repetitive SKU variants.
Unrated cold-start items: 90.6% of listings have zero ratings and 10.3% are uncategorized; blending
f_assured , seller rating, discount depth, and weighted TF-IDF text keeps discovery functional.
Price & category drift: Combines text similarity with category, sub-category, and log-price proximity
before re-ranking so substitutes stay realistic for the shopper's budget.
Auditability: Logs interactive and batch runs to a local SQLite database
( flipkart_recommender_audit.db ) for governance and traceability.
2. System Architecture
1. Data Prep & Feature Engineering ( src/data_prep.py ): Parses INR currency and discounts,
imputes missing seller ratings, builds weighted rich_text , and computes a normalized
quality_score .
2. Two-Stage Retrieval & Re-Ranking ( src/recommender.py ): Retrieves Top-50 candidates via hybrid
similarity, blends relevance and scaled quality, and applies greedy text-similarity diversity penalties.
3. Interactive Inspection ( app.py / notebook widgets): Provides a local reviewer UI with no external
API keys required.
4. Audit & Automated Tests ( tests/test_recommender.py ): Validates catalog schema, similaritymatrix bounds, and Top-K uniqueness via pytest .
3. Benchmark Summary (Top-5, 200 Sampled Seeds)
Model
Coverage
(%)
Mean
ILD
Mean Top-5
Quality
Same-Category
Rate
Eval Time
(ms)
1. Quality / Popularity
Baseline
0.58 0.7386 0.9020 0.092 443.1
2. Pure TF-IDF Text
Similarity
56.46 0.4760 0.4206 0.896 365.0
3. Two-Stage Hybrid +
Diversity
51.51 0.5568 0.5186 0.957 1663.5
Flipkart Two-Stage Hybrid Product Recommender Page 1 of 2
Key Trade-Off Takeaway: The popularity baseline maximizes raw quality (0.9020) but collapses catalog
coverage (0.58%) and category fit (0.092). The two-stage hybrid re-ranker preserves 95.7% category
alignment, 51.51% catalog coverage, and higher intra-list diversity (0.5568) than pure TF-IDF (0.4760).
4. Limitations, Edge Cases & Scaling Notes
Offline snapshot scope: This catalog snapshot lacks user click/purchase histories, so it operates as a
content, trust, and diversity discovery system rather than an online collaborative-filtering CTR model.
Noisy metadata: Uncategorized SKUs, missing specifications, and occasional multilingual text can still
affect lexical overlap.
Scaling to 10M+ SKUs: Dense N × N matrices do not scale past tens of thousands of items; in
production, replace Stage-1 dense scoring with sparse or ANN retrieval (e.g., FAISS/HNSW) and
offline candidate caching, followed by a lightweight online ranker.
5. Repository Quickstart
pip install -r requirements.txt
pytest -v
streamlit run app.py
Flipkart Two-Stage Hybrid Product Recommender Page 2 of 2

