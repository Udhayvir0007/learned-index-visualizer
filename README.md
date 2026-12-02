# Learned Index Visualizer

An interactive database indexing visualizer and benchmarking tool exploring learned index structures (Kraska et al., 2018) against traditional binary search across synthetic and SOSD benchmark distributions.

---

## 1. Overview

Traditional tree indexes such as B+ Trees incur pointer-chasing and memory overhead without exploiting key distribution patterns. Following Kraska et al. (*The Case for Learned Index Structures*, SIGMOD 2018), index lookup can be framed as approximating the Cumulative Distribution Function (CDF) of sorted keys:

$$\text{Position}(x) = \lfloor N \cdot F_X(x) \rfloor$$

This project provides an interactive Streamlit dashboard and modular Python backend to:
- Approximate key-to-position mappings with linear regression models.
- Separate physical heap records from sorted `(Key, Row_ID)` index entries.
- Compare indexing behavior across synthetic distributions and SOSD benchmark datasets.
- Benchmark query latency and model evaluation overhead against binary search.

---

## 2. Key Features

- **SOSD & Synthetic Datasets:** Supports generated distributions (Uniform, Normal, Log-Normal), custom CSV uploads, and SOSD-style benchmark workloads (`wiki_ts`, `books`, `fb`, `osm`).
- **Heap & Index Separation:** Models physical key-value records alongside sorted index entries and resolves matching `Row_ID` values on lookup.
- **Sorted Key Intuition:** Visualizes unsorted physical data versus sorted index keys to illustrate why monotonicity is required for CDF approximation.
- **Distribution & Latency Analysis:** Compares fit metrics ($R^2$, MAE, max error), error bounds, search windows, and `time.perf_counter()` query latencies with zero-mismatch checks against binary search.
- **Multi-Page Streamlit UI:** Dedicated views for dataset exploration, learned index mechanics, side-by-side search traces, distribution comparisons, performance analytics, and theory notes.

---

## 3. Evaluated Search Methods

| Method | Mechanism | Per-Query Overhead | Memory Complexity |
|---|---|---|---|
| **Binary Search (Baseline)** | Binary search over sorted index keys | Low | $O(N)$ index keys |
| **Naive Learned Index** | `model.predict([[key]])` + local bounded search | Higher (estimator call overhead) | $O(1)$ model + $O(W)$ window |
| **Optimized Learned Index** | Direct $\text{round}(m \cdot x + c)$ + local bounded search | Lower (direct arithmetic) | $O(1)$ model + $O(W)$ window |

---

## 4. Project Structure

```text
learned-index-visualizer/
├── app.py                          # Main Streamlit app entry point and navigation
├── core/
│   ├── dataset.py                  # Synthetic generators, SOSD loaders, CSV ingestion, & KV records
│   ├── binary_search.py            # Binary search, bounded search, and row dereferencing
│   ├── learned_index_model.py      # Linear regression index, search variants, and error bounds
│   └── benchmark.py                # Timing and correctness verification against binary search
├── pages/
│   ├── overview.py                 # Project overview and system flow
│   ├── dataset_explorer.py         # Dataset selection, stats, sampling, and record lookup
│   ├── learned_index.py            # Sorted index intuition, storage layout, and lookup steps
│   ├── algorithm_comparison.py     # Side-by-side search comparison and record retrieval
│   ├── distribution_analysis.py    # Cross-distribution evaluation
│   ├── performance_analytics.py    # Live benchmark charts and metrics
│   └── technical_explanation.py    # CDF mapping, error bounds, and trade-offs
├── components/
│   ├── charts.py                   # Plotly visualizations
│   ├── metrics.py                  # Metric and summary UI helpers
│   └── diagrams.py                 # Architecture and layout diagrams
├── assets/
│   └── style.css                   # Custom Streamlit styling
├── tests/
│   └── test_core.py                # Unit and verification tests
├── requirements.txt
├── README.md
└── .gitignore
