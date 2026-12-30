<div align="center">

<a href="./README.md">🇹🇷 Türkçe</a> | <b>🇬🇧 English</b>

</div>

# RUGD Terrain Classification: YOLO26n-cls, ResNet-50, and ViT-B/16

Classification of terrain images from the RUGD dataset by dominant surface class and comparison of three architectures under identical conditions. Graduation thesis project, Electrical and Electronics Engineering, Bilecik Şeyh Edebali University.

All code is in a single notebook: [`rugd_siniflandirma.ipynb`](rugd_siniflandirma.ipynb)

## Method

- **Label:** Each image is labeled with the class covering the most pixels in its segmentation mask. Classes with at least 40 training images and at least 5 test images are retained.
- **Split:** The test set is fixed. The validation set is split by sequence so that frames from the same video never appear in both training and validation.
- **Training:** ImageNet-1k pretraining, AdamW, up to 30 epochs, model selection and early stopping based on validation macro-F1, 3 seeds (42, 100, 2024).
- **Statistics:** Sequence- and block-based bootstrap confidence intervals, Holm-corrected McNemar test.
- **Additional experiments:** Class weighting, clean training subset, aspect ratio, training from scratch, patch shuffling, and out-of-distribution (OOD) class analysis.
- **Qualitative analysis:** Predictions from all three models on the same test frames are displayed side by side.

## Running (Kaggle)

1. Upload the notebook to Kaggle (*File > Import Notebook*).
2. Set *Accelerator* to `GPU T4 x2` and *Internet* to `On`.
3. Add the RUGD `.tar` archive (Dataset Ninja format) via *Add Input*. If not added, the notebook attempts to download it from the internet.
4. Run with *Save & Run All*.

There are 9 main training runs and 13 additional experiments; full execution takes several hours. When the time budget (`TIME_BUDGET_H`) is reached, remaining additional experiments are skipped. To resume an incomplete run, attach the previous version's output as an input to the notebook: completed experiments are not retrained.

To run in another environment, install dependencies with `pip install -r requirements.txt` and update `ROOT` and `INPUT_DIR` in the configuration cell.

## Outputs

Written under `/kaggle/working/rugd_sonuclar_v2/<config_code>/`.

| File | Description |
|---|---|
| `ana_sonuc_tablosu.csv` | Mean ± standard deviation results for the three models |
| `makro_f1_guven_araligi.csv`, `makro_f1_farklari.csv`, `mcnemar.csv` | Statistical comparison |
| `ek_deney_tablosu.csv`, `yama_karistirma.csv` | Additional experiments |
| `ood_tablosu.csv`, `ood_atanan_siniflar.csv` | Out-of-distribution classes |
| `<model>_matris_roc.png`, `<model>_hatalar.png` | Confusion matrix, ROC curve, and error examples |
| `uc_model_test_karsilastirma.png` | Frames where all three are correct, disagree, or are all wrong |
| `sinif_bazli_test_tahminleri.png` | Equally spaced test frames from each class |
| `ood_atilan_siniflar_test_ornekleri.png` | Labels assigned to out-of-distribution classes |

## Limitations

- The test set contains a small number of sequences, so sequence-based confidence intervals are coarse.
- The learning rate differs by architecture and was not separately tuned.
- Ultralytics additionally applies EMA and gradient clipping during YOLO training.
- Additional experiments are run with a single seed.

## Dataset

RUGD images are not included in this repository. Source: M. Wigness et al., "A RUGD Dataset for Autonomous Navigation and Visual Perception in Unstructured Outdoor Environments", IROS 2019.
