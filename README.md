# Project 3: AI Recommendation Logic (Tech Stack Recommender)

## Overview
A content-based recommendation engine (Digital Matchmaker) that maps user skill preferences to software engineering career paths using text vectorization and angular distance metrics.

## Engineering Architecture
- **Content-Based Filtering:** Matches user profiles directly against item feature metadata independent of community historical interaction data.
- **TF-IDF Feature Weighting:** Applies Term Frequency-Inverse Document Frequency to penalize generic, high-frequency words while rewarding highly specific technical skills.
- **Cosine Similarity:** Uses angular vector alignment ($\cos(\theta) = \frac{A \cdot B}{\|A\|\|B\|}$) rather than Euclidean distance to remain invariant to vector length differences.
- **4-Step Pipeline:** Ingestion (User State) $\rightarrow$ Scoring (Cosine Math) $\rightarrow$ Sorting (Descending Order) $\rightarrow$ Filtering (Top-N Truncation).
- **Cold Start Safeguard:** Bypasses empty profile states by enforcing a minimum feature density during input ingestion.
