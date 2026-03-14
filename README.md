# Brain Tumor Segmentation (BraTS 2020)

This repository implements a deep learning pipeline for automated, multi-class segmentation of brain tumors from volumetric MRI scans using a **2D U-Net** architecture.

## Project Overview
Accurate segmentation is vital for oncological treatment planning. This project utilizes the **BraTS 2020** dataset to delineate three tumor sub-regions:
* **Necrotic Core (NCR)**
* **Peritumoral Edema (ED)**
* **Enhancing Tumor (ET)**

## Technical Specifications
* **Architecture:** 2D U-Net (Encoder-Decoder with skip connections).
* **Frameworks:** TensorFlow, Keras.
* **Input Modalities:** Dual-channel input utilizing **T1ce** and **T2-FLAIR** sequences.
* **Optimization:** Custom **DataGenerator** for memory-efficient batch processing.
* **Preprocessing:** * Informative slice extraction (indices 60–135).
    * Bilinear spatial resizing to 128 x 128.
    * One-Hot Encoding for multi-class semantic labels.

## Performance Metrics
Evaluated on an unseen test set:

| Metric | Score |
| :--- | :--- |
| **Accuracy** | 99.27% |
| **Precision** | 99.34% |
| **Sensitivity (Recall)** | 99.16% |
| **Specificity** | 99.78% |
| **Global Dice Coefficient** | 0.6480 |
| **Mean IoU** | 0.8426 |

### Class-Specific Dice Coefficients
* **Peritumoral Edema:** 0.7667
* **Enhancing Tumor:** 0.7395
* **Necrotic Core:** 0.5916
