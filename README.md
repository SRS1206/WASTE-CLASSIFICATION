# Waste Image Classification – Kaggle Deep Learning Project

### Author: Sonam Rinjin Sherpa

This project uses Convolutional Neural Networks (CNNs) to classify images of waste materials into nine categories from the **RealWaste dataset**.  
The goal is to help automate waste sorting using image recognition techniques.

---

##  Dataset
- **Name:** RealWaste (by joebeachcapital on Kaggle)
- **Classes:** 9 waste types (Glass, Paper, Plastic, Metal, etc.)
- **Preprocessing:** Resized from 524×524 → 128×128, normalized (1./255)
- **Split:** 70% Train / 20% Validation / 10% Test

---

##  Models
Three CNN models were trained:
| Model | Description | Validation Accuracy |
|--------|--------------|--------------------|
| Model 1 | Basic CNN | 57% |
| Model 2 | + Dropout for regularization | 60% |
| Model 3 | + Light Augmentation, faster runtime | 55% |

The second model performed the best overall, showing a good balance between learning and overfitting.

---

##  Results & Visualizations
- Accuracy and loss curves show stable training.
- Confusion matrix used to check per-class performance.
- Visualization of 9 random predictions with true labels.

---

##  Technologies Used
- Python  
- TensorFlow / Keras  
- NumPy, Matplotlib, Seaborn  
- Google Colab  
- Kaggle API  

---

##  Future Improvements
- Increase image size (128×128 → 160×160)
- Add Batch Normalization and fine-tuned augmentation
- Use Transfer Learning (e.g., MobileNetV2 or EfficientNetB0)

---

