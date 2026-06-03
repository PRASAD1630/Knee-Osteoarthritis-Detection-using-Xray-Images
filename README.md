# Knee Osteoarthritis Detection using X-ray Images

## Overview

This project presents an AI-powered deep learning framework for detecting and classifying Knee Osteoarthritis severity from X-ray images using the Kellgren-Lawrence (KL) grading system.

The proposed architecture combines:

- EfficientNetV2
- Feature Pyramid Network (FPN)
- Dual Attention Mechanism
- Grad-CAM Explainability
- Streamlit-based User Interface

## Features

- Automatic OA Detection
- KL Grade Classification (0–4)
- Explainable AI using Grad-CAM
- Real-Time Prediction Interface
- Clinical Decision Support

## Dataset

Sources:
- Osteoarthritis Initiative (OAI)
- MOST Dataset

Dataset Statistics:

- Total Images: ~9,786
- Train: 5,778
- Validation: 826
- Test: 1,656

## Preprocessing

- CLAHE Enhancement
- Image Resizing (224×224)
- Normalization
- Data Augmentation

## Model Architecture

EfficientNetV2 + FPN + Dual Attention

Workflow:

X-ray Image → Preprocessing → Feature Extraction → Classification → Grad-CAM → Prediction

## Performance

| Metric | Value |
|----------|----------|
| Accuracy | 92.95% |
| Precision | 91.80% |
| Recall | 92.10% |
| F1 Score | 91.95% |

## Results

- Accurate KL Grade Classification
- Explainable Heatmaps
- Real-Time UI

## Technologies Used

- Python
- TensorFlow
- OpenCV
- Streamlit
- NumPy
- Matplotlib
- Scikit-Learn

## Future Scope

- Vision Transformers (ViT)
- Mobile Deployment
- Clinical Validation
- Multi-modal Learning

## Authors

- Prasad
- Swathi
- Poshanna
