---
layout: default
title: "BELT"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# BELT

*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> BELief-based Termination, metode penghentian dini untuk [Reasoning Model](Reasoning%20Model.md) yang memisahkan prediksi hasil dari kontrol berhenti. Terkait dengan [Inference](Inference.md).

---

## Poin Utama

- **Cara Kerja:** Mempelajari keyakinan tentang jawaban kini dan mendatang dari hidden state LLM beku.
- **Hasil:** Memangkas token 41% pada Qwen3-1.7B dan 51% pada OLMo-3-7B-Think tanpa kehilangan akurasi.
- **Kaitan:** Lihat [Inference](Inference.md) dan [Chain-of-Thought](Chain-of-Thought.md).
- **Konteks:** Penghentian dini termasuk strategi penalaran efisien untuk mengurangi overthinking pada [Reasoning Model](Reasoning%20Model.md).

---

## Contoh / Penerapan

- **Di Wiki Ini:** Dirujuk oleh [Reasoning Model](Reasoning%20Model.md); baca juga [Inference](Inference.md).

---

## Keterkaitan Konsep

- **Induk:** [Reasoning Model](Reasoning%20Model.md)
- **Terkait:** [Inference](Inference.md), [Chain-of-Thought](Chain-of-Thought.md)

---

## Sumber

- **Makalah:** [Same Beliefs, Different Policies](https://arxiv.org/abs/2610.30450v2) — Memperlakukan kapan berhenti bernalar sebagai masalah metareasoning dan memisahkan prediksi hasil dari kebijakan berhenti.
- **Konteks:** [Do NOT Think That Much for 2+3=?](https://arxiv.org/abs/2412.21187v2) — Mengkaji overthinking pada model mirip o1 yang menghabiskan komputasi berlebih untuk soal sederhana.
- **Survei:** [Stop Overthinking: A Survey on Efficient Reasoning for LLMs](https://arxiv.org/abs/2503.16419) — Survei metode penalaran efisien untuk mengurangi overthinking pada model penalaran besar.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
