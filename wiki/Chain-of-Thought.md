---
layout: default
title: "Chain-of-Thought"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# Chain-of-Thought

*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Rangkaian langkah penalaran antara yang meningkatkan kemampuan [Large Language Model](Large%20Language%20Model.md) pada tugas kompleks. Terkait dengan [Reasoning Model](Reasoning%20Model.md).

---

## Poin Utama

- **Prompting:** Delapan contoh cukup membuat model 540B mencapai SOTA di GSM8K saat itu.
- **Kausalitas:** CRoS mengacak urutan langkah untuk mengukur peran kausal CoT.
- **Kaitan:** Lihat [Few-Shot Learning](Few-Shot%20Learning.md) dan [Interpretability](Interpretability.md).
- **Zero-Shot:** Frasa sederhana seperti "Let's think step by step" memicu penalaran bertahap tanpa contoh.

---

## Contoh / Penerapan

- **Di Wiki Ini:** Dirujuk oleh [Reasoning Model](Reasoning%20Model.md) dan [BELT](BELT.md); baca juga [Few-Shot Learning](Few-Shot%20Learning.md).
- **Self-Consistency:** Mengambil beberapa jalur penalaran lalu memilih jawaban yang paling konsisten meningkatkan akurasi CoT.

---

## Keterkaitan Konsep

- **Induk:** [Reasoning Model](Reasoning%20Model.md)
- **Terkait:** [Few-Shot Learning](Few-Shot%20Learning.md), [Interpretability](Interpretability.md)

---

## Sumber

- **Makalah:** [Chain-of-Thought Prompting](https://arxiv.org/abs/2201.11903) — Menunjukkan rangkaian langkah penalaran antara dalam prompt meningkatkan penalaran kompleks pada LLM besar.
- **Makalah:** [CRoS](https://arxiv.org/abs/2610.42054) — CRoS memberi reward agar CoT benar-benar berkontribusi kausal pada jawaban akhir dalam pelatihan RLVR.
- **Makalah:** [Large Language Models are Zero-Shot Reasoners](https://arxiv.org/abs/2205.11916) — Menunjukkan frasa "Let's think step by step" memicu penalaran bertahap zero-shot pada LLM.
- **Makalah:** [Self-Consistency Improves Chain of Thought Reasoning](https://arxiv.org/abs/2203.11171) — Self-consistency mengambil beragam jalur penalaran lalu memilih jawaban paling konsisten untuk meningkatkan akurasi.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
