# Autoregressive Transformer (GPT) from Scratch

A character-level Transformer language model implemented from scratch in **PyTorch**, built to understand the core architecture and mathematics behind modern Large Language Models.

Inspired by **Andrej Karpathy's Neural Networks: Zero to Hero** series and the **Attention Is All You Need** paper.

## Features

* Custom Transformer Decoder architecture
* Multi-Head Causal Self-Attention
* Token & Positional Embeddings
* Feed-Forward Networks with GELU
* Layer Normalization & Residual Connections
* Custom training pipeline and batching
* AdamW optimization
* Autoregressive text generation
* Custom weight initialization

## Tech Stack

* Python
* PyTorch
* NumPy
* Matplotlib

## Getting Started

### Install Dependencies

```bash
pip install torch numpy matplotlib
```

### Clone Repository

```bash
git clone https://github.com/poojith62/GPT-from-Scratch.git
cd GPT-from-Scratch
```

### Train

Place your training corpus in `input.txt` and run:

```bash
python train.py
```

### Generate Text

After training:

```bash
python generate.py
```

Hyperparameters such as `batch_size`, `block_size`, `max_iters`, and `learning_rate` can be adjusted directly in `train.py`.

## Acknowledgments

* **Andrej Karpathy** — Neural Networks: Zero to Hero
* **Vaswani et al.** — *Attention Is All You Need*

**Developed by Poojith Sai Jasti**
