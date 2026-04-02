# Deep Learning Interview Questions

> Top 30 questions covering neural networks, CNNs, RNNs, and Transformers.

---

## Neural Network Fundamentals

**Q1. Explain backpropagation step by step.**
1. Forward pass: compute predictions from input to output
2. Compute loss (e.g., cross-entropy)
3. Backward pass: use chain rule to compute ∂L/∂w for every weight
4. Weight update: w = w - lr * ∂L/∂w
5. Repeat for each mini-batch

**Q2. What is the vanishing gradient problem? How do you solve it?**
In deep networks, gradients shrink as they propagate backward through sigmoid/tanh activations. Early layers receive near-zero gradients → barely learn. Solutions: ReLU activation, residual connections (ResNet), LSTM gates, batch normalisation, better weight initialisation (Xavier/He).

**Q3. What is the exploding gradient problem?**
Gradients grow exponentially in deep/recurrent networks → training instability (NaN loss). Solutions: gradient clipping (`torch.nn.utils.clip_grad_norm_`), careful LR, LSTM gating.

**Q4. Compare activation functions: sigmoid vs tanh vs ReLU vs GELU.**
Sigmoid: (0,1) range, vanishing gradient, used in binary output. Tanh: (-1,1), zero-centred, still has vanishing gradient. ReLU: fast, solves vanishing gradient, dying ReLU (dead neurons). GELU: smooth, probabilistic interpretation, used in Transformers. Default: ReLU for hidden layers, GELU for Transformers.

**Q5. What is batch normalisation and why does it help?**
Normalise layer activations to mean=0, std=1 per mini-batch, then scale/shift with learnable γ and β. Benefits: faster convergence, acts as regulariser, reduces sensitivity to LR and initialisation. Note: different behaviour at train vs inference (uses running statistics at test time).

---

## CNNs

**Q6. Explain the convolution operation. What does a filter learn?**
Filter (kernel) slides over input, computes dot product at each position → feature map. Filters learn local patterns: edges (first layer) → textures → shapes → semantic features (deeper layers). Multiple filters learn different features in parallel.

**Q7. What is the purpose of pooling?**
Spatial downsampling: reduces feature map size, reduces parameters, adds translation invariance. Max pooling: take max in window (keeps strongest activation). Average pooling: take mean.

**Q8. What are residual connections (ResNet)? Why are they important?**
Skip connections: output = F(x) + x. If F(x) → 0, output = x (identity mapping). Enables gradient flow directly through skip connections, solving vanishing gradient in 100+ layer networks. Won ImageNet 2015 by a large margin.

**Q9. What is transfer learning? Explain feature extraction vs fine-tuning.**
Pre-trained model (e.g., ResNet50 on ImageNet) → reuse learned features. Feature extraction: freeze all conv layers, train only new head (fast, less data needed). Fine-tuning: unfreeze top layers, train with small LR (better accuracy, more data needed).

**Q10. What is data augmentation? Give 5 examples.**
Artificially expand training data to reduce overfitting. Examples: random horizontal flip, random crop, colour jitter, rotation, Gaussian noise, cutout, mixup. Applied only to training data, never test.

---

## RNNs and LSTMs

**Q11. Why can't a standard RNN handle long sequences?**
Vanishing gradient: gradient signal from step t must flow back through all previous steps. After 10–20 steps, gradients become negligible → RNN can't learn long-range dependencies.

**Q12. How does an LSTM solve the vanishing gradient problem?**
Cell state (long-term memory) acts as a highway: gradients can flow back with minimal modification. Gates control what to forget, what to add to cell state, and what to output. Forget gate: how much cell state to retain. Input gate: what to add. Output gate: what to expose as hidden state.

**Q13. What is the difference between LSTM and GRU?**
GRU has 2 gates (update, reset) vs LSTM's 3 gates. No separate cell state. Fewer parameters → faster training. Usually comparable accuracy. Use GRU for smaller datasets/faster training, LSTM for larger models.

**Q14. What is a bidirectional RNN? When would you use it?**
Process sequence both forward and backward, concatenate hidden states. Captures context from both directions. Use for: NER, POS tagging, BERT-like tasks where you have the full sequence. Cannot use for generation (no future context available).

---

## Transformers

**Q15. Explain the attention mechanism.**
Query (Q), Key (K), Value (V) matrices. Attention(Q,K,V) = softmax(QK^T / √d_k) * V. Each query attends to all keys, weights sum to 1 via softmax, output is weighted sum of values. Intuitively: which other tokens should I attend to?

**Q16. What is multi-head attention?**
Run h attention heads in parallel, each with different learned projections of Q, K, V. Concatenate outputs, project. Each head can attend to different aspects of the sequence simultaneously. Typical: h=8 or h=16 heads.

**Q17. What is positional encoding? Why is it needed?**
Transformers have no inherent notion of sequence order (unlike RNNs). Positional encodings (sinusoidal or learned) are added to embeddings to inject position information. Without them, "the cat sat" and "sat the cat" would look identical.

**Q18. What is the difference between encoder-only, decoder-only, and encoder-decoder Transformers?**
Encoder-only (BERT): bidirectional, good for understanding tasks (classification, NER, QA). Decoder-only (GPT): causal (can only attend to past), good for generation. Encoder-decoder (T5, BART): seq2seq tasks (translation, summarisation).

---

## Training and Optimisation

**Q19. Compare SGD, Adam, and AdamW.**
SGD + Momentum: good generalisation, sensitive to LR, needs careful tuning. Adam: adaptive LR per parameter, fast convergence, but may overfit. AdamW: Adam + decoupled weight decay → better generalisation, preferred for training large models (Transformers).

**Q20. What is gradient clipping and when do you use it?**
Cap gradient norm at a threshold before the update: `clip_grad_norm_(params, max_norm=1.0)`. Use when: training RNNs, Transformers with large sequences, or any time you see NaN loss or exploding gradients.

**Q21. What is learning rate warmup?**
Gradually increase LR from 0 to target value over N steps, then decay (cosine or linear). Prevents instability at the start of training when gradients are noisy. Standard for Transformer training.

---

*Questions 22–30 coming soon — covering: knowledge distillation, quantisation, GANs, VAEs, ViT, diffusion models, PyTorch-specific.*
