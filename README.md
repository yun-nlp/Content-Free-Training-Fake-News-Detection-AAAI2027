# Content-Free Consistency Training for Fake News Detection

Code for **Content-Free Consistency Training (CFCT)** and **Offset Diagnosis**, from the AAAI 2027 paper
*Noise or Bias? Prompt Sensitivity in Supervised Multimodal Fake News Detection Has an Actionable Offset Structure*.

> **Status: initial release.** Training launchers, diagnostic probe scripts, prompt pools, and content-free reference generators are being cleaned up for public release and will be uploaded shortly.

---

## Overview

Supervised multimodal fake news detectors built on instruction-tuned vision-language models exhibit reproducible verdict shifts across semantically equivalent prompt wordings. Along the one-dimensional real-versus-fake log-odds decision axis, cross-prompt variation separates into a **common mode** shared across prompts and a **prompt deviation** specific to each wording: task supervision anchors the shared operating point, whereas prompt deviations drive near-threshold verdict flips.

This repository accompanies two standalone procedures studied in the paper:

1. **Offset Diagnosis via In-domain Calibration** (standalone evaluation probe): measures prompt shifts on frozen models over a small class-balanced held-out labeled probe using single-round median residual estimation and separates the shared common mode from per-prompt deviations. Offset Diagnosis serves strictly as an external diagnostic instrument and is never used during CFCT training or inference.
2. **Content-Free Consistency Training (CFCT)** (fine-tuning objective): pairs canonical-prompt binary cross-entropy on labeled news with a tolerance-band relative consistency penalty evaluated on a 300-item six-category content-free reference subspace devoid of verifiable event evidence:

```
L = L_task + lambda * L_cons
```

At deployment, the fine-tuned detector executes a single forward pass under any prompt with zero probe data, zero shift estimation, and zero post-hoc correction.

---

## Planned Repository Layout

```
diagnose/                 Offset Diagnosis (In-domain Calibration probe & ANOVA decomposition)
references/               Six-category content-free reference subspace generator (300 instances)
prompts/                  AMG (English) and CFND (Chinese) Seen / Near-Unseen / Stress / Far-Unseen pools
cfct/                     CFCT LoRA fine-tuning loop and single-pass log-odds readout evaluation
configs/                  Reproducible training configurations for AMG and CFND (Qwen2.5-VL-7B-Instruct)
```

---

## Citation

```bibtex
@inproceedings{chen2027cfct,
  title     = {Noise or Bias? Prompt Sensitivity in Supervised Multimodal
               Fake News Detection Has an Actionable Offset Structure},
  author    = {Chen, Yidu and Ma, Bo and Yang, Yating and Zhou, Xi and
               Wang, Zhen and Ahmat, Ahtamjan and Abdureyim, Dilxat and
               Anwar, Azmat},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence},
  year      = {2027}
}
```

## License

MIT License. See [LICENSE](LICENSE).
