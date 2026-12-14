# Viva preparation

Be ready to explain your own contributions and show the corresponding code or experiment output. During the demo, run one image through the fold-1 checkpoints and identify the predicted mask, superpixels, and attribution overlay.

- Why group by lesion? Multiple views of one lesion can otherwise appear across both training and testing.
- What did the graph ablation isolate? It held regional inputs and connectivity fixed. Typed attention also used a larger graph head (88,660 vs. 47,048 trainable parameters), so the gain reflects the tested configuration as a whole.
- Which model won? CNN–CNN gave the highest pooled macro-F1. The +3.98-point contribution applies to typed attention within the graph.
- What does an attribution overlay show? Which regions influence the model output under this method. It does not establish clinical correctness.
- Why do the paper and demo show different kinds of scores? The local demonstration is a single fold-1 inference, while the paper aggregates held-out predictions across all five folds.
