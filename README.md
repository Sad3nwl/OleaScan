# 🌿 OleaScan

**Olive Leaf Disease Classification Using Deep Learning**

## 📌 About the Project
OleaScan is an individual Computer Vision project that aims to classify olive leaf images into three categories and support early identification of olive leaf diseases.

**Input:** An image of a single olive leaf.  
**Output:** One of three classes: Healthy, Olive Peacock Spot, or Aculus olearius.

## 🎯 Project Objectives
- Build an image-classification system for olive leaf diseases.
- Apply image preprocessing and data augmentation.
- Develop a baseline CNN and compare it with transfer learning.
- Evaluate performance, especially disease detection recall for each class.

## 🏷️ Classification Classes
- **Healthy:** An even green leaf with no visible spots or marks.
- **Olive Peacock Spot:** Round dark spots, often surrounded by a yellow ring.
- **Aculus olearius:** Mite-damaged leaves that may appear yellow-brown or deformed, without the round spots typical of peacock spot.

## 📊 Dataset
The project uses **Olive v1** from Roboflow Universe, published by **baraah**.

- **Dataset:** [Olive v1 – Roboflow Universe](https://universe.roboflow.com/baraah/olive-bpehy)
- **Licence:** CC BY 4.0 (attribution required).
- **Original images:** 2,438
  - Healthy: 1,114
  - Olive Peacock Spot: 1,026
  - Aculus olearius: 298
- The fourth class, knot disease (38 images), is excluded because it has too few images.
- The training set also contains Roboflow-augmented copies.

## 🔬 Data Preparation
- Split the data into training, validation, and test sets using a stratified 70/15/15 split.
- Keep copies of the same original image in a single split to reduce data leakage.
- Keep one version per image in validation and test, and check near-duplicates using image hashing.
- Resize images to 224 × 224.
- Apply ImageNet mean and standard deviation normalization for the pretrained model.
- Inspect colour information using HSV conversion and histograms.
- Apply augmentation (flips, rotations, and brightness changes) to training images only.

## 🧠 Planned Models
- **Baseline:** Custom Convolutional Neural Network (CNN) trained from scratch.
- **Transfer Learning:** Fine-tuned MobileNetV2.

## 📈 Evaluation
Evaluation will be performed on the test set using:
- Accuracy
- Per-class precision and recall
- Confusion matrix

**Project targets:** test accuracy above 90% and recall of at least 80% for every class.

**Baselines:** random guessing is approximately 33%; always predicting “Healthy” scores approximately 46% (168 of 367 test images). Recall is particularly important because missing a diseased leaf is more costly than a false alarm.

## 🛠️ Technologies
- Python
- TensorFlow / Keras
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Google Colab

## 👩‍💻 Project Information
- **Course:** Computer Vision (0135326)
- **University:** Al-Zaytoonah University of Jordan
- **Project Type:** Individual
- **Student:** Sadeen Abdelrahman
- **Student ID:** 202311425
- 
## 📁 Repository Structure
- `Phase_1/`: Phase 1 proposal and documentation.
- `Phase_2/`: Reserved for Phase 2 deliverables.
- `Phase_3/`: Reserved for Phase 3 deliverables.

## 📄 Project Report
The Phase 1 proposal is available here: [Phase 1 Report](Phase_1/Phase_One_202311425.pdf).

## 📚 References
- baraah (2025). [Olive v1 – Roboflow Universe](https://universe.roboflow.com/baraah/olive-bpehy). CC BY 4.0.
- Sandler, M. et al. (2018). [MobileNetV2: Inverted Residuals and Linear Bottlenecks](https://arxiv.org/abs/1801.04381). CVPR.
---
*Developed as an academic Computer Vision project.*
