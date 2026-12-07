# Faizan Razzaq | Applied AI Portfolio

**Applied AI & Robotics · Houston City College (HCC) · Computer Vision & Artificial Intelligence (ITAI 1378)**

## About me

I am developing practical skills in applied artificial intelligence, with a particular interest in computer vision, machine learning and responsible AI. This portfolio documents my progression from image-processing fundamentals to model evaluation and the collaborative PlateVision license-plate detection and OCR proof of concept. I value clear documentation, measurable results, and human verification of AI outputs.

## Technical skills

| Area | Technologies and methods |
|---|---|
| Programming and workflow | Python, Git, GitHub, GitHub Desktop, Jupyter, Google Colab |
| Image processing | OpenCV, NumPy, Pillow, convolution, color conversion, filters and transforms |
| Classical machine learning | scikit-learn, SVM, CIFAR-10, precision, recall and F1 |
| Deep learning | PyTorch, torchvision, fully connected networks, CNNs, SGD, Adam |
| Detection and segmentation | Ultralytics YOLO11/YOLOv8, SAM 2, bounding boxes, instance masks and IoU |
| Vision-language models | Hugging Face Transformers, SmolVLM, visual Q&A, prompt robustness, hallucination testing |
| Applied AI | OCR, EasyOCR, evaluation, risk analysis, documentation and collaborative development |

## Featured projects

### PlateVision — team final build
[Project overview](ComputerVision-ITAI1378/Final-PlateVision/README.md) · [Original team GitHub repository](https://github.com/malekoman14-ship-it/PlateVision-Final-Build)

A proof of concept for detecting license plates and extracting candidate text from authorized images and video. Team-reported detector mAP50 was 96.8%; exact-match OCR accuracy was not measured.

![PlateVision detector metrics](ComputerVision-ITAI1378/Final-PlateVision/results/reported-metrics.png)

### CNN image classification
[Project overview](ComputerVision-ITAI1378/L05-CNN-Chihuahua-Muffin/README.md) · [Notebook reconstructed from original export](ComputerVision-ITAI1378/L05-CNN-Chihuahua-Muffin/CNN_Classifier_Reconstructed.ipynb)

Convolutional neural network to recognize Chihuahuas and muffins, with 96.67% recorded in the separate validation evaluation. Small dataset; results should not be extrapolated.

![CNN training history](ComputerVision-ITAI1378/L05-CNN-Chihuahua-Muffin/results/accuracy-by-epoch.png)

### Object detection and segmentation
[Project overview](ComputerVision-ITAI1378/L06-Object-Detection-Segmentation/README.md) · [Original notebook](ComputerVision-ITAI1378/L06-Object-Detection-Segmentation/Detection_and_Segmentation.ipynb)

Pretrained YOLO11 and SAM 2 demonstrate detection boxes, pixel-level masks, confidence thresholds, and IoU.

## Course: Computer Vision & Artificial Intelligence (ITAI 1378)

[Course overview and evidence guide](ComputerVision-ITAI1378/README.md)

| Milestone | Project | Highlight |
|---|---|---|
| A01 | [GitHub & Jupyter exploration](ComputerVision-ITAI1378/A01-GitHub-Jupyter/README.md) | Repository workflow and first notebook |
| L01 | [Autonomous vehicle perception](ComputerVision-ITAI1378/L01-Autonomous-Vehicle-Perception/README.md) | Research into sensing, safety, sensor fusion |
| A02 | [Image segmentation / edge detection](ComputerVision-ITAI1378/A02-Image-Segmentation-Edge-Detection/README.md) | Team presentation and individual reflection |
| L02 | [Image processing](ComputerVision-ITAI1378/L02-Image-Processing/README.md) | OpenCV, filters, transformations and RGB |
| L03B | [CIFAR-10 classification with SVM](ComputerVision-ITAI1378/L03-CIFAR10-SVM/README.md) | 54.7% test accuracy (three classes) |
| L04 | [Chihuahua vs muffin: neural network](ComputerVision-ITAI1378/L04-Neural-Network-Chihuahua-Muffin/README.md) | 83.33% final validation accuracy |
| L05 | [Chihuahua vs muffin: CNN](ComputerVision-ITAI1378/L05-CNN-Chihuahua-Muffin/README.md) | 96.67% separate validation evaluation |
| Midterm | [PlateVision blueprint](ComputerVision-ITAI1378/Midterm-PlateVision-Blueprint/README.md) | Team design, targets and feasibility |
| L06 | [Object detection & segmentation](ComputerVision-ITAI1378/L06-Object-Detection-Segmentation/README.md) | YOLO11 and SAM 2 |
| L08 | [Vision transformers & VLMs](ComputerVision-ITAI1378/L08-Vision-Transformers-VLM/README.md) | SmolVLM and reliability testing |
| Final | [PlateVision final build](ComputerVision-ITAI1378/Final-PlateVision/README.md) | YOLOv8, OCR and 96.8% reported mAP50 |

## Reflection and next steps

My course work shows how the choice of image representation affects model performance, why validation must accompany training, and how detection differs from segmentation. PlateVision connected these techniques to a realistic problem and reinforced the need to report what the system actually measures rather than claiming unsupported accuracy. Future goals include more robust data collection, independent benchmark evaluation, reliable OCR and responsible deployment.

## Contact

- GitHub: [Faizanrazzaq](https://github.com/Faizanrazzaq)
- Email: W218490698@student.hccs.edu

## Attribution

This portfolio contains my course work, with course templates and original workshop sources credited within notebooks and each project README. PlateVision and the A02 presentation are team work; linked original repositories and slide excerpts retain their team attribution. Portfolio organization, summaries, result extraction and chart preparation were AI-assisted based on existing materials; no new training results are claimed.
