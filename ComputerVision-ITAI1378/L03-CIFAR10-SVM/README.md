# Lab 03B | CIFAR-10 classification using SVM
**ITAI 1378 · Faizan Razzaq · Houston City College**

## Problem statement
Classify cat, dog and ship images using a classical machine-learning baseline.

## Approach
Load CIFAR-10, filter the three classes, convert to grayscale, normalize and flatten images, then fit a linear SVC. The notebook uses 15,000 training images and 3,000 test images.

## Results
**54.7% test accuracy**. Class F1: cat 0.48, dog 0.49, ship 0.67. [Classification report](results/classification-report.csv).

![Class F1](results/class-f1.png)

![classification predictions 1](results/classification-predictions-1.png)

## Key findings
Ships were easier to recognize than cats and dogs. Flattened grayscale features discard spatial/color relationships; a linear SVM is a useful baseline but has limitations.

## Technologies
Python, NumPy, TensorFlow/Keras dataset loader, scikit-learn, Matplotlib.

## How to run or review
Open [CIFAR10_SVM.ipynb](CIFAR10_SVM.ipynb) and run all cells. The public CIFAR-10 dataset is downloaded by `tensorflow.keras.datasets.cifar10.load_data()`; no dataset is bundled.

## Sources and attribution
Course L03B notebook; [CIFAR-10 dataset](https://www.cs.toronto.edu/~kriz/cifar.html); [scikit-learn SVC](https://scikit-learn.org/stable/modules/generated/sklearn.svm.SVC.html).
