# ORTrack Inference on Google Colab

This repository/notebook provides a fully patched, headless inference pipeline for [ORTrack](https://github.com/wuyou3474/ORTrack) using the `deit_tiny_patch16_224` backbone. It is specifically designed to run on **Google Colab** environments without graphical interface (GUI) crashes, making it perfect for automated tracking and batch dataset inference.

**Note:** This notebook is intended for **inference only**. Training configurations have been stripped or bypassed to focus on performance and execution speed.

## Features
- **Headless OpenCV & Matplotlib**: Replaces GUI dependencies (`cv2.imshow`, `cv2.selectROI`) with command-line bounding box initialization (`--optional_box`).
- **Dependency Patches**: Automatically resolves CUDA 12.x / Python 3.12 library conflicts (NumPy 1.x vs 2.x, PyTorch `cu121`, `torch._six`).
- **Batch Processing**: Contains scripts to loop through multiple datasets and generate a unified `predictions.csv` tracking submission file.

---

## Setup & Prerequisites

Before running the notebook in Colab, you need to prepare the model weights.

### 1. Download the Weights
Download the pre-trained weights for ORTrack from the following Google Drive link:
**[Download ORTrack Weights](https://drive.google.com/file/d/1jeUE9ba5uT8AX2GgYAGY4vxZWYMm_Ywb/view?usp=drive_link)**

### 2. Upload to Your Google Drive
1. Upload the downloaded `.pth.tar` file to the root of your Google Drive (`MyDrive/`).
2. Make sure the file is named **`Copy of ORTrack_ep0300.pth.tar`** so the notebook can find it automatically. *(If you use a different name or folder, you will need to update the file path in the weights-copying cell of the notebook).*

---

## How to Run the Notebook

### Step 1: Open in Colab
Upload `ORTrack.ipynb` to [Google Colab](https://colab.research.google.com/). Ensure your runtime is set to **GPU** (`Runtime > Change runtime type > T4 GPU`).

### Step 2: Run the Setup Cells
Run the notebook cells in order. The initial cells will:
1. Clone the official ORTrack repository.
2. Install a CUDA 12-compatible version of PyTorch.
3. Patch `requirements.txt` and downgrade `numpy` to `<2.0` to avoid dependency conflicts.
4. Mount your Google Drive.
5. Automatically copy the weights from your Google Drive into the correct ORTrack directory structure: `output/checkpoints/train/ortrack/deit_tiny_patch16_224/ortrack_deit_tiny.pth.tar`.

### Step 3: Run Single-Video Inference (Demo)
You can test the tracker on a single video by running the demo cell. Because Colab does not support GUI windows, the tracker is initialized using the `--optional_box` argument:
```bash
python tracking/video_demo.py ortrack deit_tiny_patch16_224 /content/your_video.mp4 \
    --optional_box <x> <y> <w> <h> \
    --save_results \
    --debug 0
