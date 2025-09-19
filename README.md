# WaterSegNet

Deep learning-based water body segmentation using multispectral and optical satellite data.  
This project implements preprocessing, visualization, and model training to accurately detect and segment water regions, supporting applications in **environmental monitoring, flood management, and water resource tracking**.

---

## Project Overview
The goal of this project is to develop a robust solution for **water segmentation** using multispectral and optical input data.  
Key aspects include:
- Preserving spatial integrity of satellite images.  
- Normalizing data across multiple channels.  
- Training a **U-Net architecture** for pixel-level classification.  
- Evaluating performance with metrics like **IoU, Precision, Recall, and F1-score**.  

Each dataset sample includes:
- **12-channel multispectral image** (128 × 128 pixels).  
- **Binary mask** (water = 1, non-water = 0).  

---


## 🧠 Model Architecture
We use **U-Net**, a popular deep learning model for image segmentation.  
- **Encoder (downsampling)**: extracts spatial features.  
- **Decoder (upsampling)**: reconstructs segmentation masks.  
- **Skip connections**: preserve fine details by connecting encoder and decoder layers.  

---

## 📊 Results
The model is evaluated on water segmentation performance using:
- Intersection over Union (IoU) :
  - train : 0.825
  - val : 0.75
- Accuracy :
  - train : 0.955
  - val :0.935
- <img width="875" height="590" alt="45d95c3f-4f8d-4036-843c-1485014cdb6e" src="https://github.com/user-attachments/assets/4f5e6157-d218-40c9-aa3e-4aab5d4bac6b" />
