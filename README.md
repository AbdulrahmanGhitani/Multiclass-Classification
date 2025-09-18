# 🐾 Wildlife Conservation: Multiclass Animal Classification

This project is part of **WorldQuant University – AI Lab: Deep Learning for Computer Vision**.  
It focuses on building and evaluating a deep learning model to classify wildlife images into multiple categories.  
The goal is to support **wildlife conservation efforts** through automated image recognition.

---

## 📌 Project Overview
- **Task:** Multiclass image classification  
- **Dataset:** Animal images stored in `data_p1/data_multiclass/`
  
- **Framework:** PyTorch & Torchvision  
- **Objective:** Train a neural network to predict the correct animal class given an input image.  
- **Evaluation:** Accuracy score and Confusion Matrix  

---

## 📊 Data Distribution

The dataset consists of **8 animal classes** with the following training sample counts:

| Class             | Training Samples |
|-------------------|------------------|
| Antelope/Duiker   | 1979 |
| Bird              | 1305 |
| Blank             | 1789 |
| Civet/Genet       | 1902 |
| Hog               | 798  |
| Leopard           | 1818 |
| Monkey/Prosimian  | 1981 |
| Rodent            | 1619 |

Below are two visualizations showing the **distribution of samples** in the training and validation sets:

<p align="center">
  <img src="https://github.com/user-attachments/assets/a4d5a873-ebac-42cf-807d-5136c4a1d8d9"  alt="Training Distribution" width="45%" />
  <img src="https://github.com/user-attachments/assets/c6d11cb2-44ff-4bc8-b2c9-060b8b6287c1" alt="Validation Distribution" width="45%" />
</p>

---

## 🛠️ Tech Stack
- **Language:** Python 3  
- **Core Libraries:**  
  - [PyTorch](https://pytorch.org/) – deep learning framework  
  - [Torchvision](https://pytorch.org/vision/stable/index.html) – dataset & image transforms  
  - [Matplotlib](https://matplotlib.org/) – visualization  
  - [Scikit-learn](https://scikit-learn.org/) – evaluation metrics  
  - [PIL](https://pillow.readthedocs.io/) – image processing  
  - [Torchinfo](https://github.com/TylerYep/torchinfo) – model summary  

---

## 📂 Repository Structure
├── multiclass-classification.ipynb # Main notebook
├── data_p1/
│ └── data_multiclass/ # Dataset (train/test images)
└── README.md # Project documentation

---

## ⚙️ Installation
1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/multiclass-classification.git
   cd multiclass-classification

---

## 📊 Results
- Confusion Matrix
<img width="629" height="549" alt="image" src="https://github.com/user-attachments/assets/d2810ee8-c94a-4684-b06b-b3664b12de17" />

---

## 📜 License
This project is licensed under the [Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International License.](https://creativecommons.org/licenses/by-nc-nd/4.0/)

---

## ✨ Acknowledgements
[WorldQuant University](https://www.wqu.edu/ai-lab-computer-vision)
