# ConvNeXt vs CNN: Comparative Study on CIFAR-100 and Food-101

This repository contains an experimental comparison between classic CNN architecture and a modern ConvNeXt architecture.  
The goal is to evaluate how well each approach performs when trained **from scratch**, without pretrained weights, on two different image classification datasets:
- CIFAR-100 (64×64 resized images)
- Food-101 (160→128 resized images)

The project includes full model implementations, training procedures, evaluation metrics, and visualizations.

---

## 1. Overview

The experiment compares three models on CIFAR-100 and two models on Food-101:

### **CIFAR-100**
- Small CNN (~0.5M parameters)
- Larger CNN (~1.5M parameters)
- ConvNeXt-Small (reduced variant)

### **Food-101**
- Larger CNN (~1.5M parameters)
- ConvNeXt-Small (stronger variant)

ConvNeXt is implemented manually from scratch, including:
- Depthwise convolutions  
- LayerNorm in channels-last format  
- MLP expansion layers  
- LayerScale  
- Stochastic Depth (DropPath)  
- Hierarchical stages with downsampling  


---

## 2. Datasets

### **CIFAR-100**
- 60,000 images, originally 32×32
- Resized to 64×64 to support larger kernels in ConvNeXt
- Balanced dataset with 100 classes

### **Food-101**
- 101,000 images across 101 classes
- Real-world images with high visual complexity
- Resized to 160×160 then cropped to 128×128

---

## 3. Training Details

- Optimizer: **AdamW**  
- Scheduler: **CosineAnnealingLR**  
- Loss:  
  - Training: CrossEntropy with label smoothing  
  - Validation: Standard CrossEntropy  
- Augmentations: RandomCrop, HorizontalFlip, ColorJitter, RandomErasing  
- Batch Sizes:  
  - CIFAR-100: 64  
  - Food-101: 512  
- Regularization: Dropout (CNN), DropPath (ConvNeXt), Weight Decay

---

## 4. Results Summary

### **CIFAR-100**
- The larger CNN achieves the highest validation accuracy.
- ConvNeXt trains successfully but exhibits stronger overfitting when trained from scratch.

### **Food-101**
- The larger CNN again outperforms ConvNeXt when both are trained from scratch.
- ConvNeXt shows stable training but limited generalization without pretrained weights.

### **Key Insight**
ConvNeXt architectures reach full potential **only when pretrained on large datasets** (e.g., ImageNet).  
Without pretraining, CNN models generalize better on small and medium-sized datasets.

---

## 5. Conclusion

This study demonstrates the difference between classic CNN inductive biases and modern ConvNeXt designs.  
While CNNs learn effectively from limited data, ConvNeXt models require larger datasets or pretrained backbones to outperform them.  
Future work may include evaluating pretrained ConvNeXt variants and extending the comparison to additional transformer-based models such as Swin Transformer or ViT.
