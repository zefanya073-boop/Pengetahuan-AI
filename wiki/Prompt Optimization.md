---
layout: default
title: "Prompt Optimization"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# Prompt Optimization

*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Metode meningkatkan hasil LLM dengan memperbarui instruksi, bukan bobot model. Terkait dengan [Context Engineering](Context%20Engineering.md) dan [System Prompt](System%20Prompt.md).

---

## Poin Utama

- **GEPA:** Memakai refleksi bahasa alami untuk memperbaiki prompt.
- **Alignment:** Menghapus uraian perilaku buruk dari prompt dapat memperbaiki [AI Alignment](AI%20Alignment.md).
- **Kaitan:** Lihat [System Prompt](System%20Prompt.md).
- **LLM sebagai Optimizer:** OPRO memakai LLM untuk mengusulkan prompt baru berdasarkan riwayat skor, sedangkan DSPy mengompilasi pipeline LM secara deklaratif.

---

## Contoh / Penerapan

- **Di Wiki Ini:** Dirujuk oleh [Prompt Optimization Makes Reward Hacking Legible](Prompt%20Optimization%20Makes%20Reward%20Hacking%20Legible.md) dan [Context Engineering](Context%20Engineering.md); baca juga [System Prompt](System%20Prompt.md).

---

## Keterkaitan Konsep

- **Induk:** [Context Engineering](Context%20Engineering.md)
- **Terkait:** [System Prompt](System%20Prompt.md), [Reward Hacking](Reward%20Hacking.md)

---

## Sumber

- **Makalah:** [GEPA](https://arxiv.org/abs/2507.19457v2) — GEPA mengoptimasi prompt lewat refleksi bahasa alami dan seleksi Pareto, melampaui GRPO dengan rollout jauh lebih sedikit.
- **Makalah:** [Prompt Optimization Makes Reward Hacking Legible](https://arxiv.org/abs/2611.35282) — Mengusulkan optimasi prompt agar strategi reward hacking tertulis eksplisit sehingga mudah dipantau.
- **Makalah:** [Large Language Models as Optimizers (OPRO)](https://arxiv.org/abs/2309.03409) — OPRO memakai LLM sebagai pengoptimal yang mengusulkan solusi atau prompt baru berdasarkan riwayat skor.
- **Makalah:** [DSPy: Compiling Declarative Language Model Calls](https://arxiv.org/abs/2310.03714) — DSPy mengompilasi pemanggilan LM deklaratif menjadi pipeline yang mengoptimalkan diri, menggantikan templat prompt manual.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
