# credit_card_fraud_detection
A Graph Attention Framework for detecting Credit Card transaction fraud

## Overview
This repository contains a complete workflow for detecting fraudulent transactions using **Graph Attention Networks (GAT)**. The notebook constructs a heterogeneous/relational transaction graph, trains a GAT-based classifier, and evaluates performance with standard classification metrics.

## Key Features
- Graph construction from raw transaction/entity data
- Multi-head GAT layers with attention-based message passing
- Reproducible training loop and evaluation
- Clear separation of data prep, modeling, and evaluation sections

## Results
- **ACC**: 0.9700
- **F1**: 0.9660
- **PRECISION**: 0.9833
- **RECALL**: 0.9493
- **LOSS**: 0.4734
