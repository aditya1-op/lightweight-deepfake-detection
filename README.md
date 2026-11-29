# Lightweight Deepfake Detection

**MobileNetV3-Small vs. ResNet18 · PyTorch · Transfer learning · Robustness · Grad-CAM**

A group research project evaluating real-versus-synthetic facial-image classification on RVF10K. The study compares classification performance, computational cost and sensitivity to image degradation, with gradient-based visual explanations.

## Manuscript

[Read the full research manuscript (PDF)](paper/Robust_Deepfake_Detection.pdf)

## Recorded results

| Model | Training stage | Held-out accuracy | ROC-AUC |
|---|---|---:|---:|
| MobileNetV3-Small | Earlier fine-tuning | 83.13% | — |
| ResNet18 | Earlier fine-tuning | 83.87% | — |
| MobileNetV3-Small | Extended fine-tuning | 85.63% | 0.9355 |

Evaluation uses 3,000 held-out images. Extended ResNet18 results in the notebook are **internal validation only** and are not directly comparable with these held-out scores. Corruption and explanation results use earlier checkpoints; they are not results for the extended MobileNet model.

These are recorded outputs from the supplied notebook and report, not independently rerun results. See [results provenance](docs/RESULTS.md).

## Visual results

### Earlier fine-tuned confusion matrices

![MobileNet confusion matrix](results/figures/cell_30_output_00.png)
![ResNet confusion matrix](results/figures/cell_30_output_01.png)

### ROC comparison

![ROC comparison](results/figures/cell_31_output_00.png)

### Grad-CAM comparison

![Grad-CAM](results/figures/cell_62_output_00.png)

See the [complete figure gallery](docs/RESULTS.md) for corruption plots.

## Method

- RVF10K: 10,000 facial images, balanced real/fake classes.
- Development split: 5,950 training and 1,050 validation images; 3,000 held out for evaluation.
- Transfer learning with MobileNetV3-Small and ResNet18.
- JPEG compression, Gaussian blur, Gaussian noise, brightness variation and resolution reduction.
- Accuracy, precision, recall, F1, ROC-AUC and confusion matrices.
- Parameter-count and recorded CPU evaluation comparisons.
- Grad-CAM and paired explanation consistency under compression.

## Explore the notebook

The [original notebook](notebooks/deepfake_detection_original.ipynb) retains saved outputs, including training logs and figures. It is an experimental research record, not a cleaned one-command training pipeline.

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
jupyter lab notebooks/deepfake_detection_original.ipynb
```

To rerun experiments, obtain RVF10K separately and adjust the notebook's dataset, checkpoint and output paths (`/home/student/...` and `Path.home()` references). Some cells depend on earlier interactive state, saved CSVs or model checkpoints, and execution order needs review. Dataset files and `.pth` weights were not supplied and are not included. Dependencies are inferred from imports; versions are not a recovered training-environment lockfile. The full training workflow has not been rerun for this repository package.

## Repository contents

- `notebooks/`: source notebook with saved outputs.
- `results/figures/`: 18 original embedded figures extracted without redrawing.
- `results/recorded_outputs.txt`: saved textual notebook outputs.
- `results/clean_metrics.csv`: stage-separated headline results.
- `results/extended_mobilenet_metrics.json`: recorded held-out metrics and confusion matrix.
- `results/figure_manifest.json`: figure provenance and SHA-256 hashes.
- `docs/RESULTS.md`: figure gallery and evaluation limitations.

## Team

Aditya Shenoy B, Rudransh Kapoor and Srijan Chauhan; supervising/corresponding author: Sudhina Kumar G K, Manipal Institute of Technology, MAHE. Individual task allocation is not specified in the supplied materials; this repository does not claim sole authorship.

## Scope and limitations

This study covers static real-versus-synthetic faces within the evaluated dataset. It does not establish generalization to unseen generators, video deepfakes or production forensic use. Strong blur substantially reduces fake-image recall. Grad-CAM provides diagnostic visualizations, not proof that predictions are correct.

The work is presented as a research project/manuscript; journal publication is not asserted. The clean manuscript is included in `paper/`. Dataset and third-party software retain their respective terms; no new license is applied to the group's work without agreement.
