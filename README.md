Transformer from Scratch
A complete decoder-only transformer (GPT-style) built from scratch using PyTorch. Every component — self-attention, multi-head attention, positional embeddings, feed-forward networks, layer normalization, residual connections, and causal masking — implemented manually with full mathematical explanations.
Trained on Shakespeare, the model learns to generate coherent text character by character.
What This Covers

Self-attention — the Q, K, V mechanism with scaled dot-product, explained with math and code
Multi-head attention — parallel attention heads learning different patterns, concatenated and projected
Causal masking — preventing future token leakage in autoregressive generation
Positional embeddings — injecting sequence order into a permutation-invariant architecture
Feed-forward networks — position-wise transformation with 4x expansion
Residual connections — gradient highways enabling deep network training
Layer normalization — Pre-Norm variant for stable training
Autoregressive generation — sampling text one token at a time
Attention visualization — seeing what each head actually learns to attend to

Model Architecture
ComponentDetailsTypeDecoder-only (GPT-style)Layers6 transformer blocksAttention Heads6 per layerEmbedding Dimension384Feed-Forward Dimension1536 (4x expansion)Context Window256 charactersVocabulary65 characters (Shakespeare character set)Total Parameters~10MTraining DataTiny Shakespeare (~1MB)
Results
The model starts generating random garbage before training. After 5000 steps on a single GPU, it generates text with proper Shakespeare-like structure — character names, dialogue formatting, iambic rhythm, and coherent (if occasionally nonsensical) sentences.
Key Takeaway
This is the same architecture that powers GPT, Claude, Cohere Command, Gemini, and Llama. The difference is scale — billions of parameters instead of millions, trillions of tokens instead of one million, BPE tokenization instead of character-level. The core mechanism is identical to what we built here.
Tech Stack

PyTorch — model building and training
Google Colab — free GPU for training
Matplotlib — attention pattern visualization