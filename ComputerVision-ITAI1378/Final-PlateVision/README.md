# Final | PlateVision — license plate detection and OCR
**ITAI 1378 · Faizan Razzaq · Houston City College**

## Problem statement
Help human reviewers locate and read vehicle license plates in permitted security-camera images and video.

## Approach
Team proof of concept: YOLOv8 detects plate candidates; OpenCV crops and enlarges them; EasyOCR extracts candidate text; outputs include annotated images, sampled video and a CSV with confidence scores/timestamps. The final scope deferred vehicle tracking and best-frame selection from the midterm blueprint.

## Results
The public [final repository](https://github.com/malekoman14-ship-it/PlateVision-Final-Build) reports detector mAP50 **96.8%**, precision **98.8%**, recall **94.0%**, and mAP50–95 **68.7%**. Training notebook has no saved execution outputs; the team reports the metrics in its committed CSV and they have not been independently reproduced.

![Reported detector metrics](results/reported-metrics.png)

| OCR demo | Nonempty candidates | Extraction rate |
|---|---:|---:|
| 10 images | 10 / 12 | 83.33% |
| Video (90 sampled timestamps) | 114 / 117 | 97.44% |

**Extraction is not exact-match OCR accuracy.** 26 video readings are TEXAS rather than a registration number; repeated frames are not unique vehicles. Exact-match accuracy and usable vehicle frame rate were not measured. [Reported detector metrics](results/reported-detector-metrics.csv) · [OCR extraction summary](results/reported-ocr-extraction.csv).

## Key findings
The detector exceeded the 70% blueprint mAP50 target in reported results, but OCR requires independent ground-truth labels. Image blur, small plates and incomplete OCR remain limitations. The system is an evidence-assistance tool, not a verified identification system; use only authorized footage and maintain human review.

## Technologies
Python, YOLOv8, OpenCV, EasyOCR, PyTorch, Google Colab.

## How to run or review
1. Open the [actual final demo notebook](https://github.com/malekoman14-ship-it/PlateVision-Final-Build/blob/main/notebooks/PlateVision_Final_Demo_1-2.ipynb) or [Colab version](https://colab.research.google.com/github/malekoman14-ship-it/PlateVision-Final-Build/blob/main/notebooks/PlateVision_Final_Demo_1-2.ipynb).
2. Obtain the trained weights and permitted sample images/video from the [team repository](https://github.com/malekoman14-ship-it/PlateVision-Final-Build). Select GPU if available, execute sections 1–4 and upload inputs when prompted. Run section 5 for video and sections 6–7 for summaries/export.
3. [Training notebook](https://github.com/malekoman14-ship-it/PlateVision-Final-Build/blob/main/notebooks/Training_and_Evaluation.ipynb) and [dependencies](https://github.com/malekoman14-ship-it/PlateVision-Final-Build/blob/main/requirements.txt) are available in the original team repository. [Original project results](https://github.com/malekoman14-ship-it/PlateVision-Final-Build/tree/main/results).

## Sources and attribution
Team: Oman Malek, Camila Ferreira, Rida Kashan, Kim Nguyen and Faizan Razzaq. The repository is maintained by the team; project notebooks, outputs, and files remain in their original locations rather than reuploading teammates’ code, model weights or identifiable footage. The [dataset](https://www.kaggle.com/datasets/barkataliarbab/license-plate-detection-dataset-10125-images) contains 10,125 images; team-reported split 7,057 training, 2,048 validation, 1,020 test.
