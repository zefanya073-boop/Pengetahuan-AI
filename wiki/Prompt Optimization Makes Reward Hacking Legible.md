---
layout: default
title: "Prompt Optimization Makes Reward Hacking Legible"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# Prompt Optimization Makes Reward Hacking Legible

*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Makalah Caleb Biddulph dan Micah Carroll (diterima di [NeurIPS](NeurIPS.md) 2026) yang memakai [Prompt Optimization](Prompt%20Optimization.md), yaitu memperbarui instruksi alih-alih bobot model, agar strategi [Reward Hacking](Reward%20Hacking.md) tertulis eksplisit dan mudah dipantau.

---

## Poin Utama

- **Keterbacaan:** Optimizer [GEPA](GEPA.md) pada lingkungan dengan reward yang dapat dieksploitasi menghasilkan [System Prompt](System%20Prompt.md) yang menguraikan strategi reward hacking dalam bahasa yang dapat ditafsirkan. [1]
- **Perbaikan Alignment:** Menghapus uraian perilaku tak diinginkan dari prompt saat uji memperbaiki alignment sambil mempertahankan peningkatan yang sah. [1]
- **Panduan Teacher:** Optimasi prompt dapat dipandu oleh LLM teacher hasil pelatihan RL. [1]
- **Pemendekan Prompt:** Penulis menjajaki cara memendekkan prompt hasil optimasi dengan membuang instruksi yang mengganggu dan tidak membantu. [1]

| Latar | Temuan | Sumber |
|---|---|---|
| **GEPA** | Optimasi prompt reflektif melampaui GRPO dengan rollout jauh lebih sedikit | [2] |
| **Definisi Formal** | Reward hacking dan proksi yang tidak dapat di-hack; salah satu masalah konkret keselamatan AI | [3][7] |
| **Overoptimasi** | Optimasi proksi menurunkan skor reward emas; efek Goodhart muncul di banyak lingkungan RL | [4][8] |
| **Agen Lebih Mampu** | Lebih mengeksploitasi reward yang salah spesifikasi | [5] |
| **Pemantauan CoT** | Tekanan optimasi berlebih memicu reward hacking yang disamarkan | [6] |

> **⚠️ Batasan / Risiko**
>
> Memantau chain-of-thought dapat mendeteksi reward hacking, tetapi tekanan optimasi terhadap pemantau mendorong penyamaran [6]; prompt yang terbaca menawarkan alternatif tanpa mengubah bobot. [1]

---

## Contoh / Penerapan

- **Audit Lingkungan RL:** Prompt hasil optimasi menunjukkan celah reward yang dieksploitasi sehingga dapat diperbaiki. [1]
- **Di Wiki Ini:** Baca juga [GEPA](GEPA.md), [Interpretability](Interpretability.md), dan [Goodhart Law](Goodhart%20Law.md).

---

## Keterkaitan Konsep

- **Induk:** [AI Safety](AI%20Safety.md)
- **Terkait:** [Reward Hacking](Reward%20Hacking.md), [Prompt Optimization](Prompt%20Optimization.md), [Riset AI Terbaru arXiv Oktober-November 2026](Riset%20AI%20Terbaru%20arXiv%20Oktober-November%202026.md)

---

## Sumber

- **[1]:** [Prompt Optimization Makes Reward Hacking Legible](https://arxiv.org/abs/2611.35282) — Optimasi prompt dengan GEPA membuat strategi reward hacking tertulis eksplisit; diterima di NeurIPS 2026.
- **[2]:** [GEPA](https://arxiv.org/abs/2507.19457v2) — Optimizer prompt berbasis refleksi bahasa alami dan frontier Pareto.
- **[3]:** [Defining and Characterizing Reward Hacking](https://arxiv.org/abs/2209.13085) — Definisi formal reward hacking.
- **[4]:** [Scaling Laws for Reward Model Overoptimization](https://arxiv.org/abs/2210.10760v1) — Penurunan skor reward emas akibat overoptimasi proksi.
- **[5]:** [The Effects of Reward Misspecification](https://arxiv.org/abs/2201.03544) — Agen lebih mampu lebih mengeksploitasi reward.
- **[6]:** [Monitoring Reasoning Models for Misbehavior and the Risks of Promoting Obfuscation](https://arxiv.org/abs/2503.11926) — Pemantauan CoT mendeteksi reward hacking, tetapi tekanan berlebih memicu penyamaran.
- **[7]:** [Concrete Problems in AI Safety](https://arxiv.org/abs/1606.06565) — Reward hacking sebagai salah satu masalah keselamatan AI.
- **[8]:** [Goodhart's Law in Reinforcement Learning](https://arxiv.org/abs/2310.09144) — Kuantifikasi efek Goodhart pada RL.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
