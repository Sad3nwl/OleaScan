# Phase 2 — Dataset Preparation and Baseline CNN

## Overview
This phase focuses on preparing the olive leaf disease dataset and implementing a baseline Convolutional Neural Network (CNN) for image classification using **PyTorch**.

The workflow follows the practical structure introduced in the Computer Vision course labs.

## Dataset
The prepared dataset contains three labelled classes:

- **Healthy**
- **Aculus olearius**
- **Olive peacock spot**

It is divided into training, validation, and test sets. The test set is reserved for final evaluation in Phase 3.

For the class distribution and split counts, see [Dataset Information](dataset_info.md).

## Preprocessing
The preprocessing pipeline includes:

- Resizing images to **224 × 224** pixels.
- Converting images into PyTorch tensors.
- Normalizing RGB channels using ImageNet mean and standard deviation.
- Applying data augmentation to the training set only:
  - Random horizontal flipping.
  - Random rotation.
- Using PyTorch `ImageFolder` and `DataLoader` for dataset loading and batching.

## Baseline Model
A custom CNN named `OliveCNN` is implemented using PyTorch.

The architecture includes:
- Three convolutional layers.
- ReLU activation functions.
- Max pooling layers.
- Adaptive average pooling.
- Fully connected layers.
- Dropout for regularization.
- Three output classes.

**Training configuration:**
- Loss Function: Cross-Entropy Loss.
- Optimizer: Adam.
- Batch Size: 32.
- Epochs: 15.

The model with the lowest validation loss is saved as the best baseline model.

## Evaluation and Visualization
The notebook includes:

- Training and validation loss curves.
- Training and validation accuracy curves.
- Validation loss and accuracy.
- Dataset inspection and sample image visualization.

The test set is intentionally reserved for the final evaluation in Phase 3. Training results should be added to the repository only after the notebook has been executed.

## Notebook
The notebook file is intended to be named `Phase_2.ipynb` and contains the complete implementation, including dataset loading, preprocessing, model architecture, training, validation, and visualizations.

### Running the Notebook
1. Open the notebook using Google Colab.
2. Upload `olive_3classes_clean.zip` when prompted.
3. Run the cells sequentially.
4. Review the training and validation curves.
5. Download the saved model weights and training history.

## Environment
Install the dependencies listed in [requirements.txt](requirements.txt). Google Colab already provides the `google.colab` upload/download utilities used by the notebook.

## Phase 2 Deliverables
- Prepared and labelled dataset with train, validation, and test splits.
- PyTorch preprocessing pipeline.
- Custom CNN baseline implementation.
- Training and validation loss curves.
- Preliminary validation evaluation.
- Completed Google Colab notebook.

## Next Phase
Phase 3 will focus on final model development, including fine-tuned **MobileNetV2**, model comparison, test-set evaluation, and final performance analysis.

---

**Project:** OleaScan — Olive Leaf Disease Classification  
**Course:** Computer Vision (0135326)  
**Project Track:** Track A — Image Classification  
**Student ID:** 202311425
