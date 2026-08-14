# SE4050 – Deep Learning: Lab Sheet 4
## Autonomous Driving: Car Detection with YOLOv8

**Student Registration Number:** [YOUR REG NUMBER HERE]

---

## Overview

This lab explores object detection using a pretrained **YOLOv8** model (Ultralytics) to detect cars and other road objects in autonomous driving scenes. The notebook covers loading the model, running inference on single images and a full image dataset, visualizing bounding boxes, and experimenting with confidence and IoU thresholds to understand their effect on detection results.

> **Note on model version:** The original lab sheet describes a YOLOv2-based pipeline (using `yad2k`, `yolo_v2.h5`, and functions like `yolo_filter_boxes`/`yolo_eval`). The notebook and materials officially provided for this lab, however, use **YOLOv8** (`ultralytics` library) instead. All answers and experiments in this submission are based on the YOLOv8 workflow actually provided, with equivalent concepts substituted where the original questions assumed YOLOv2 (e.g. anchor boxes, `yolo_eval` parameters).

---

## Repository Contents

| File | Description |
|---|---|
| `autonomous_driving_application_car_detection.ipynb` | Main lab notebook — model loading, detection, visualization, and threshold experiments |
| `SE4050_Lab4_Report.docx` | Written report answering all lab sheet questions with supporting screenshots |
| `3.jpg` | New traffic image used for Question 9 (custom detection test) |
| `README.md` | This file |

---

## Setup & How to Run

1. Open the notebook in **Google Colab**.
2. Mount Google Drive (first cell).
3. Upload `Lab 4 Materials` (zip or rar) to Google Drive and update the extraction path in the second code cell to match your file location.
4. Run all cells in order from top to bottom:
   - Installs dependencies (`ultralytics`, `opencv-python`, `pillow`, `matplotlib`)
   - Loads the pretrained YOLOv8n model
   - Loads class names and anchor reference data
   - Runs detection on sample images and the full dataset (`0100.jpg`–`0120.jpg`)
   - Generates detection statistics, charts, and comparison visuals

**Known setup issue:** A Pillow version conflict (`ImportError: cannot import name '_Ink'`) can occur on a fresh Colab runtime. Fix by running `!pip install -q "pillow<12"` before the main import cell, then **Runtime → Restart session** before continuing.

---

## What This Notebook Does

- **Single-image detection** — runs YOLOv8 on a sample road scene and draws bounding boxes around detected cars.
- **Batch processing** — runs detection across all 21 images in the autonomous driving dataset and reports car counts per image.
- **Custom image test** — detection run on a newly sourced traffic photo (36 cars detected in a dense street scene).
- **Threshold experiments** — compares detection outcomes when varying the confidence threshold (`conf`) and IoU threshold (`iou`) in `model.predict()`.
- **Advanced Task 1** — multi-class detection comparison (car, person, bus, truck, motorcycle) with bar/pie chart visualization.
- **Advanced Task 2** — confidence threshold sweep (0.1–0.9) showing the trade-off between detection sensitivity and noise.

---

## Key Findings

- Lowering the confidence threshold significantly increases the number of detections but includes progressively less certain/noisier results (139 cars detected at threshold 0.1 vs. just 2 at threshold 0.9, across the full dataset).
- A threshold of approximately **0.3–0.4** appears to be the practical "sweet spot" for this dataset — balancing recall against false positives.
- YOLOv8's anchor-free design removes the need for manually tuned anchor box priors (used in YOLOv2), simplifying the detection pipeline while remaining flexible to varied object shapes and sizes.

---

## Submission Checklist

- [ ] Notebook runs end-to-end without errors (`Runtime → Run all`)
- [ ] Report (`.docx`) includes all required screenshots and written observations
- [ ] New traffic image included
- [ ] Registration number filled in on report and this README
- [ ] Final zip named as registration number, submitted to CourseWeb before the deadline
