# Midterm | PlateVision blueprint
**ITAI 1378 · Faizan Razzaq · Houston City College**

## Problem statement
Security-camera footage can contain valuable license-plate evidence, but finding readable frames manually is time-consuming.

## Approach
Team Pixel Explorers planned a pipeline including vehicle detection, tracking, plate detection, best-frame selection, enhancement, OCR and evidence reporting. Initial demo scope: video to plate bounding boxes.

## Results
This milestone is a **design blueprint**, not an evaluated implementation. The [team repository](https://github.com/teachercamila1997-bit/PlateVision-Midterm-Blueprint) documents the technical plan, datasets, success metrics and fallback strategies. Blueprint targets: detector mAP@50 ≥70%, OCR accuracy ≥70% on readable plates, and usable plate frame rate ≥80%. Targets are not achieved results.

## Key findings
Early scoping, measurable goals, data availability, risk analysis and human verification are important. Low-resolution or blurred plates should be flagged instead of inventing text.

## Technologies
Planned: YOLOv8, ByteTrack, OpenCV, EasyOCR, Python, PyTorch, Google Colab.

## How to run or review
Review the [original blueprint](https://github.com/teachercamila1997-bit/PlateVision-Midterm-Blueprint) and its documentation. There is no runnable notebook in this planning-stage repository; see the final project for code.

## Sources and attribution
Team members credited in the public midterm repository: Camila Ferreira da Silva, Kim Nguyen, Faizan Razzaq, Rida Kashan and Oman Malek. I am a team member; the work is collaborative. Primary proposed dataset: UFPR-ALPR; backup: [Kaggle License Plate Detection Dataset](https://www.kaggle.com/datasets/barkataliarbab/license-plate-detection-dataset-10125-images). No dataset redistributed.
