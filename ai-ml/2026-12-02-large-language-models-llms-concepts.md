# Large Language Models (LLMs) Concepts

> _2026-12-02_ | Category: **ai-ml**

How ChatGPT works.

1. **Pre-training**: Train a massive transformer on the internet to predict the next token (word piece). Result: Base model (knows grammar, facts, but isn't helpful).
2. **Supervised Fine-Tuning (SFT)**: Train on high-quality Q&A pairs to make it act like an assistant.
3. **RLHF (Reinforcement Learning from Human Feedback)**: Humans rank model responses. Train a Reward Model. Use PPO (Proximal Policy Optimization) to make the LLM maximize the reward (be helpful and harmless).

**Parameters**: The weights/biases learned. 7B, 70B, 175B. More = smarter but requires more GPU VRAM.
