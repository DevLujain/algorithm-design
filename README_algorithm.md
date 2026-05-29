# Algorithm Design & Problem Solving — WIA2005 Coursework

A seven-part algorithms and data structures assignment applying classical CS techniques to practical, scenario-based problems. Each part is a self-contained problem requiring a different algorithmic approach — from heap-based optimisation and graph traversal to anomaly detection and cryptographic decoding.

---

## Assignment Parts

### Part 1 — Space Sector Simulation (Quadtree / Heap)
Simulates a spatial partitioning system for a 2D field divided into hierarchical sectors. Each sector has attributes (density, safety status, subsectors) and the system supports heap-based priority operations for traversal and resource allocation.

**Techniques:** Dataclass-based modelling, priority queues (`heapq`), recursive spatial decomposition

---

### Part 2 — Market Item Optimisation (Min-Heap + Filtering)
Given a dataset of market items with Price, Durability, and Compatibility attributes, the task is to filter items meeting minimum quality thresholds and return the top 7 by Compatibility score efficiently.

**Techniques:** Pandas filtering, min-heap construction (`heapq`), top-K selection without full sort

---

### Part 3 — Stowaway Detection (Anomaly Scoring)
Implements a `StowawayDetector` class that scans ship compartment data for suspicious activity. A suspicion score is computed for each compartment based on normalised crew movement, oxygen anomaly, and heat anomaly signals.

**Techniques:** Weighted anomaly scoring, normalisation, ranked search with history tracking

---

### Part 4 — Shortest Path Routing (Dijkstra / NetworkX)
Loads a directed graph of Stargate network nodes with weighted edges (Time, Energy, Risk). Computes optimal paths between nodes using a composite weight function `(Time + Energy) × Risk`.

**Techniques:** NetworkX directed graph, Dijkstra's algorithm, composite edge weighting

---

### Part 5 — AI Power Allocation (Knapsack Optimisation)
Implements an `AIPowerAllocator` that selects a subset of subsystems to activate given a maximum power budget, maximising total criticality score within power and time constraints.

**Techniques:** Greedy and knapsack-style constraint optimisation, priority scoring

---

### Part 6 — Docking Scheduler (Interval Scheduling)
Builds a `DockingScheduler` that assigns docking slots to incoming ships based on start/end times and optional priority weights. Supports both standard (earliest-end-first) and priority-weighted scheduling modes.

**Techniques:** Interval scheduling, greedy algorithms, priority queue with weight adjustment

---

### Part 7 — Caesar Cipher Decoder (Cryptography + NLP)
Decodes Caesar-shifted ciphertext by brute-forcing all 26 shift values and validating the result against an NLTK English word dictionary. Returns the shift and plaintext with the highest proportion of valid English words.

**Techniques:** Caesar cipher, brute-force decryption, NLTK word corpus validation, regex tokenisation

---

## How to Run

```bash
pip install pandas numpy networkx nltk matplotlib
python -c "import nltk; nltk.download('words')"
jupyter notebook WIA2005_Assignment.ipynb
```

> **Note:** Parts 2–7 load CSV files from Google Drive paths set during coursework. Update file paths to local paths if running outside Colab.

---

## Tools & Libraries

Python · Pandas · NumPy · NetworkX · heapq · NLTK · Matplotlib · itertools · dataclasses

---

## Algorithms Covered

| Part | Algorithm / Technique |
|---|---|
| 1 | Spatial decomposition, priority queues |
| 2 | Min-heap, top-K selection |
| 3 | Weighted anomaly scoring, normalisation |
| 4 | Dijkstra's shortest path, directed graphs |
| 5 | Knapsack optimisation, greedy selection |
| 6 | Interval scheduling, greedy algorithms |
| 7 | Brute-force decryption, NLP word validation |

---

## Author

Lujain Alhumaidah — WIA2005 Data Structures & Algorithms, University of Malaya
