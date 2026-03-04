# Real-Time Weapon Detection

This project implements a real-time weapon detection system that identifies **weapons** in a live webcam feed. It is built on top of **YOLOv8** (You Only Look Once v8) and **OpenCV**, with a custom-trained model on a labeled weapon detection dataset.

Developed as part of a Summer Internship Project (SIP).

---

## What it does

- Detects weapons in real time through a webcam
- Lets you train your own YOLOv8 model on a custom labeled dataset
- Supports switching between the pretrained YOLOv8 model and your own custom-trained weights
- Displays live bounding boxes with class labels and confidence scores

---

## Project Structure

```
├── Weapon Detection.ipynb     # Main notebook with all training & detection code
├── training_results/          # Output from the custom model training run
│   ├── weights/               # Saved model weights (best.pt, last.pt)
│   ├── args.yaml              # Training configuration used
│   ├── results.csv            # Per-epoch metrics (loss, mAP, precision, recall)
│   ├── results.png            # Training curves plot
│   ├── confusion_matrix.png   # Confusion matrix
│   ├── confusion_matrix_normalized.png
│   ├── F1_curve.png           # F1 score vs confidence
│   ├── P_curve.png            # Precision curve
│   ├── R_curve.png            # Recall curve
│   ├── PR_curve.png           # Precision-Recall curve
│   ├── labels.jpg             # Label distribution
│   ├── labels_correlogram.jpg
│   ├── train_batch*.jpg       # Sample training batches
│   └── val_batch*.jpg         # Sample validation batches with predictions
├── requirements.txt           # Python dependencies
├── .gitignore
└── README.md
```

---

## Getting Started

### 1. Clone the repo
```bash
git clone <your-repo-url>
cd <repo-folder>
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Open the notebook
```bash
jupyter notebook "Weapon Detection.ipynb"
```

Then run all cells. A menu will appear with the following options:

```
1. Train new model (requires dataset)
2. Run detection with pretrained model
3. Run detection with custom trained model
4. Exit
```

---

## Usage Guide

### Option 1 — Train on your own dataset
- Get a labeled dataset in YOLO format (recommended: [Roboflow](https://roboflow.com))
- It will come with a `data.yaml` file
- Enter the path to that `data.yaml` when prompted
- Trained weights will be saved under `runs/detect/my_model/weights/`

### Option 2 — Run with pretrained model
- Uses `yolov8n.pt`, which is auto-downloaded on first run
- Detects 80 general classes (person, car, backpack, etc.)
- Good for quick testing — no dataset needed

### Option 3 — Run with your custom trained model
- Enter the path to your `.pt` file, e.g. `training_results/weights/best.pt`
- Detects only the classes your model was trained on

> Press **`q`** at any time to quit the detection window.

---

## Training Configuration (used in this project)

| Parameter | Value |
|-----------|-------|
| Base model | YOLOv8n |
| Epochs | 30 |
| Image size | 640×640 |
| Batch size | 16 |
| Dataset | Weapon Detection v16 (Roboflow) |
| Train/Val split | 80% / 20% |

---

## Dataset Format (`data.yaml`)

If you want to train on your own dataset, your `data.yaml` should look like this:

```yaml
path: ./dataset
train: images/train
val: images/val

nc: 2              # number of classes
names: ['person', 'weapon']
```

---

## Dependencies

- [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics)
- [OpenCV](https://opencv.org/)

Install with:
```bash
pip install -r requirements.txt
```

---

## Notes

- Trained model weights (`best.pt`, `last.pt`) are included under `training_results/weights/`
- A webcam (index `0`) is required for live detection.
