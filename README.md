# Pedestrian Detection and Hybrid Tracking Framework for Occluded Scenarios

## Overview

This repository contains the implementation of a pedestrian detection and hybrid tracking framework developed for complex and unstructured Indian road scenarios.

The implementation explores multiple YOLO-based pedestrian detection models and multi-object tracking (MOT) algorithms, including a proposed hybrid tracking approach that combines BoT-SORT and DeepSORT to improve pedestrian tracking and identity preservation under occlusion.

The code is organised into two main components:

- **Detection:** Comparison of YOLOv5s, YOLOv8n, YOLOv8s, YOLOv9c, YOLOv11n, and YOLOv11s.
- **Tracking:** Comparison of ByteTrack, BoT-SORT, DeepSORT, and OC-SORT, along with the proposed hybrid tracking implementation.

The implementation is provided through Google Colab notebooks.

---

## Published Research Paper

This implementation is associated with the following peer-reviewed research publication:

**Pedestrian Detection and Hybrid Tracking Framework for Occluded Scenarios**

- **Journal:** Scientific Reports
- **Publisher:** Nature Portfolio
- **Publication Year:** 2026
- **Authors:** M. B. Rakshitha, Arbiya Firdose, R. Suresha, N. Manohar, and M. Priyanka.
- **DOI:** [10.1038/s41598-026-74576-3](https://doi.org/10.1038/s41598-026-74576-3)

**Read the published paper:**  
https://www.nature.com/articles/s41598-026-74576-3

---

## Repository Structure

```text
pedestrian-detection-hybrid-tracking/
|
|-- README.md
|-- requirements.txt
|
|-- Detection/
|   |-- yolov5s.ipynb
|   |-- yolov8n.ipynb
|   |-- yolov8s.ipynb
|   |-- yolov9c.ipynb
|   |-- yolov11n.ipynb
|   |-- yolov11s.ipynb
|
`-- Tracking/
    |-- ByteTrack.ipynb
    |-- BoT-SORT.ipynb
    |-- DeepSORT.ipynb
    |-- OC-Sort.ipynb
    |-- Hybrid_Track.ipynb
```

### Detection Notebooks

| Notebook | Model |
|---|---|
| `yolov5s.ipynb` | YOLOv5s |
| `yolov8n.ipynb` | YOLOv8n |
| `yolov8s.ipynb` | YOLOv8s |
| `yolov9c.ipynb` | YOLOv9c |
| `yolov11n.ipynb` | YOLOv11n |
| `yolov11s.ipynb` | YOLOv11s |

### Tracking Notebooks

| Notebook | Tracker |
|---|---|
| `ByteTrack.ipynb` | ByteTrack |
| `BoT-SORT.ipynb` | BoT-SORT |
| `DeepSORT.ipynb` | DeepSORT |
| `OC-Sort.ipynb` | OC-SORT |
| `Hybrid_Track.ipynb` | Proposed hybrid tracking implementation combining BoT-SORT and DeepSORT |

---

## Dataset

The implementation uses the **IDD-PeD (Indian Driving Dataset - Pedestrian)** dataset.

**Dataset repository:**  
https://github.com/Ruthvik9/IDD-PeD

The IDD-PeD repository provides pedestrian-related annotations, including bounding boxes and occlusion annotations, along with instructions for obtaining the required videos and annotations.

The dataset and testing video files are not included in this repository due to their storage requirements. Users should obtain the required files from the original dataset source, subject to its access and usage terms.

The notebooks were originally configured for a Google Colab/Google Drive environment. Dataset, annotation, model-weight, and output paths may need to be modified according to the user's environment.

---

## Environment Setup

### 1. Install Dependencies

Install the Python packages listed in `requirements.txt`:

```bash
pip install -r requirements.txt
```

A compatible Python environment with a working PyTorch installation is recommended.

### 2. Open the Notebooks

The notebooks were primarily developed using Google Colab.

They can be opened in Google Colab or adapted for a local Jupyter environment.

Some notebooks contain Google Drive mounting commands and paths such as:

```text
/content/drive/MyDrive/...
```

Update these paths according to the location of the dataset, annotations, model weights, and output directories.

---

## Detection Implementation

The detection notebooks implement and evaluate the following YOLO models:

- YOLOv5s
- YOLOv8n
- YOLOv8s
- YOLOv9c
- YOLOv11n
- YOLOv11s

Each notebook contains the corresponding model implementation and its associated training and/or evaluation procedures.

---

## Tracking Implementation

The tracking notebooks use YOLOv11n detections for pedestrian tracking.

### ByteTrack

**Notebook:** `Tracking/ByteTrack.ipynb`

Uses YOLOv11n detections followed by ByteTrack-based association.

### BoT-SORT

**Notebook:** `Tracking/BoT-SORT.ipynb`

Uses YOLOv11n detections with BoT-SORT for multi-object tracking.

### DeepSORT

**Notebook:** `Tracking/DeepSORT.ipynb`

Uses the `deep-sort-realtime` implementation together with YOLOv11n detections.

### OC-SORT

**Notebook:** `Tracking/OC-Sort.ipynb`

Uses OC-SORT together with YOLOv11n detections. The notebook obtains the OC-SORT implementation from its source repository.

### Proposed Hybrid Tracking

**Notebook:** `Tracking/Hybrid_Track.ipynb`

The hybrid implementation combines:

- YOLOv11n for pedestrian detection
- BoT-SORT for tracking
- DeepSORT for tracking and identity association

The proposed approach integrates the outputs of BoT-SORT and DeepSORT to improve pedestrian tracking and identity preservation, particularly in occlusion scenarios.

---

## Evaluation

The tracking implementation includes evaluation using Multiple Object Tracking (MOT) metrics.

Depending on the notebook, the evaluation includes:

- Multiple Object Tracking Accuracy (MOTA)
- Identification F1 Score (IDF1)
- Identity switches (ID switches)
- Mostly Tracked pedestrians
- Average tracks per frame
- Occlusion-related tracking statistics

Ground-truth annotations are generated from the dataset annotation files used by the notebooks.

---

## Important Notes

1. The notebooks were primarily developed in Google Colab and may contain Google Drive-specific paths.
2. Dataset and testing video files are not included in this repository.
3. Model checkpoint files (`.pt`) are not included and may need to be downloaded or generated according to the notebook instructions.
4. Some notebooks obtain additional source code or model weights during execution.
5. The OC-SORT notebook requires the OC-SORT source implementation.
6. The hybrid tracking notebook downloads the required OSNet Re-ID weights.
7. The `requirements.txt` file contains the Python package dependencies used across the implementation.

---

## Reproducibility

To reproduce the implementation:

1. Obtain the IDD-PeD dataset and required annotations from the original dataset repository.
2. Install the dependencies listed in `requirements.txt`.
3. Open the relevant notebook in Google Colab or a compatible Jupyter environment.
4. Update the dataset, annotation, model-weight, and output paths.
5. Execute the notebook cells in order.

The notebooks contain the model configuration, preprocessing, detection, tracking, and evaluation procedures used in the implementation.

---

## Citation

If you use this implementation in your research, please cite the associated publication:

M. B. Rakshitha, A. Firdose, R. Suresha, N. Manohar, and M. Priyanka. *Pedestrian Detection and Hybrid Tracking Framework for Occluded Scenarios*. Scientific Reports (2026).

https://doi.org/10.1038/s41598-026-74576-3

---

## Acknowledgements

We acknowledge the authors and contributors of the IDD-PeD dataset and the developers of the YOLO, ByteTrack, BoT-SORT, DeepSORT, and OC-SORT implementations used in this research.