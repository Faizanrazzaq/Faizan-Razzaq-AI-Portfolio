# Lab 08 | Vision transformers and vision-language models
**ITAI 1378 · Faizan Razzaq · Houston City College**

## Problem statement
Explore how a vision-language model interprets images and whether its answers are reliable enough for workplace use.

## Approach
Visualize ViT-style patch grids (64 patches at 48 pixels vs 16 at 96 pixels for a 384×384 image); use SmolVLM-500M-Instruct for visual Q&A, alt text, chart reading, false-premise prompts and a retail reliability audit.

## Results
The saved model answered **2 of 3** chart questions correctly: June was highest, March was 140 units, but it incorrectly said sales went up from April (180) to May (165). This corrects the original reflection’s claim of three correct answers. Its false-premise responses usually rejected nonexistent objects, but it accepted a nonexistent June sales drop. Retail prompt answers were inconsistent (Orange; White; The product is a cat). [Chart-reading audit](results/chart-reading-audit.csv).

![vit 48px patches 1](results/vit-48px-patches-1.png)

![ground truth sales chart 1](results/ground-truth-sales-chart-1.png)

## Key findings
Prompt phrasing and false premises affect output reliability. Ground-truth verification, constrained output formats, and human review are essential before high-impact deployment.

## Technologies
Python, PyTorch, Hugging Face Transformers, SmolVLM, Pillow, Matplotlib; Tesla T4 shown in saved output.

## How to run or review
Open [Vision_Transformers_and_VLMs.ipynb](Vision_Transformers_and_VLMs.ipynb) in Colab with GPU if available. Before the custom patch cell upload your own permitted image named `images.jfif` to /content (original uploaded input is not provided); later tasks use this same image. The sample cat image is downloaded by the notebook. Saved results are preserved; reruns with another image may differ.

## Sources and attribution
Course Lab 08; [SmolVLM-500M-Instruct](https://huggingface.co/HuggingFaceTB/SmolVLM-500M-Instruct); notebook sample image from Hugging Face documentation. The original notebook is retained; the README documents observed discrepancies.
