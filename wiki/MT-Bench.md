---
layout: default
title: "MT-Bench"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# MT-Bench

*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Kumpulan pertanyaan multi-giliran untuk memeriksa kesepakatan [LLM Judge](LLM%20Judge.md) dengan manusia. Terkait dengan [Benchmark](Benchmark.md).

---

## Poin Utama

- **Hasil:** GPT-4 mencapai kesepakatan lebih dari 80%, setara antarmanusia.
- **Bias:** Makalahnya memeriksa bias posisi, verbosity, dan [Self-Enhancement Bias](Self-Enhancement%20Bias.md).
- **Kaitan:** Lihat [LLM Judge](LLM%20Judge.md).
- **Isi:** Terdiri atas 80 pertanyaan multi-giliran; kode dan data penilaiannya dirilis dalam repositori FastChat.

---

## Contoh / Penerapan

- **Di Wiki Ini:** Dirujuk oleh [LLM Judge](LLM%20Judge.md); baca juga [Chatbot Arena](Chatbot%20Arena.md).

---

## Keterkaitan Konsep

- **Induk:** [Benchmark](Benchmark.md)
- **Terkait:** [LLM Judge](LLM%20Judge.md), [Chatbot Arena](Chatbot%20Arena.md)

---

## Sumber

- **Makalah:** [Judging LLM-as-a-Judge](https://arxiv.org/abs/2306.05685) — Mengkaji LLM sebagai juri, termasuk biasnya, dan memperkenalkan MT-Bench serta data Chatbot Arena.
- **Konteks:** [Chatbot Arena](https://arxiv.org/abs/2403.04132v1) — Platform terbuka yang menilai LLM dari preferensi manusia melalui perbandingan berpasangan hasil crowdsourcing.
- **Kode:** [FastChat llm_judge (GitHub)](https://github.com/lm-sys/FastChat/tree/main/fastchat/llm_judge) — Kode dan data penilaian MT-Bench berisi 80 pertanyaan multi-giliran di repositori FastChat.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
