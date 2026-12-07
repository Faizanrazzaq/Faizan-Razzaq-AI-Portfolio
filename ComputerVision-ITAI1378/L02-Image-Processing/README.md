# Lab 02 | From pixels to perception
**ITAI 1378 · Faizan Razzaq · Houston City College**

## Problem statement
Investigate how computers encode and transform digital images.

## Approach
Create a synthetic test image; separate color channels, convert to grayscale, adjust brightness and contrast, convolve with filters, compare blur strengths, apply histogram equalization and geometric transformations. Experiment with a +80 brightness increase and combining Gaussian blur with Canny edges.

## Results
The saved notebook shows a 200 × 200 RGB image with 120,000 bytes of pixel data; its grayscale version uses 40,000 bytes (two-thirds less). See [all saved figures](results/) and the selected outputs below.

![grayscale 1](results/grayscale-1.png)

![blur comparison 1](results/blur-comparison-1.png)

![custom edge overlay 1](results/custom-edge-overlay-1.png)

## Key findings
Larger blur kernels smooth more strongly; grayscale reduces data volume; combining operations produces useful preprocessing pipelines.

## Technologies
Python, OpenCV, NumPy, Pillow, Matplotlib.

## How to run or review
Open [Image_Processing.ipynb](Image_Processing.ipynb) in Colab or Jupyter and run in order. The code generates its demonstration image and includes dependency installation.

## Sources and attribution
Course L02 notebook and built-in test image. Source URLs for optional images are included in the notebook.
