# AIC4 ORTrack Submission

Official submission repository for the MTC-AIC4 Efficient Aerial Single-Object Tracking Challenge.

This repository contains a Google Colab inference pipeline based on the ORTrack tracker with a DeiT-Tiny backbone.

---

# Method

- Tracker: ORTrack
- Backbone: DeiT-Tiny (`deit_tiny_patch16_224`)
- Checkpoint: `ORTrack_ep0300.pth.tar`

The submission performs online single-object tracking on UAV aerial video sequences.

No additional training was performed during the competition phase.

---

# Repository Structure

```text
AIC4-ORTrack/
├── ORTrack.ipynb
└── README.md
```

---

# Dataset Structure

The dataset should follow the official competition format:

```text
dataset/
├── dataset1/
├── dataset2/
├── dataset3/
├── metadata/
│   ├── contestant_manifest.json
│   └── sample_submission.csv
```

Each sequence contains:

```text
<dataset>/<sequence_name>/
    <sequence_name>.mp4
    annotation.txt
```

---

# Running on Google Colab

## 1. Open Google Colab

Create a new Google Colab notebook and enable GPU runtime:

```text
Runtime -> Change runtime type -> GPU
```

---

## 2. Clone Repository

```bash
!git clone https://github.com/YOUR_USERNAME/AIC4-ORTrack.git
%cd AIC4-ORTrack
```

---

## 3. Upload Dataset

Upload the official competition dataset to:

```text
/content/dataset/
```

---

## 4. Download Checkpoint

Download the pretrained checkpoint from:

https://drive.google.com/file/d/1jeUE9ba5uT8AX2GgYAGY4vxZWYMm_Ywb/view?usp=drive_link

Then place the file at:

```text
/content/ORTrack/output/checkpoints/train/ortrack/deit_tiny_patch16_224/ortrack_deit_tiny.pth.tar
```

---

## 5. Open the Notebook

Open:

```text
ORTrack.ipynb
```

and run all cells sequentially.

---

# Output

The notebook generates:

```text
predictions.csv
```

following the official competition submission format:

```csv
id,x,y,w,h
dataset2/basketball_player1_0,123,55,42,38
dataset2/basketball_player1_1,125,57,41,39
...
```

---

# Notes

- Online-only tracking is used.
- No future frame access is used.
- The tracker is initialized using the first-frame bounding box.
- The repository is intended for reproducible inference on Google Colab.

---

# Acknowledgment

This repository builds upon the original ORTrack implementation:

https://github.com/wuyou3474/ORTrack
