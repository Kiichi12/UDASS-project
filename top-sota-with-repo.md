Yes — there **are several strong UDA semantic segmentation papers with public code** that you can actually run. Below are **some of the most important SOTA-level papers for GTA5 → Cityscapes**, each with **paper + GitHub repo**.

---

# 1️⃣ MIC — Masked Image Consistency (Very strong baseline)

One of the most widely used modern UDA methods.

## **Paper**

**GitHub**

* [https://github.com/lhoyer/MIC](https://github.com/lhoyer/MIC)

**Key idea**

* Mask parts of the target image
* Force the model to **predict consistent segmentation**
* Uses **teacher-student pseudo-labels**

This improves robustness and **learns spatial context** from the target domain. ([GitHub][1])

**Performance**

```
GTA5 → Cityscapes ≈ 75.9 mIoU
```

This was a **major SOTA improvement** at the time. ([GitHub][1])

---

# 2️⃣ HRDA — High-Resolution Domain Adaptation

Very influential architecture that many later papers build on.

## **Paper**

**GitHub**

* [https://github.com/lhoyer/HRDA](https://github.com/lhoyer/HRDA)

**Key idea**

* Multi-resolution segmentation
* Better **small object adaptation**

**Performance**

```
GTA5 → Cityscapes ≈ 73.8 mIoU
```

HRDA improved previous methods by **+5.5 mIoU**, becoming a major SOTA method. ([GitHub][2])

---

# 3️⃣ SAM4UDASS — SAM + UDA (modern foundation model approach)

## **Paper**

**GitHub**

* [https://github.com/ywher/SAM4UDASS](https://github.com/ywher/SAM4UDASS)

**Key idea**

Combine:

* pseudo-label self-training
* **Segment Anything Model (SAM)** masks
* semantic-guided mask labeling

This improves **boundary accuracy** and rare classes. ([GitHub][3])

Reported improvement:

```
+3 mIoU improvement
```

over previous UDA methods.

---

# 4️⃣ CICLD — Diffusion-based UDA (recent research direction)

## **Paper**

**GitHub**

* [https://github.com/andreYoo/CICLD](https://github.com/andreYoo/CICLD)

**Key idea**

* latent diffusion model
* align feature distributions between domains

**Performance**

```
GTA5 → Cityscapes ≈ 74.4 mIoU
```

using diffusion-based domain bridging. ([arXiv][4])

---

# 5️⃣ PGPC — Pseudo-label contrast learning

## **Paper**

**GitHub**

* [https://github.com/embar111/pgpc](https://github.com/embar111/pgpc)

**Key idea**

* contrastive learning using pseudo-labels
* improves class-level feature separation

---

# 📊 Quick comparison

| Method    | Idea                               | mIoU (GTA5→Cityscapes) |
| --------- | ---------------------------------- | ---------------------- |
| HRDA      | multi-resolution UDA               | ~73.8                  |
| MIC       | masked consistency + pseudo-labels | ~75.9                  |
| SAM4UDASS | SAM + pseudo-labels                | ~76+                   |
| CICLD     | diffusion UDA                      | ~74.4                  |

---

# ⭐ If you are designing a new method

The **best repo to start from is actually:**

```
MIC
```

because:

* clean codebase
* HRDA already integrated
* strong pseudo-label pipeline
* widely used baseline in recent papers

Many 2024–2025 UDA papers are built **directly on MIC**.

---

✅ **My recommendation for your project**

Use:

```
MIC + Rein tokens + CLIP pseudo-label filtering
```

That combination would be **very close to current research trends**.

---

If you want, I can also show you something extremely useful:

**The 5 GitHub repos that almost every new UDA segmentation paper actually builds on (so you know exactly where to start coding).**

[1]: https://github.com/lhoyer/MIC?utm_source=chatgpt.com "MIC: Masked Image Consistency for Context-Enhanced ..."
[2]: https://github.com/lhoyer/HRDA?utm_source=chatgpt.com "lhoyer/HRDA: [ECCV22] Official Implementation of ..."
[3]: https://github.com/ywher/SAM4UDASS?utm_source=chatgpt.com "GitHub - ywher/SAM4UDASS: SAM for unsupervised ..."
[4]: https://arxiv.org/abs/2412.16859?utm_source=chatgpt.com "Adversarial Diffusion Model for Unsupervised Domain-Adaptive Semantic Segmentation"

