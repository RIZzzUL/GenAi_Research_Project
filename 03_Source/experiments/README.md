# BRIG-GNN experiment run

Use the public HAM10000 image and segmentation archives under data/ham10000.zip and data/masks.zip. Put the PH2 benchmark archive under data/ph2.zip. The downloaded images, predictions, and model weights are excluded from version control. The Windows experiment environment uses CUDA-enabled PyTorch.

Run these commands from the experiments directory with its Python environment active.

    python prepare_folds.py
    python -u run_folds.py --mask-controls
    python -u summarize.py
    python -u external_ph2.py
    python update_paper.py

The runner fixes five outer lesion-grouped folds, with one inner lesion-grouped validation fold. It fits each U-Net using outer-training masks and chooses the checkpoint and threshold using inner-validation masks. Expert test masks support segmentation measurement and the explicitly labeled oracle mask ablation. The primary models infer masks from images alone. All models within a fold receive the same lesion partitions and seeds. The learned-pooling control matches GAT's readout and bypasses message passing. Mask controls hold the intervention's protected region fixed to the predicted lesion.

Each fold records image IDs, lesion IDs, exact JPEG hashes, split assignments, checkpoint configuration, validation metrics, model weights, operating points, clean and perturbed test scores, segmentation metrics, and an attribution probe. The summary uses paired lesion-group bootstrap resampling within folds. McNemar and DeLong outputs are image-level descriptive checks because multiple images can represent one lesion. The PH2 evaluation uses fold checkpoints selected using HAM10000 and records the binary class mapping.

The source mask collection contains a mask for each HAM10000 image. The audit distinguishes membership in the mask collection from supervision and checkpoint selection in each run. The original fitted segmenter's training manifest is unavailable.

The input resolution check remains a separate comparison. The default run uses 128 by 128 images. Use a separate output root for any higher-resolution run so that its fold products can be compared with this run without overwriting them.
