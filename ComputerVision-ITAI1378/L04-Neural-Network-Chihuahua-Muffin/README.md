# Lab 04 | Chihuahua vs. muffin neural network
**ITAI 1378 · Faizan Razzaq · Houston City College**

## Problem statement
Distinguish two visually challenging classes using a fully connected neural network.

## Approach
Resize RGB images to 224 × 224, normalize pixels, create PyTorch datasets/data loaders, train MySkynet with CrossEntropyLoss and SGD, then visualize predictions. Dataset: 120 training and 30 validation images.

## Results
Saved 10-epoch run: final training accuracy **98.33%**, final validation accuracy **83.33%**; best recorded validation accuracy **90%**. [Training history](results/training-history.csv) and [reflection](Reflective_Journal.pdf).

![Accuracy history](results/accuracy-by-epoch.png)

![validation predictions 1](results/validation-predictions-1.png)

## Key findings
Validation accuracy fell despite improving training accuracy, suggesting overfitting. More epochs do not automatically improve generalization.

## Technologies
Python, PyTorch, torchvision, Pillow, Matplotlib, tqdm.

## How to run or review
Open [Chihuahua_Muffin_Neural_Network.ipynb](Chihuahua_Muffin_Neural_Network.ipynb) in a fresh Colab session. Run the clone cell to obtain the workshop dataset, then the remaining cells. The notebook uses a workshop dataset; images are not duplicated here.

## Sources and attribution
[Original workshop and dataset](https://github.com/patitimoner/workshop-chihuahua-vs-muffin); notebook credits DeepSense.ai and tutorial authors Jing Zhao, Dylan Wang, Jason Do, Jason Jiang and Andrew Jong; course L04 reflection.
