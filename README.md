# Aerial Object Detection Using YOLO11n and the VisDrone Dataset

## Project Overview

This project develops and evaluates a deep learning-based object detection system for aerial images using the VisDrone2019-DET dataset.

The project implements an end-to-end pipeline covering dataset preparation, annotation conversion, model training, validation, performance comparison and image inference.

The YOLO11n architecture was used to investigate baseline detection performance, extended training and a higher-resolution training configuration.

## Objectives

- Prepare the VisDrone dataset for YOLO object detection.
- Implement a YOLO11n-based object detection model.
- Evaluate baseline and improved training configurations.
- Compare model performance using precision, recall, mAP\@50 and mAP\@50–95.
- Demonstrate object detection through image inference.

## Repository Structure

- `VisDrone_Training.ipynb` – Main implementation notebook.
- `requirements.txt` – Python dependencies.
- `report/` – Final project report.
- `outputs/experiments/` – Model checkpoints, training histories and diagnostic plots.
- `outputs/comparisons/` – Combined experiment results and comparison graphs.
- `outputs/inference/` – Example detection output.

## Dataset

The project uses the VisDrone2019-DET dataset.

Dataset source: [https://github.com/VisDrone/VisDrone-Dataset](https://github.com/VisDrone/VisDrone-Dataset)

The original dataset archives and complete converted image dataset are not included in this repository. They must be downloaded separately and prepared according to the notebook instructions.

## Model Experiments

| Experiment        | Architecture | Input resolution |             Training |
| ----------------- | ------------ | ---------------: | -------------------: |
| Baseline          | YOLO11n      |        640 × 640 |            20 epochs |
| Extended          | YOLO11n      |        640 × 640 | 30 additional epochs |
| Higher resolution | YOLO11n      |        960 × 960 |            50 epochs |

The higher-resolution experiment was initialised using the best checkpoint from the extended 640-pixel experiment.

## Evaluation Results

| Metric     | Baseline 640px | Extended 640px |  960px |
| ---------- | -------------: | -------------: | -----: |
| Precision  |         0.4054 |         0.4231 | 0.5224 |
| Recall     |         0.2998 |         0.3183 | 0.4105 |
| mAP\@50    |         0.2713 |         0.2917 | 0.4054 |
| mAP\@50–95 |         0.1520 |         0.1657 | 0.2427 |

These are the recorded validation results for the selected best checkpoints.

## Environment

The implementation was developed using Python and Google Colab. Refer to `requirements.txt` for the listed dependencies.

## Running the Project

1. Download or open the Jupyter notebook in Google Colab.
2. Install the dependencies from `requirements.txt`.
3. Download the VisDrone training and validation datasets.
4. Mount Google Drive and configure the dataset paths.
5. Run the preprocessing and annotation conversion steps.
6. Load the trained checkpoint and execute image inference.

For inference, the selected model checkpoint is available under:

`outputs/experiments/resolution_960/best.pt`

## Limitations

The model's detection performance varies across object categories. Small objects, dense scenes and less frequently represented categories remain challenging. The project demonstrates image-based inference in Google Colab and does not include a standalone deployed application.
