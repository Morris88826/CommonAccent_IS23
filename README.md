# CommonAccent — Data & Evaluation

Reproduction code and data preparation for the CommonAccent paper. The original work released model weights but no preprocessing pipeline or evaluation scripts; this repo fills that gap.

> **Paper:** Zuluaga-Gomez, J., Ahmed, S., Visockas, D., & Subakan, C. (2023). *CommonAccent: Exploring Large Acoustic Pretrained Models for Accent Classification Based on Common Voice.* Interspeech 2023. [[arXiv]](https://arxiv.org/abs/2305.18283)

---

## Overview

Accent classification over 16 English accents using a fine-tuned `wav2vec2-large-xlsr-53` model, evaluated on Mozilla Common Voice v11.

| Split | Samples |
|-------|---------|
| Train | 45,464  |
| Dev   | 1,086   |
| Test  | 1,086   |

**Accents (16):** African, American, Australian, Bermudian, British, Canadian, Hong Kong, Indian, Irish, Malaysian, New Zealand, Philippine, Scottish, Singaporean, South Atlantic, Welsh

---

## Repository Structure

```
.
├── libs/
│   ├── model.py          # w2v2XLSRModel wrapper around the SpeechBrain pretrained model
│   └── dataloader.py     # AccentDataset and accent_collate_fn
├── data/
│   ├── sample-00   
│   ├── sample-01  
...
│   ├── cv-valid-test   
├── metadata/
│   ├── train.csv         # train split (audio_path, duration, text, subject_id, utt_id, accent)
│   ├── dev.csv           # dev split
│   └── test.csv          # test split
├── evaluation.ipynb      # Per-accent accuracy evaluation on the test set
└── feature.ipynb         # 1024-dim embedding extraction + t-SNE visualization
```

---

## Setup
Please refer to the original author's repository [here](https://github.com/JuanPZuluaga/accent-recog-slt2022/tree/main).

---

## Data Preparation

We cleaned up the dataset and put it [here]()

---

## Evaluation

Run `evaluation.ipynb` to compute per-accent and overall accuracy on the test set.

The model (`w2v2XLSRModel`) wraps three SpeechBrain modules:
- `wav2vec2` — feature extractor
- `avg_pool` — statistics pooling over the time axis
- `output_mlp` — 16-class linear classifier

---

## Feature Visualization

Run `feature.ipynb` to extract 1024-dim pooled embeddings for the test set and visualize them with t-SNE.

---

## Citation

```bibtex
@article{zuluaga2023commonaccent,
  title={CommonAccent: Exploring Large Acoustic Pretrained Models for Accent Classification Based on Common Voice},
  author={Zuluaga-Gomez, Juan and Ahmed, Sara and Visockas, Danielius and Subakan, Cem},
  journal={Interspeech 2023},
  url={https://arxiv.org/abs/2305.18283},
  year={2023}
}
```
