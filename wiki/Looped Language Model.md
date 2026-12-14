---
layout: default
title: "Looped Language Model"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# Looped Language Model

*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Model bahasa yang memakai parameter bersama berulang kali pada beberapa kedalaman rekuren, sehingga komputasi dapat ditambah tanpa menambah parameter. Gagasan ini bermula dari [Transformer](Transformer.md) berulang dan kini dipakai untuk penalaran laten, dengan risiko keselamatan yang berbeda di tiap kedalaman.

---

## Poin Utama

- **Akar Gagasan:** Universal Transformers menerapkan blok Transformer yang sama berulang dengan penghentian dinamis per posisi, unggul 0,9 BLEU pada WMT14 En-De [1]; Adaptive Computation Time memungkinkan RNN mempelajari jumlah langkah komputasinya. [2]
- **Berbagi Parameter:** ALBERT memangkas parameter BERT lewat berbagi parameter antarlapisan dan tetap mencapai hasil terbaik di GLUE, RACE, dan SQuAD. [3]
- **Daya Ekspresi:** Transformer 13 lapis yang diulang dapat diprogram meniru komputer set instruksi kecil [4]; model k lapis yang diulang L kali hampir menyamai model kL lapis pada tugas penalaran sintetis. [5]
- **Penalaran Laten:** Model kedalaman rekuren 3,5B meningkatkan penalaran hingga beban komputasi setara 50B parameter [6]; keluarga Ouro 1,4B dan 2,6B menyamai model hingga 12B. [7]

| Arah Riset | Temuan | Sumber |
|---|---|---|
| **Loop sebagai Optimizer** | Transisi loop dipandang sebagai pembaruan gradien lokal; OperLoop menurunkan loss pelatihan | [8] |
| **Keselamatan per Kedalaman** | Keberhasilan [Jailbreak](Jailbreak.md) dapat naik di kedalaman lebih besar; [SafeBridge](SafeBridge.md) menguranginya | [9] |

> **⚠️ Batasan / Risiko**
>
> Penyelarasan keselamatan pada satu kedalaman tidak otomatis berlaku di kedalaman lain [9], dan ACT hanya memberi sedikit manfaat pada pemodelan bahasa tingkat karakter. [2]

---

## Contoh / Penerapan

- **Komputasi Saat Uji:** Menambah jumlah loop saat inferensi untuk soal yang lebih sulit. [6][7]
- **Di Wiki Ini:** Dirujuk oleh [Jailbreak](Jailbreak.md) dan [Riset AI arXiv 1-28 Oktober 2026](Riset%20AI%20arXiv%201-28%20Oktober%202026.md); baca juga [SafeBridge](SafeBridge.md).

---

## Keterkaitan Konsep

- **Induk:** [Large Language Model](Large%20Language%20Model.md)
- **Terkait:** [SafeBridge](SafeBridge.md), [Transformer](Transformer.md)

---

## Sumber

- **[1]:** [Universal Transformers](https://arxiv.org/abs/1807.03819) — Transformer rekuren paralel dengan penghentian dinamis per posisi, ICLR 2019.
- **[2]:** [Adaptive Computation Time for Recurrent Neural Networks](https://arxiv.org/abs/1603.08983) — RNN belajar menentukan jumlah langkah komputasi per input.
- **[3]:** [ALBERT](https://arxiv.org/abs/1909.11942) — Teknik pengurangan parameter, termasuk berbagi parameter antarlapisan, untuk BERT.
- **[4]:** [Looped Transformers as Programmable Computers](https://arxiv.org/abs/2301.13196) — Transformer 13 lapis yang diulang meniru komputer set instruksi kecil dan kalkulator.
- **[5]:** [Reasoning with Latent Thoughts: On the Power of Looped Transformers](https://arxiv.org/abs/2502.17416) — Model k lapis yang diulang L kali hampir menyamai model kL lapis (ICLR 2025).
- **[6]:** [Scaling up Test-Time Compute with Latent Reasoning](https://arxiv.org/abs/2502.05171) — Model kedalaman rekuren 3,5B yang dilatih 800 miliar token.
- **[7]:** [Scaling Latent Reasoning via Looped Language Models](https://arxiv.org/abs/2510.25741) — Keluarga Ouro 1,4B dan 2,6B dilatih 7,7 triliun token, menyamai model hingga 12B.
- **[8]:** [Looped Transformers as Optimizers](https://arxiv.org/abs/2609.37379v1) — Transisi loop sebagai pembaruan gradien lokal dan metode OperLoop.
- **[9]:** [Safe at One Loop, Risky at Another](https://arxiv.org/abs/2610.10625v2) — Keselamatan LoopLM berbeda antarkedalaman; SafeBridge menyelaraskannya.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
