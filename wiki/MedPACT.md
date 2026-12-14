---
layout: default
title: "MedPACT"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# MedPACT

*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> MedPACT adalah kerangka [Agentic Reinforcement Learning](Agentic%20Reinforcement%20Learning.md) untuk [Medical Visual Question Answering](Medical%20Visual%20Question%20Answering.md) yang mempelajari observasi selektif. Ia memberi kredit langsung dan prospektif pada tiap pemanggilan alat, dibangun di atas [GRPO](GRPO.md).

---

## Poin Utama

- **Masalah:** Reward jawaban akhir tidak menunjukkan observasi mana yang mendukung jawaban atau memandu pemeriksaan berikutnya. [1]
- **Metode:** Kredit langsung (dukungan jawaban) dan prospektif (panduan langkah berikutnya) digabung dalam GRPO dan diberikan pada token [tool-call](Tool%20Calling.md). [1]
- **Evaluasi:** Pada backbone 4B dan 8B di enam benchmark VQA medis, akurasi membaik dan biaya inferensi turun; abstrak tidak menyebut angka. [1]
- **Fondasi:** GRPO diperkenalkan bersama DeepSeekMath [2]; RL agentik berbeda dari RL LLM satu langkah karena berbentuk POMDP. [3]

| Konteks | Temuan | Sumber |
|---|---|---|
| **Kredit Agen** | GiGPO unggul lebih dari 12% di ALFWorld dan 9% di WebShop atas GRPO | [4] |
| **Survei VQA Medis** | Dataset, pendekatan, dan tantangan VQA medis | [5] |
| **Dataset Klinis** | PMC-VQA 227 ribu pasangan; PathVQA 32.799 pertanyaan; SLAKE dwibahasa | [6][7][8] |
| **Asisten Biomedis** | LLaVA-Med dilatih kurang dari 15 jam | [9] |

> **⚠️ Batasan / Risiko**
>
> Abstrak MedPACT tidak melaporkan angka akurasi atau penghematan biaya, sehingga besar perbaikannya perlu dicek di isi makalah. [1]

---

## Contoh / Penerapan

- **Pemeriksaan Citra Bertahap:** Agen memilih bagian gambar yang perlu diamati sebelum menjawab. [1]
- **Di Wiki Ini:** Baca juga [Medical Visual Question Answering](Medical%20Visual%20Question%20Answering.md) dan [Credit Assignment](Credit%20Assignment.md).

---

## Keterkaitan Konsep

- **Induk:** [Reinforcement Learning](Reinforcement%20Learning.md)
- **Terkait:** [Credit Assignment](Credit%20Assignment.md), [Vision-Language Model](Vision-Language%20Model.md), [AI Agent](AI%20Agent.md)

---

## Sumber

- **[1]:** [Agentic Reinforcement Learning with Immediate and Prospective Credit Assignment for Medical Visual Reasoning](https://arxiv.org/abs/2611.33777) — MedPACT melatih observasi selektif dengan kredit langsung dan prospektif di atas GRPO.
- **[2]:** [DeepSeekMath (GRPO)](https://arxiv.org/abs/2402.03300) — Memperkenalkan GRPO dan pretraining lanjutan dengan 120 miliar token matematika.
- **[3]:** [The Landscape of Agentic Reinforcement Learning for LLMs: A Survey](https://arxiv.org/abs/2509.02547v5) — Survei lebih dari 500 karya yang membedakan RL agentik (POMDP) dari RL LLM satu langkah.
- **[4]:** [Group-in-Group Policy Optimization for LLM Agent Training](https://arxiv.org/abs/2505.10978) — GiGPO memberi kredit tingkat langkah, unggul lebih dari 12% di ALFWorld atas GRPO.
- **[5]:** [Medical Visual Question Answering: A Survey](https://arxiv.org/abs/2111.10056v3) — Survei dataset, metode, dan tantangan VQA medis.
- **[6]:** [PMC-VQA](https://arxiv.org/abs/2305.10415) — Dataset 227 ribu pasangan tanya-jawab atas 149 ribu gambar medis.
- **[7]:** [PathVQA](https://arxiv.org/abs/2003.10286) — 32.799 pertanyaan atas 4.998 gambar patologi.
- **[8]:** [SLAKE](https://arxiv.org/abs/2102.09542) — Dataset VQA medis dwibahasa berlabel semantik.
- **[9]:** [LLaVA-Med](https://arxiv.org/abs/2306.00890) — Asisten bahasa-visual biomedis yang dilatih dalam sehari.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
