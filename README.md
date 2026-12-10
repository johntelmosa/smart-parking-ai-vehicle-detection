# AI-Based Vehicle Detection and Counting in Parking Facility Images Using YOLOv8

## Project Overview

This project is an AI-based vehicle detection and counting system that analyzes uploaded parking facility images using the YOLOv8m object detection model.

The system detects visible cars, buses, and trucks, counts the detected vehicles, and displays their locations through bounding boxes. It also provides a Region of Interest (ROI) feature that allows users to select a specific area of an image for analysis.

The application uses Gradio to provide a simple web-based interface where users can upload images and view the detection results.

## Objectives

- Detect visible vehicles in parking facility images.
- Count detected cars, buses, and trucks.
- Allow users to select a specific image region using ROI.
- Display vehicle bounding boxes and confidence scores.
- Provide an easy-to-use interface for image analysis.

## Technologies Used

- **Python** – Main programming language.
- **YOLOv8m** – Pretrained deep learning object detection model.
- **Ultralytics** – YOLO model implementation.
- **Gradio** – Web-based application interface.
- **Google Colab** – Development and execution environment.
- **OpenCV and Pillow** – Image processing and visualization.
- **NumPy** – Numerical and image array operations.

## Vehicle Classes

The system detects the following vehicle categories using the COCO-pretrained YOLOv8m model:

| Vehicle | COCO Class ID |
|---|---|
| Car | 2 |
| Bus | 5 |
| Truck | 7 |

## Application Features

1. Image Upload – Upload a parking facility image for analysis.
2. Vehicle Detection – Detect visible cars, buses, and trucks.
3. Vehicle Counting – Count detections that meet the operational confidence threshold.
4. Region of Interest (ROI) – Limit analysis to a selected image region.
5. Bounding Box Visualization – Display detected vehicles with confidence scores.
6. Detection Summary – Display the number of counted detections and detections requiring manual review.

## Confidence Thresholds

- **0.25 inference threshold:** Minimum confidence for displaying candidate detections.
- **0.50 counting threshold:** Detections with confidence of at least 0.50 are counted automatically.
- Detections between 0.25 and below 0.50 are displayed for manual review.

These thresholds represent the application's current configuration and do not guarantee perfect detection.

## Repository Structure

```text
smart-parking-ai-vehicle-detection/
│
├── README.md
├── requirements.txt
│
├── application/
│   └── Smart_Parking_Final_Application.ipynb
│
└── research/
    └── Smart_Parking_Research_and_Evaluation.ipynb
```

## How to Run

1. Open the application notebook in Google Colab.
2. Connect to a Google Colab runtime.
3. Run the notebook cells in order.
4. Allow the required libraries and YOLOv8m model to load.
5. Launch the Gradio application.
6. Upload a parking facility image.
7. Select an ROI if necessary.
8. View the vehicle detection results and counting summary.

## Dataset and Model

The project uses a public Parking Study (Garage) dataset from Roboflow Universe for evaluation.

Dataset: https://universe.roboflow.com/traffic-data-j2xav/parking-study-garage/dataset/1

The detection model is YOLOv8m pretrained on the COCO dataset. The project evaluates its ability to detect visible vehicles in parking facility images.

## Limitations

- The system analyzes uploaded images rather than live CCTV streams.
- It detects visible vehicles only.
- It does not directly identify occupied or available parking spaces.
- Partially hidden, distant, or cropped vehicles may be difficult to detect.
- Detection results depend on image quality, viewing angle, and lighting conditions.

## Project Disclaimer

This project is an academic AI application developed for educational and experimental purposes. Its vehicle counts represent visible model detections and should not be interpreted as verified parking-space occupancy.

## Author

**John Vincent Telmosa**

Bachelor of Science in Information Technology  
BSIT-3A

## License and Attribution

The dataset is subject to its original license and attribution requirements. Refer to the dataset provider for its licensing details. The YOLOv8 model is provided by Ultralytics and is subject to its applicable licensing terms.
