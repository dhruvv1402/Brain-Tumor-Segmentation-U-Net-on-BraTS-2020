Brain Tumor Segmentation using U-Net (BraTS 2020)
This repository contains a deep learning pipeline for the automated segmentation of brain tumors from multi-modal MRI scans using the BraTS 2020 dataset. The model effectively identifies and delineates three distinct tumor sub-regions: the necrotic core, peritumoral edema, and enhancing tumor.

Project Highlights
Architecture: Optimized 2D U-Net for dense, multi-class pixel-wise classification.

Data Handling: Custom Data Generator to efficiently process 3D volumes (T1ce and FLAIR) in batches, preventing memory overflow.

Preprocessing: Targeted slice extraction (indices 60–135), spatial resizing to 128x128, and label remapping.

Evaluation: Comprehensive assessment using Dice Coefficient, Mean IoU, Sensitivity, and Specificity.

Results
The model demonstrates strong generalization on unseen test data:

Global Dice Coefficient: 0.6480

Accuracy: >99%

Per-Class Dice: Edema (0.7667), Enhancing (0.7395), Necrotic (0.5916).
