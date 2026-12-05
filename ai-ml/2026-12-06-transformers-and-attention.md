# Transformers and Attention

> _2026-12-06_ | Category: **ai-ml**

The architecture behind LLMs (ChatGPT, BERT).

**Self-Attention**: Allows the model to weigh the importance of different words in a sentence relative to each other.
*Example*: "The animal didn't cross the street because **it** was too tired." Attention helps the model know "it" refers to "animal", not "street".

Unlike RNNs that process words sequentially (slow), Transformers process all words in parallel, making them highly scalable.

**Encoder-Decoder**:
- BERT uses just Encoders (good for understanding/classification).
- GPT uses just Decoders (good for generation).
