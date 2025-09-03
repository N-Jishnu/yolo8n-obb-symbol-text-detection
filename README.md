# YOLOv8n-OBB Symbol & Text Detection

*Detect oriented symbols and text using YOLOv8 with Oriented Bounding Boxes (OBB)*

---

##  Overview

This project uses the **YOLOv8n-OBB** model from Ultralytics to detect and classify symbols and text, particularly useful for scenarios involving rotated or angled text (e.g., documents, diagrams, aerial imagery).

---

##  Features

- Uses **oriented bounding boxes (OBB)** for improved localization of rotated text and symbols.
- Built using the lightweight **`yolov8n-obb.pt`** model.
- Customizable dataset with training, validation, and prediction pipelines.
- Optional exclusion of certain classes (e.g., ignoring `degree` symbols) during validation and inference.

---

##  Getting Started

### Prerequisites
- Python 3.8+
- Install dependencies:
  ```bash
  pip install ultralytics

## Repository Structure:
├── dataset/
│   ├── train/images/
│   ├── valid/images/
│   └── data.yaml
├── train.py
├── predict.py
└── README.md


## References

Ultralytics YOLOv8 OBB Documentation
Roboflow guide to train YOLOv8 OBB
