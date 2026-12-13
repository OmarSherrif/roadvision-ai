# RoadVision AI

An end-to-end computer vision pipeline for pothole
detection and instance segmentation using YOLO11
and SAM 2.

## Project Overview

RoadVision AI combines a fine-tuned object detection
model with a pretrained segmentation model to detect
potholes, identify their boundaries, and estimate
road damage coverage within images.

This project was developed as part of the NTI
Computer Vision training program.

## Features

- Custom YOLO11n training
- COCO to YOLO annotation conversion
- Exploratory data analysis
- SAM 2 point and bounding box prompting
- Automated YOLO and SAM 2 integration
- Pixel-level and instance-level evaluation
- Damage coverage estimation
- Model failure analysis

## Pipeline

Input Image → YOLO Detection → Bounding Boxes
→ SAM 2 Segmentation → Damage Analysis

## Technologies

- Python
- PyTorch
- Ultralytics YOLO11
- SAM 2
- OpenCV
- NumPy
- Matplotlib
- Roboflow
- Google Colab

## Dataset

The project uses the Pothole Segmentation dataset,
version 1, published by FARADOX on Roboflow Universe.

Dataset:
https://universe.roboflow.com/faradox/pothole-segmentation-only

Dataset license: CC BY 4.0

Original COCO annotations were converted into YOLO
detection labels while preserving segmentation
annotations for evaluation.

## Visual Results

### YOLO Training

![Training Results](results/results.png)

### Object Detection

![YOLO Predictions](results/sample_predictions.png)

### SAM 2 Segmentation

![SAM Comparison](results/sam_prompt_comparison.png)

### Integrated Pipeline

![RoadVision Predictions](results/roadvision_predictions.png)

### Pipeline Performance

![Evaluation Metrics](results/pipeline_metrics.png)

## Evaluation

Detailed evaluation metrics are available in:

- results/yolo_metrics.json
- results/pipeline_metrics.json
- results/pipeline_evaluation.csv

## Getting Started

1. Clone this repository.
2. Open notebooks/RoadVision_AI.ipynb in Google Colab.
3. Enable a GPU runtime.
4. Configure ROBOFLOW_API_KEY in Colab Secrets.
5. Execute the notebook cells in order.

## Limitations

- Performance depends on image quality and lighting.
- Segmentation depends on YOLO detection accuracy.
- Image damage coverage does not represent physical
  pothole dimensions or depth.
- External dataset validation has not been performed.

## Author

Omar Sherif Fouad
