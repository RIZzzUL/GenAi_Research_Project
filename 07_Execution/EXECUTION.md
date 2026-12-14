# Reproduce the BRIG-GNN experiments

1. Open a terminal in `03_Source/experiments`. Create a Python environment. The reported runs used Python 3.14.2, PyTorch 2.10.0+cu128 and torchvision 0.25.0+cu128. Install compatible [PyTorch and torchvision](https://pytorch.org/get-started/locally/) for your hardware, then run `python -m pip install -r requirements.txt`. CUDA is required for full training. The single-image demo can use CPU builds.
2. Follow the [dataset guide](../04_Data/DATASET_LINKS.md) to prepare `data/ham10000.zip` and `data/masks.zip`. Prepare `data/ph2.zip` only for the optional PH2 benchmark. The original split Dataverse downloads need to be assembled as described in the guide.
3. Run the commands below in order. Torchvision downloads its pretrained ResNet weights on first use. The training path requires a CUDA GPU and sufficient storage for data and fold checkpoints.

```text
python prepare_folds.py
python precache.py
python -u run_folds.py --mask-controls
python -u summarize.py
python -u run_fusion.py
python -u run_cnn_control.py
python -u external_ph2.py
```

Final reports appear under `runs/summary`, `runs/fusion`, `runs/cnn_control`, and `runs/external`. The submission includes the original saved outputs under `05_Results`. The grouped folds and threshold selection are documented in the paper. `external_ph2.py` is optional for the primary HAM10000 experiments.

## Run the local demonstration

From `03_Source/experiments`, run:

```text
python demo_inference.py path/to/dermoscopic_image.jpg --output demo-output.png
```

The ZIP contains the fold-1 U-Net and typed graph checkpoints in `demo_checkpoints`. Inference also initializes the frozen ImageNet ResNet-18 feature extractor and may download its weights on first use. The local demo runs on CPU and saves the predicted mask, SLIC boundaries, model scores and Gradient × Input overlay. An actual test run on HAM10000 image ISIC_0024307 is included at `05_Results/Figures/Local_Demo_Output.png`. The model produced the top score for `nv` (96.81%). That single demonstration is separate from the five-fold metrics.


## Reproduce the reviewer statistics

From `03_Source/experiments`, run:

```text
python reviewer_statistics.py --runs ../../05_Results --output reviewer_statistics.json
python reviewer_supplement.py reviewer_statistics.json Reviewer_Supplement.pdf
```

These commands recalculate the reported specificity and false-positive intervals, attribution intervals, per-fold operating points, segmentation overlap, and validation histories from the included records. To train the new graph controls after completing the original fold runs and SLIC cache, use `python -u run_reviewer_controls.py`, then run `python reviewer_statistics.py` against the experiment outputs.

## Reproduce the three-seed study

Run the original fold commands first. Then use the same manifests to retrain both additional schedules from the experiments directory.

```text
python -u run_folds.py --seed-offset 1000 --output-root runs/three_seed/offset1000 --save-validation --graph-models gat typed typed_inv --image-models resnet18 efficientnet_b0
python -u run_folds.py --seed-offset 2000 --output-root runs/three_seed/offset2000 --save-validation --graph-models gat typed typed_inv --image-models resnet18 efficientnet_b0
python summarize_three_seeds.py
```

The summary validates fold assignments, computes fusion weights from inner-validation probabilities, and scores the saved outer predictions. Each seed offset uses a separate checkpoint folder.
