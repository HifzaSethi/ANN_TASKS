## Waste Classification using Transfer Learning

Project Title

Comparative Analysis of Transfer Learning and Fine-Tuning using MobileNetV2, ResNet50, and EfficientNetB0 for Waste Classification

## Overview

This project applies transfer learning and fine-tuning using three pretrained CNN models to classify waste into:

Recyclable (R)
Organic (O)

The goal is to compare performance, stability, and effectiveness of different architectures.

Dataset

Source: Waste Classification Dataset
Classes: Organic (O), Recyclable (R)
Structure:

# TRAIN/

O/
R/

# TEST/

O/
R/

~22,500 training images

Methodology

1.  Transfer Learning (Feature Extraction)
    Pretrained ImageNet models
    Backbone frozen
    Custom classifier:
    GlobalAveragePooling
    Dense(128)
    Output layer
    Trained for 5 epochs

2.  Fine-Tuning
    Last layers unfrozen:
    MobileNetV2 → last 30 layers
    ResNet50 → last 50 layers
    EfficientNetB0 → selective unfreezing
    Reduced learning rate: 1e-5
    Trained for 3 additional epochs

Results Summary
Model Before FT After FT Performance
MobileNetV2 ~91% ~90% Stable
ResNet50 ~78% ~80.7% Improved
EfficientNetB0 ~91% Unstable Sensitive

Key Findings
Transfer learning provides strong baseline performance
Fine-tuning improves deeper models (ResNet50)
MobileNetV2 is fast and stable but slightly overfits
EfficientNetB0 is powerful but sensitive to hyperparameters

Conclusion
Best overall model: ResNet50 (after fine-tuning)
Most stable: MobileNetV2
Most sensitive: EfficientNetB0

Fine-tuning improves performance, but must be applied carefully depending on model architecture.
