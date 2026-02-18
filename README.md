## Click command/cltr+shift+v for a better view
# COSC 4P96 Assignment A1
# Vraj Alpeshbhai Patel 
# ID : 7964794
This project implements a complete semi-supervised learning pipeline on Fashion-MNIST in a single notebook.

## What the Notebook Covers
- Stage 1: dataset loading, preprocessing (min-max and z-score), and augmentation
- Stage 2: supervised baseline MLP with early stopping
- Stage 3: regularization sweeps (dropout and weight decay)
- Stage 4: consistency regularization (core and full pipeline)
- Stage 5: component contribution analysis and extra evaluations

## Project Structure
- stage1.ipynb: all experiments, plots, and summaries
- data/: Fashion-MNIST data (downloaded by torchvision)
- results/: saved histories, summary JSON/CSV files, plots, and checkpoints

## How to Run
1. Open stage1.ipynb in VS Code.
2. Run cells in order (Kernel > Restart & Run).
3. Outputs are written under results/.

## Key Settings
- Seeds: 1, 123, 12345
- Metrics: test accuracy (primary), training time and convergence (secondary)
- Reporting: mean -/+ std across seeds

## Notes
- Augmentations use horizontal flips and small rotations.
- Consistency regularization uses a lambda warm-up schedule.
- Saved summaries in results/ can be reused without rerunning training.

## Generated Outputs
The project automatically saves:
- CSV summaries
- JSON summaries
- Validation curves
- Loss curves
- Confusion matrices
- Accuracy comparison plots
- Labeled percentage scaling plots

Saved under: results/ (organized by experimental stage)

### Stage 1 — Preprocessing
- Raw
- Min-Max
- Z-score normalization

### Stage 2 — Supervised Baseline
- LR sweep
- Momentum sweep
- Initialization comparison

### Stage 3 — Regularization
- Dropout sweep
- Weight decay sweep
- Ablation analysis

### Stage 4 — Semi-Supervised Learning
- Consistency regularization (CORE and FULL)
- Bonus:Pseudo-labeling (CORE and FULL)
- Confidence threshold experiments
- Labeled percentage scaling (5%, 10%, 25%, 50%)
- Upper-bound comparison (100% labels)

### Statistical Analysis
- Mean and standard deviation across seeds
