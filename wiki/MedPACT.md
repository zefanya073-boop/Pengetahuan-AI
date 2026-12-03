---
layout: default
title: "MedPACT"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# MedPACT

*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> MedPACT adalah kerangka [Agentic Reinforcement Learning](Agentic%20Reinforcement%20Learning.md) untuk [Medical Visual Question Answering](Medical%20Visual%20Question%20Answering.md) yang mempelajari observasi selektif.

---

## Poin Utama

- **Masalah:** Reward jawaban akhir tidak menunjukkan observasi mana yang mendukung jawaban atau memandu pemeriksaan berikutnya.
- **Metode:** Kredit langsung (dukungan jawaban) dan prospektif (panduan langkah berikutnya) digabung dalam [GRPO](GRPO.md) dan diberikan pada token [tool-call](Tool%20Calling.md).
- **Estimator:** Tindakan berikutnya dari observasi asli dan alternatif padanan dibandingkan dalam riwayat yang sama; estimasi kredit hanya dilakukan saat pelatihan.

---

## Contoh / Penerapan

- **Evaluasi:** Pada backbone 4B dan 8B di enam [benchmark](Benchmark.md), akurasi membaik, generalisasi [Out-Of-Distribution](Out-Of-Distribution.md) kuat, dan biaya inferensi jauh lebih rendah (angka tidak disebut di abstrak).
- **Fondasi Algoritma:** Memanfaatkan pembaruan kebijakan [GRPO](GRPO.md) dalam paradigma [Agentic Reinforcement Learning](Agentic%20Reinforcement%20Learning.md).

---

## Keterkaitan Konsep

- **Induk:** [Reinforcement Learning](Reinforcement%20Learning.md)
- **Terkait:** [Credit Assignment](Credit%20Assignment.md), [Vision-Language Model](Vision-Language%20Model.md), [AI Agent](AI%20Agent.md)

---

## Sumber

- **Makalah:** [Agentic Reinforcement Learning with Immediate and Prospective Credit Assignment for Medical Visual Reasoning](https://arxiv.org/abs/2611.33777) — MedPACT melatih kebijakan observasi selektif untuk VQA medis dengan kredit langsung dan prospektif.
- **Konteks:** [Medical Visual Question Answering: A Survey](https://arxiv.org/abs/2111.10056v3) — Survei VQA medis: dataset, metode, dan tantangan menjawab pertanyaan klinis atas citra medis.
- **Algoritma:** [DeepSeekMath (GRPO)](https://arxiv.org/abs/2402.03300) — DeepSeekMath memperkenalkan GRPO dan pretraining lanjutan dengan 120 miliar token matematika.
- **Survei:** [The Landscape of Agentic Reinforcement Learning for LLMs: A Survey](https://arxiv.org/abs/2509.02547v5) — Survei yang membedakan RL agentik dari RL LLM satu langkah dengan merumuskan LLM sebagai agen pengambil keputusan dalam MDP.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
