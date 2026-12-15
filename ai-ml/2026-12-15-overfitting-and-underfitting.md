# Overfitting and Underfitting

> _2026-12-15_ | Category: **ai-ml**

The Bias-Variance Tradeoff.

**Underfitting (High Bias)**: Model is too simple. It doesn't capture the pattern. Performs poorly on training AND test data. (E.g., using a straight line to fit a curve).
*Fix*: More complex model, train longer, add features.

**Overfitting (High Variance)**: Model is too complex. It memorized the training data noise. Performs great on training, TERRIBLE on test data.
*Fix*: More data, Regularization (L1/L2), Dropout, Early Stopping.

**Key Takeaway**: The goal is a model that *generalizes* well to unseen data.
