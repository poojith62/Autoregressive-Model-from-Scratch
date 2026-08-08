Autoregressive Transformer (GPT) from Scratch
A character-level transformer language model implemented entirely from scratch in PyTorch. This project mirrors the GPT-2 architecture and was developed to gain a rigorous, first-principles understanding of multi-head self-attention mechanisms and the foundational mathematics behind modern Large Language Models.

This repository was built following the architectural guidance and practical exposure provided by Andrej Karpathy's Neural Networks: Zero to Hero series and the ng-video-lecture repository.

Key Features
Custom Architecture: Full PyTorch implementation of a Transformer Decoder block, including Multi-Head Self-Attention, Feed-Forward Networks, and Layer Normalization.

End-to-End Training Pipeline: Complete training loop featuring custom dataset loaders, batching, and manual hyperparameter tuning.

Optimized Initialization: Custom weight initialization scripts designed to stabilize early training and improve convergence rates.

Inference Management: Optimized generation scripts that carefully manage context windows and memory usage during sequence generation.

Tech Stack
Language: Python

Framework: PyTorch

Libraries: NumPy, Matplotlib (for loss visualization)

Model Architecture
The model is a scaled-down, character-level autoregressive language model that predicts the next character in a sequence given the previous context. It relies entirely on the self-attention mechanism to route information across the sequence context window.

Embedding: Token and Positional Embeddings

Attention: Multi-Head Causal Self-Attention

Activation: GELU (Gaussian Error Linear Unit)

Optimization: AdamW optimizer

Getting Started
Prerequisites
Ensure you have Python 3.8+ installed along with PyTorch.

Bash
pip install torch numpy matplotlib
Installation
Clone the repository:

Bash
git clone https://github.com/poojith62/GPT-from-Scratch.git
cd GPT-from-Scratch
Prepare your dataset:
Replace the default input.txt with your own custom text corpus (e.g., speculative fiction web novels, code snippets, or Shakespeare) to train the model on a specific domain.

Training the Model
To initiate the training loop and begin optimizing the model weights:

Bash
python train.py
Note: You can adjust hyperparameters such as batch_size, block_size (context window), max_iters, and learning_rate directly inside train.py based on your available compute.

Generating Text
Once the model is trained and the weights are saved, you can generate new coherent sequences:

Bash
python generate.py
Acknowledgments
Andrej Karpathy: For the exceptional Neural Networks: Zero to Hero lectures that demystified the underlying mechanics of GPT architectures.

Original Paper: Attention Is All You Need (Vaswani et al., 2017)

Developed by Poojith Sai Jasti.