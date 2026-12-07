# Lab 06 | Object detection and image segmentation
**ITAI 1378 · Faizan Razzaq · Houston City College**

## Problem statement
Move beyond image-level classification to locating objects and identifying their pixel boundaries.

## Approach
Run pretrained YOLO11 detection and segmentation, compare confidence thresholds, inspect object masks, prompt SAM 2 using detector bounding boxes, and visualize IoU.

## Results
The saved bus-image output identifies 5 objects (one bus and four people); the instance-segmentation example produces 6 masks. The additional Zidane image yields two people and one tie with 3 segmentation masks. These are demonstration counts, not dataset-wide accuracy metrics.

![confidence thresholds 1](results/confidence-thresholds-1.png)

![detection vs segmentation 1](results/detection-vs-segmentation-1.png)

![iou visualization 1](results/iou-visualization-1.png)

## Key findings
Confidence thresholds trade off missed detections and false alarms; bounding boxes and masks serve different needs. IoU measures spatial overlap and is not the same as model confidence.

## Technologies
Python, Ultralytics YOLO11, SAM 2, PyTorch, OpenCV, NumPy, Matplotlib.

## How to run or review
Open [Detection_and_Segmentation.ipynb](Detection_and_Segmentation.ipynb) in Colab. Install Ultralytics via the first cell and run in order; GPU recommended. Models and sample images are accessed by the notebook; no public datasets are duplicated.

## Sources and attribution
Course Lab 06; [Ultralytics](https://github.com/ultralytics/ultralytics), [bus sample](https://ultralytics.com/images/bus.jpg), [Zidane sample](https://ultralytics.com/images/zidane.jpg), [SAM 2](https://github.com/facebookresearch/sam2).
