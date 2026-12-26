# Optimizing Delivery ETAs with Graph-Based Network Intelligence

An end-to-end data science project leveraging graph analytics, machine learning and network intelligence to improve delivery ETA predictions and identify operational bottlenecks in logistics networks.

## Overview

Traditional routing engines such as OSRM often underestimate actual delivery times because they do not fully capture facility-level congestion, network dependencies and operational bottlenecks.

This project models a logistics network as a directed graph and combines network science with machine learning to improve ETA predictions and derive actionable operational insights.

## Key Results

| Metric | Result |
|---|---:|
| Delivery segments analysed | 144,867 |
| Cleaned segments | 142,267 |
| Facilities modelled | 1,657 |
| Delivery corridors | 2,783 |
| OSRM MAE | 17.20 min |
| Best model MAE | 10.11 min |
| MAE improvement | 41.2% |
| Within-15% accuracy | 31.9% |

## Methodology

1. Data preprocessing and exploratory analysis.
2. Directed graph construction using logistics facilities and delivery corridors.
3. Network analysis using Betweenness Centrality, PageRank and other graph metrics.
4. Bottleneck identification using a composite risk score.
5. Graph-based feature engineering.
6. Node2Vec embeddings for capturing network structure.
7. ETA prediction using XGBoost and graph-enhanced features.
8. Operational scenario analysis and business impact estimation.

## Model Comparison

| Model | MAE (min) | Within-15% |
|---|---:|---:|
| OSRM | 17.20 | 8.7% |
| XGBoost | 11.08 | 27.5% |
| XGBoost + Graph | 10.17 | 31.7% |
| XGBoost + Graph + Node2Vec | 10.11 | 31.9% |

## Business Applications

- Identification of high-risk logistics hubs.
- Detection of critical delivery corridors.
- Facility capacity optimization.
- FTL versus Carting decision support.
- SLA breach reduction.
- Revenue recovery scenario analysis.

## Repository Structure

- `notebook/` – Complete analysis and model development.
- `dataset/` – Project dataset (subject to availability and redistribution permissions).
- `report/` – Network Operations Strategy Memo.

## Technologies

Python, Pandas, NumPy, NetworkX, Scikit-learn, XGBoost, Node2Vec, Matplotlib, Seaborn and Plotly.

## Interactive Project

Explore the complete interactive case study:

[View Project](https://manan-loomba.vercel.app/)

## Disclaimer

This project is an analytical study based on the provided historical delivery dataset. Revenue recovery figures are scenario-based estimates and depend on assumed SLA penalty terms.