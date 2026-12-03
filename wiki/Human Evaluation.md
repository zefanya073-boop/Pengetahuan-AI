---
layout: default
title: "Human Evaluation"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# Human Evaluation

*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Penilaian keluaran model berdasarkan penilaian atau preferensi manusia. Terkait dengan [Benchmark](Benchmark.md) dan [LLM Judge](LLM%20Judge.md).

---

## Poin Utama

- **Platform:** [Chatbot Arena](Chatbot%20Arena.md) memakai perbandingan berpasangan dari kerumunan pengguna.
- **Alternatif:** [LLM Judge](LLM%20Judge.md) kuat sepakat dengan manusia lebih dari 80%.
- **Data Pelatihan:** Pada InstructGPT, peringkat keluaran oleh pelabel manusia menjadi dasar reward model untuk RLHF.

---

## Contoh / Penerapan

- **Di Wiki Ini:** Dirujuk oleh [LLM Judge](LLM%20Judge.md); baca juga [Human Oversight](Human%20Oversight.md).

---

## Keterkaitan Konsep

- **Induk:** [Benchmark](Benchmark.md)
- **Terkait:** [LLM Judge](LLM%20Judge.md), [Human Oversight](Human%20Oversight.md), [Chatbot Arena](Chatbot%20Arena.md)

---

## Sumber

- **Makalah:** [Chatbot Arena](https://arxiv.org/abs/2403.04132v1) — Platform terbuka yang menilai LLM dari preferensi manusia melalui perbandingan berpasangan hasil crowdsourcing.
- **Makalah:** [Judging LLM-as-a-Judge](https://arxiv.org/abs/2306.05685) — Mengkaji LLM sebagai juri, termasuk biasnya, dan memperkenalkan MT-Bench serta data Chatbot Arena.
- **Makalah:** [Training Language Models to Follow Instructions with Human Feedback](https://arxiv.org/abs/2203.02155) — InstructGPT: menyelaraskan model bahasa dengan maksud pengguna melalui fine-tuning dan RLHF dari umpan balik manusia.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
