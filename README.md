# Lightweight vs Conventional CNNs for Diabetic Retinopathy Grading

A small, reproducible comparison of a standard CNN (ResNet50) and a lightweight CNN (MobileNetV2) for grading diabetic retinopathy (DR) severity from retinal fundus images. The aim is to measure how much accuracy is traded for model size and speed, which matters for deploying screening tools in low-resource settings.

**Status:** research prototype for learning and demonstration. It is not clinically validated and must not be used for diagnosis.

## Task

Five-class DR severity grading from a fundus photograph:

| Grade | Meaning |
|---|---|
| 0 | No DR |
| 1 | Mild |
| 2 | Moderate |
| 3 | Severe |
| 4 | Proliferative |

## Dataset

- **APTOS 2019 Blindness Detection** (Asia Pacific Tele-Ophthalmology Society), originally released as a Kaggle competition.
- This notebook loads a resized copy of the competition's training images from Hugging Face: [`bumbledeep/aptos`](https://huggingface.co/datasets/bumbledeep/aptos). The images were resized by the uploader, and the dataset is not redistributed in this repository.
- Stratified split by image: 70% train, 15% validation, 15% test (test set: 550 images). Random seed 42.

## Method

- Pretrained ImageNet weights, with the final layer replaced for 5 classes and all layers fine-tuned.
- Input size 224 x 224, ImageNet normalisation.
- Augmentation: random horizontal flip, rotation up to 15 degrees, small brightness and contrast jitter.
- Class-weighted cross-entropy loss to reduce the effect of class imbalance.
- AdamW optimiser, learning rate 3e-4, batch size 32, 8 epochs.
- The checkpoint with the best validation quadratic weighted kappa (QWK) is evaluated on the test set.
- Inference time is measured with batch size 1 on a Colab GPU, averaged over 100 forward passes after a warm-up.

## Results (test set, n = 550, single run)

| Model | QWK | Accuracy | Macro F1 | Parameters (M) | Size (MB) | Inference (ms/image, GPU) |
|---|---|---|---|---|---|---|
| ResNet50 | 0.865 | 0.751 | 0.602 | 23.5 | 94.4 | 8.5 |
| MobileNetV2 | 0.862 | 0.778 | 0.633 | 2.2 | 9.2 | 6.9 |

![Confusion matrices](confusion_matrices.png)

Raw numbers are in [`results.csv`](results.csv).

### Observations

- MobileNetV2 reached a QWK almost identical to ResNet50 (0.862 vs 0.865) with about one tenth of the parameters and file size.
- Both models classify grade 0 (no DR) well. Most errors are between neighbouring grades, especially moderate (2) and severe (3).
- ResNet50 predicted "severe" for 43 of the 150 moderate cases, while MobileNetV2 did so for 19.
- Grades 3 and 4 have few test images (29 and 44), so per-class results for them are noisy.

## Limitations

- **Single run, single split, one seed.** No confidence intervals or repeated runs, so the small differences between the two models (for example in QWK) should not be treated as meaningful.
- **Split by image, not by patient.** The dataset has no patient identifiers, so images from the same patient may appear in several splits, which can make results look better than they would be on new patients.
- **One public dataset.** Performance on other populations, cameras or image quality is unknown.
- **Inference timings** were measured on a Colab GPU. They do not represent speed on phones, embedded devices or CPUs.
- **Resized images.** The Hugging Face copy is a resized version, which may affect small lesions and could differ from results on the original resolution.
- This is not a medical device and was not evaluated by clinicians.

## How to run

1. Open `dr_lightweight_cnn_comparison.ipynb` in [Google Colab](https://colab.research.google.com) (rename if your notebook file has a different name).
2. Set **Runtime > Change runtime type > T4 GPU**.
3. Run all cells in order. The dataset is downloaded automatically from Hugging Face. Training both models takes roughly 10 to 25 minutes.

Required libraries are listed in `requirements.txt`.

## Relation to other work

This repository is a standalone demonstration and is not the code or the results of any submitted or published paper.

## Acknowledgements

- APTOS 2019 Blindness Detection dataset (Asia Pacific Tele-Ophthalmology Society).
- Resized copy hosted on Hugging Face by its uploader (`bumbledeep/aptos`).
- Pretrained ImageNet models from torchvision.

## Author

Shumaila Keerio. Biomedical engineer (BE) and MBA, working on AI for health.
