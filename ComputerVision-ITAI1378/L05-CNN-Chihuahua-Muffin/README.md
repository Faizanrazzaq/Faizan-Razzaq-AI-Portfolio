# Lab 05 | Chihuahua vs. muffin CNN
**ITAI 1378 · Faizan Razzaq · Houston City College**

## Problem statement
Improve image classification by learning spatial features rather than only flattened pixel values.

## Approach
Train a three-block convolutional network (32, 64, 128 channels), ReLU, max pooling and dense layers with dropout. Use the same 120 training and 30 validation images as Lab 04, with Adam at learning rate 0.001 and a 15-epoch run.

## Results
Saved training log shows **96.67% validation accuracy at epoch 10** and **100% at epoch 15**. A separate evaluation cell reports **96.67% validation accuracy**. These are distinct records, not a guaranteed test-set score. [Training log](results/cnn-training-history.csv); [original HTML](Original_CNN_Export.html); [reflection](Reflective_Journal.pdf).

![CNN accuracy history](results/accuracy-by-epoch.png)

![evaluation output 26 1](results/evaluation-output-26-1.png)

## Key findings
Convolution preserves spatial structure and learns useful patterns. Small validation sets can lead to high, variable accuracy; the results should not be generalized without more independent examples.

## Technologies
Python, PyTorch, torchvision, NumPy, Matplotlib, tqdm.

## How to run or review
Open [reconstructed notebook](CNN_Classifier_Reconstructed.ipynb) in Colab and run the clone and setup cells with the workshop dataset. **This is reconstructed from the provided HTML, not the original notebook.** Replace it with the original .ipynb if available; the stored results have not been rerun.

## Sources and attribution
[Original workshop and dataset](https://github.com/patitimoner/workshop-chihuahua-vs-muffin); original course notebook export and L05 reflection. Original workshop credits are retained.
