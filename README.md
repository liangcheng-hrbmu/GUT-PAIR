# Introduction

This project implements a **GCN-Transformer hybrid neural network** for predicting associations between microbes and diseases. Unlike traditional CNN approaches that process data as 2D images, our model leverages graph structure data to better capture the complex relationships in biomedical networks.

# Key Features

- 🧬 **Graph Neural Networks**: Uses GCN-Transformer architecture for graph-structured data
- 🔬 **Multi-modal Integration**: Combines species features and disease features
- 📊 **Comprehensive Evaluation**: Multiple metrics including ROC-AUC, PR-AUC, F1-score
- ⚡ **GPU Acceleration**: Optimized for high-performance computing
- 🔄 **Flexible Configuration**: Modular design with extensive hyperparameter options
- 📈 **Advanced Visualization**: Training monitoring and result analysis tools

# Model Architecture

## GCN-Transformer Hybrid

Input Graph
    │
    ├── GCN Layers
    │   ├── Node feature extraction
    │   └── Local structure learning
    │
    ├── Transformer Encoder
    │   ├── Multi-head self-attention
    │   └── Global dependency modeling
    │
    └── Prediction Head
        ├── Feature interaction
        └── Association probability

## Key Components

1. Graph Construction: Bipartite graphs connecting microbes and diseases

2. GCN Layers: Capture local neighborhood information

3. Transformer Encoder: Model global dependencies with self-attention

4. Multi-head Attention: Enhanced feature interaction modeling