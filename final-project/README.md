# Transfer learning vs training from scratch

`transfer_learning_research.ipynb` compares three ResNet18 strategies (`scratch`, `frozen`, `finetune`) on CIFAR-10 (1/10/50/100% of the training data, 3 seeds) and PathMNIST (10/100%, 1 seed). The full experiment takes about 1.5 h on a free Colab T4 GPU. The notebook is saved with the outputs and conclusions of a complete run.

## Running on Google Colab
1. Upload the notebook: File → Upload notebook.
2. Runtime → Change runtime type → **T4 GPU**.
3. Runtime → **Run all**, and allow Google Drive access when asked.
4. Keep the tab open. If Colab disconnects, reconnect and click Run all again: finished runs are read from `results.csv` and skipped.

Everything is saved to `MyDrive/transfer_learning_research/`:
- `results.csv`, `history.csv`: one row per run, and per-epoch history
- `summary.csv`, `transfer_gain.csv`, `significance.csv`, `data_efficiency.csv`, `per_class_accuracy_10pct.csv`, `knn_features.csv`: analysis tables
- `fig_*.png`: figures for the report (dpi 150)
- `predictions/`, `features_*.npz`, `data/`: test predictions, ImageNet features and the cached datasets

The tables and figures from the completed run are also in `results/`.

To re-run only the analysis, run sections 1–2 and then section 7. It reads only the saved files and does no training.
