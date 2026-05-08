# ORTrack — AIC4 Hackathon Submission

My solution for the **AIC4 Hackathon** object tracking competition, using **ORTrack** with a DeiT-Tiny ViT backbone, adapted to run fully in Google Colab.

---

## Repository Structure

```
.
├── ORTrack.ipynb   # Full pipeline: setup, inference, submission generation
└── README.md
```

---

## Pretrained Weights

Download the pretrained checkpoint and place it in your Google Drive:

**[⬇ Download ORTrack_ep0300.pth.tar](https://drive.google.com/file/d/1jeUE9ba5uT8AX2GgYAGY4vxZWYMm_Ywb/view?usp=drive_link)**

The notebook expects it at:

```
MyDrive/Copy of ORTrack_ep0300.pth.tar
```

---

## How to Run

> **Requirements:** Google Colab with a GPU runtime (T4 or better recommended)

1. Open `ORTrack.ipynb` in Google Colab
2. Set the runtime to **GPU** → Runtime > Change runtime type > T4 GPU
3. Mount your Google Drive when prompted
4. Run all cells in order
5. Ensure `weights_only=False` in `torch.load` method, you will find in the `ORTrack/lib/test/tracker/ortrack.py`.
Must be as (Approximately line 23):
```python
network.load_state_dict(torch.load(self.params.checkpoint, map_location='cpu', weights_only=False)['net'], strict=True)`
```

The notebook will automatically:
- Clone the [ORTrack repo](https://github.com/wuyou3474/ORTrack) and install all dependencies
- Load the pretrained checkpoint from your Drive
- Run inference across all competition datasets
- Save the final submission to `/content/predictions_fixed_id.csv`

---

## Dataset Structure

After extracting `contest_release.zip` from your Drive, the notebook expects:

```
/content/dataset/
├── dataset1/
│   └── <video_folder>/
│       ├── <video>.mp4
│       └── annotation.txt    ← single line: x y w h (initial bounding box)
├── dataset2/ ... dataset5/
└── metadata/
    └── sample_submission.csv
```

---

## Credits

- **ORTrack** — [wuyou3474/ORTrack](https://github.com/wuyou3474/ORTrack)
- Competition: **AIC4 Hackathon**
