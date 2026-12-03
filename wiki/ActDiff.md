---
layout: default
title: "ActDiff"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# ActDiff

*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Diagnostik white-box yang mengisolasi jejak finetuning dengan membandingkan hidden state model dasar dan hasil finetuning pada gambar yang makin terdegradasi. Terkait dengan [Vision-Language Model](Vision-Language%20Model.md) dan [Interpretability](Interpretability.md).

---

## Poin Utama

- **Temuan:** Finetuning domain sempit memasang prior domain yang menetap dan membuat [Vision-Language Model](Vision-Language%20Model.md) kurang memperhatikan gambar.
- **Hasil:** Mengurangi jejak saat inferensi memulihkan 54% penurunan akurasi MMStar pada BIOMED.
- **Kaitan:** Lihat [Interpretability](Interpretability.md).
- **Model Diffing:** Crosscoder memetakan fitur bersama dan fitur khas antara model dasar dan model hasil finetuning, sejalan dengan pendekatan perbandingan aktivasi.

---

## Contoh / Penerapan

- **Di Wiki Ini:** Dirujuk oleh [Riset AI Terbaru arXiv Oktober-November 2026](Riset%20AI%20Terbaru%20arXiv%20Oktober-November%202026.md); baca juga [Interpretability](Interpretability.md).

---

## Keterkaitan Konsep

- **Induk:** [Vision-Language Model](Vision-Language%20Model.md)
- **Terkait:** [Interpretability](Interpretability.md), [Out-Of-Distribution](Out-Of-Distribution.md)

---

## Sumber

- **Makalah:** [The Illusion of Expertise](https://arxiv.org/abs/2611.39855v1) — Menunjukkan finetuning domain sempit membuat VLM terdengar ahli tetapi kurang memperhatikan gambar, dan memperkenalkan diagnostik ActDiff.
- **Konteks:** [Narrow Finetuning Leaves Clearly Readable Traces in Activation Differences](https://arxiv.org/abs/2510.13900v3) — Menunjukkan finetuning sempit meninggalkan bias aktivasi yang dapat dibaca dengan alat model diffing untuk mengenali domain finetuning.
- **Konteks:** [Sparse Crosscoders for Cross-Layer Features and Model Diffing](https://transformer-circuits.pub/2024/crosscoders/index.html) — Riset Anthropic tentang crosscoder renggang untuk fitur lintas lapisan dan perbandingan (diffing) antarmodel.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
