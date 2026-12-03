---
layout: default
title: "GEPA"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# GEPA

*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Genetic-Pareto, metode [Prompt Optimization](Prompt%20Optimization.md) yang memakai refleksi bahasa alami untuk belajar dari percobaan. Terkait dengan [GRPO](GRPO.md).

---

## Poin Utama

- **Cara Kerja:** Mengambil sampel trajektori, mendiagnosis masalah, lalu mengusulkan dan menguji pembaruan prompt.
- **Keterbacaan:** Prompt hasilnya menguraikan [Reward Hacking](Reward%20Hacking.md) dengan bahasa yang mudah ditafsirkan.
- **Kaitan:** Lihat [GRPO](GRPO.md).
- **Implementasi:** GEPA tersedia sebagai pustaka sumber terbuka dan sebagai optimizer di DSPy.

---

## Contoh / Penerapan

- **Di Wiki Ini:** Dirujuk oleh [Prompt Optimization Makes Reward Hacking Legible](Prompt%20Optimization%20Makes%20Reward%20Hacking%20Legible.md); baca juga [GRPO](GRPO.md).

---

## Keterkaitan Konsep

- **Induk:** [Prompt Optimization](Prompt%20Optimization.md)
- **Terkait:** [GRPO](GRPO.md), [Interpretability](Interpretability.md)

---

## Sumber

- **Makalah:** [GEPA](https://arxiv.org/abs/2507.19457v2) — GEPA mengoptimasi prompt lewat refleksi bahasa alami dan seleksi Pareto, melampaui GRPO dengan rollout jauh lebih sedikit.
- **Makalah:** [Prompt Optimization Makes Reward Hacking Legible](https://arxiv.org/abs/2611.35282) — Mengusulkan optimasi prompt agar strategi reward hacking tertulis eksplisit sehingga mudah dipantau.
- **Kode:** [gepa-ai/gepa (GitHub)](https://github.com/gepa-ai/gepa) — Repositori resmi GEPA untuk optimasi prompt, kode, dan artefak teks lain dengan refleksi berbasis AI.
- **Dokumentasi:** [GEPA Optimizer (DSPy)](https://dspy.ai/api/optimizers/GEPA/overview/) — Dokumentasi optimizer GEPA di DSPy untuk mengoptimasi program LM secara reflektif.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
