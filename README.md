# 🌿 OleaScan

**Olive Leaf Disease Classification Using Deep Learning**

## 📌 About the Project

OleaScan is an individual Computer Vision project that uses deep learning to classify olive leaf images into three categories. The goal is to support the early identification of visible olive leaf diseases.

This project was developed as part of the **Computer Vision course (0135326)** at **Al-Zaytoonah University of Jordan**. Its workflow and implementation are guided by the concepts, methods, and practical topics covered in the university course, and are applied to the olive leaf disease classification problem.

- **Input:** An image of a single olive leaf.
- **Output:** One of three classes: Healthy, Olive Peacock Spot, or Aculus olearius.
- **Track:** Track A – Image Classification.

## 🎯 Project Objectives

- Build an image-classification system for olive leaf conditions.
- Prepare and preprocess an image dataset for model training.
- Develop a baseline Convolutional Neural Network (CNN).
- Experiment with model improvements and select the final model using validation data.
- Evaluate the selected model on the held-out test set and analyse its errors.

## 🏷️ Classification Classes

- **Healthy:** Olive leaves without visible disease symptoms.
- **Olive Peacock Spot:** Leaves showing characteristic dark, often circular spots.
- **Aculus olearius:** Leaves affected by mite damage, which may appear yellow-brown or deformed.

## 📊 Dataset

The project uses the **Olive Dataset** published by **baraah** on Roboflow Universe.

- **Source:** [Olive Dataset – Roboflow Universe](https://universe.roboflow.com/baraah/olive-bpehy)
- **Licence:** CC BY 4.0 (attribution required).
- **Phase 1 documented version:** 2,438 images across the three selected classes. The knot disease class was excluded from the project scope.
- **Phase 2 prepared dataset:** 3,230 images after further cleaning, organization, and preparation of the same underlying dataset source, before data augmentation.

### Phase 2 Dataset Distribution

| Class | Train | Validation | Test | Total |
|---|---:|---:|---:|---:|
| Healthy | 1,490 | 165 | 166 | 1,821 |
| Aculus olearius | 298 | 45 | 45 | 388 |
| Olive peacock spot | 718 | 152 | 151 | 1,021 |
| **Total** | **2,506** | **362** | **362** | **3,230** |

The Phase 2 test split was kept separate from model training and validation. It is reserved for the final evaluation in Phase 3.

- **Dataset download:** [Prepared dataset on Google Drive](https://drive.google.com/file/d/1CPKG8rviJ2Y1jUwSDo4DXGJ89Crgyd6W/view?usp=sharing)

## 🔬 Data Preparation

The Phase 2 preparation and baseline workflow includes:

- Organizing the images into class folders and separate training, validation, and test splits.
- Checking image readability and class labels.
- Resizing images to 224 × 224 pixels.
- Converting images to tensors and applying ImageNet normalization.
- Applying random horizontal flips and rotations to training images only.
- Keeping validation preprocessing deterministic.
- Using the validation split for model selection; the test split is not used for training or tuning.

## 🧠 Model Development

- **Phase 2 baseline:** A custom CNN trained from scratch.
- **Phase 3:** The baseline is extended through controlled experiments. The final model will be selected using validation results before the held-out test set is evaluated.

### Phase 2 Baseline Configuration

| Setting | Value |
|---|---|
| Architecture | Custom OliveCNN |
| Image size | 224 × 224 |
| Batch size | 32 |
| Optimizer | Adam |
| Learning rate | 0.001 |
| Epochs | 15 |
| Random seed | 42 |

### Phase 2 Validation Results

- **Best validation accuracy:** 86.46% (best-accuracy checkpoint at epoch 14).
- **Aculus olearius recall:** 0.44.
- **Healthy recall:** 0.96.
- **Olive peacock spot recall:** 0.89.

These are Phase 2 validation results, not final test results. The Phase 3 test evaluation will be reported separately after the final model has been selected.

## 📈 Evaluation

The project uses the following classification metrics:

- Accuracy
- Per-class precision and recall
- Confusion matrix
- Error analysis of misclassified test images

The Phase 1 proposal recorded chance-level performance of approximately 33% and an always-Healthy reference of approximately 46% on its original test split. These historical Phase 1 references are contextual baselines and are not directly comparable to Phase 2 validation results because the dataset preparation and evaluation split differ.

## 🛠️ Technologies

- Python
- PyTorch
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

## 📁 Repository Structure

```text
OleaScan/
├── Phase_1/
│   └── Phase_One_202311425.pdf
├── Phase_2/
│   ├── Phase2_202311425 (1).ipynb
│   ├── Phase2_202311425 (1).pdf
│   ├── README.md
│   ├── dataset_info.md
│   └── requirements.txt
├── Phase_3/
│   └── (in progress)
└── README.md
```

## 📄 Project Deliverables

- [Phase 1 – Proposal](Phase_1/Phase_One_202311425.pdf)
- [Phase 2 – Notebook](Phase_2/Phase2_202311425%20(1).ipynb)
- [Phase 2 – Progress Report](Phase_2/Phase2_202311425%20(1).pdf)
- [Phase 2 – Documentation](Phase_2/README.md)

## 📚 References

- baraah. [Olive Dataset – Roboflow Universe](https://universe.roboflow.com/baraah/olive-bpehy). CC BY 4.0.
- Sandler, M. et al. (2018). [MobileNetV2: Inverted Residuals and Linear Bottlenecks](https://arxiv.org/abs/1801.04381). CVPR.

---

*Developed as an academic project based on the Computer Vision course at Al-Zaytoonah University of Jordan.*
