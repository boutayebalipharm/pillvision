# PillVision

> **A deep learning pipeline for automated detection and segmentation of intestinal pathologies on PillCam capsule endoscopy footage.**

![Status](https://img.shields.io/badge/status-active%20development-orange)
![Stack](https://img.shields.io/badge/stack-PyTorch-red)
![License](https://img.shields.io/badge/license-research--use-blue)

---

## Clinical context

Wireless capsule endoscopy (WCE), commercialized under names such as PillCam, is the reference tool for visualizing the small intestine — a portion of the digestive tract largely inaccessible to standard endoscopy. A typical PillCam examination produces **6 to 12 hours of video** (≈ 50,000 to 100,000 frames) that must be reviewed by a gastroenterologist.

This review is:

- **Time-consuming** — typically 30 to 90 minutes per patient, frame by frame.
- **Cognitively demanding** — most frames show normal mucosa; pathological findings can be subtle and easily missed under fatigue.
- **A bottleneck** for scaling the use of WCE in routine practice.

**PillVision** is a research project aimed at building a deep learning assistant that pre-screens PillCam footage and flags frames likely to contain pathological findings, with both **classification** (what kind of lesion) and **semantic segmentation** (where in the frame) outputs across **17 categories** of intestinal pathologies.

The project is developed within the **Digestive Endoscopy Department of Hôpital Saint-Antoine (AP-HP, Paris)** under the supervision of **Pr Xavier Dray**, Head of the department.

---

## Pipeline architecture

```
┌─────────────────────┐
│  PillCam .mpg video │
│   (6–12h footage)   │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────────────────────┐
│  Frame extraction                   │
│  (configurable interval, resumable) │
│  → pillvision-frame-extraction      │
└──────────┬──────────────────────────┘
           │
           ▼
┌─────────────────────────────────────┐
│  Patient-level dataset split        │
│  GroupShuffleSplit on patient ID    │
│  (prevents data leakage)            │
└──────────┬──────────────────────────┘
           │
     ┌─────┴─────┐
     ▼           ▼
┌─────────┐ ┌──────────────────┐
│ Classif.│ │  Segmentation    │
│ Eff-B3  │ │  UNet (smp)      │
│ 17 cls  │ │  17-class mask   │
└────┬────┘ └────────┬─────────┘
     │               │
     └───────┬───────┘
             ▼
   ┌─────────────────────┐
   │  Frame-level report │
   │  + heatmap overlay  │
   └─────────────────────┘
```

---

## Technical stack

| Layer | Technology |
|---|---|
| Language | Python 3.10+ |
| Deep learning | PyTorch |
| Classification backbone | EfficientNet-B3 |
| Segmentation | UNet (via `segmentation-models-pytorch`) |
| Train/val/test split | `sklearn.model_selection.GroupShuffleSplit` (patient-level grouping) |
| Image processing | OpenCV, Pillow |
| Tracking & training | Google Colab (Pro), Jupyter |
| Version control | Git |

### Key engineering decisions

- **Patient-level splits, not image-level.** Early iterations of the pipeline used per-image train/val/test splits. This caused severe data leakage: frames from the same patient ended up in both train and validation, inflating metrics. The current pipeline uses `GroupShuffleSplit` with patient IDs derived from a structured filename convention: `<patientID>___HH-MM-SS___<frameID>.ext`. This convention encodes patient identity and frame capture time directly in the filename, making patient-level grouping trivial and auditable.
- **Locally trained models over API calls.** The pipeline is built on locally trainable architectures (EfficientNet-B3, UNet) rather than external API services, for three reasons: (1) full control over the model and its versioning — essential for any future regulatory submission, (2) no patient data leaves the local environment, (3) reproducibility for academic publication.
- **Resumable frame extraction.** Colab sessions time out. The frame extraction tool checkpoints its progress and can resume mid-video, which is essential when extracting from 6–12h files.

---

## Roadmap

- [x] Frame extraction from long-duration PillCam `.mpg` files (resumable)
- [x] Patient-level dataset construction with filename-based grouping
- [x] Multi-class classification (EfficientNet-B3, 17 categories)
- [x] Multi-class semantic segmentation (UNet, 17 categories)
- [x] Data leakage audit and correction
- [ ] Cross-validation with stratified patient folds
- [ ] External validation on a held-out cohort
- [ ] Performance benchmarking against published baselines
- [ ] Clinical reader study (in protocol)
- [ ] Regulatory roadmap under EU MDR 2017/745 as a Software as a Medical Device (SaMD)

---

## Regulatory positioning

PillVision is a **research project**. It is **not** a CE-marked medical device, **not** approved for clinical decision-making, and **not** used in routine patient care.

Any future clinical use would require, at minimum:
- Conformity assessment under **EU MDR 2017/745** (likely class IIa or IIb as a SaMD)
- Quality management system aligned with **ISO 13485**
- Risk management aligned with **ISO 14971**
- Clinical evaluation under MDCG 2020-1 guidance

These constraints are taken into account in the project's design from the outset.

---

## Public components

This repository serves as the project's **public-facing documentation**. The full training and inference pipeline (`pillvision-core`) is kept private because it is tightly coupled to patient-derived data and institutional infrastructure.

Public utilities:

- 🎞️ **[pillvision-frame-extraction](https://github.com/boutayebalipharm/pillvision-frame-extraction)** — Standalone, resumable Python tool for extracting frames from long-duration PillCam video files. Self-contained, no patient data required.

---

## Citation & acknowledgments

If this work is useful to your research, please get in touch — a formal citation will be added when the project's first publication is available.

**Developed by** [Ali Boutayeb](https://aliboutayeb.com), Pharm.D, Clinical Research Associate.
**Supervised by** Pr Xavier Dray, Head of the Digestive Endoscopy Department, Hôpital Saint-Antoine (AP-HP, Paris).

---

## Contact

🌐 [aliboutayeb.com](https://aliboutayeb.com) · 💼 [LinkedIn](https://www.linkedin.com/in/ali-boutayeb/) · 🐙 [@aliboutayeb](https://github.com/boutayebalipharm)
