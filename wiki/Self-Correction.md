---
layout: default
title: "Self-Correction"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# Self-Correction

*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Kemampuan [Large Language Model](Large%20Language%20Model.md) mengevaluasi dan merevisi keluarannya sendiri. Efektivitasnya sangat bergantung pada umpan balik eksternal: tanpa itu, koreksi diri intrinsik sering gagal.

---

## Poin Utama

- **Batas Intrinsik:** Tanpa umpan balik eksternal, LLM kesulitan mengoreksi penalaran, dan kinerja kadang turun setelah koreksi diri. [1]
- **Refinemen Iteratif:** Self-Refine menggilir generasi, umpan balik, dan perbaikan tanpa pelatihan, dengan peningkatan rata-rata sekitar 20% absolut pada 7 tugas. [2]
- **Pelatihan RL:** SCoRe memakai RL multi-giliran dan menaikkan koreksi diri 15,6% di MATH dan 9,1% di HumanEval. [3]
- **Umpan Balik Alat:** CRITIC memeriksa dan merevisi keluaran dengan alat seperti pencarian atau interpreter kode. [4]

| Pendekatan | Temuan | Sumber |
|---|---|---|
| **Reflexion** | Refleksi verbal di memori, 91% pass@1 HumanEval | [5] |
| **ConCoRD** | Model NLI dan MaxSAT menaikkan konsistensi | [6] |
| **Survei** | Koreksi saat pelatihan, generasi, dan pasca-hoc | [7] |
| **SatisFix** | Agen melaporkan dan memeriksa pilihan terhadap spesifikasi | [8] |

> **⚠️ Batasan / Risiko**
>
> Tanpa verifikator objektif, koreksi diri dapat mengubah jawaban benar menjadi salah. [1] Umpan balik dari alat atau tes lebih andal. [4]

---

## Contoh / Penerapan

- **Coding & Penalaran:** Paling efektif bila dipasangkan dengan hasil uji, linter, atau pesan galat dari [Agent Harness](Agent%20Harness.md). [4][5]
- **Di Wiki Ini:** Dirujuk oleh [Eliciting and Mitigating Specification Satisficing in Coding Agents](Eliciting%20and%20Mitigating%20Specification%20Satisficing%20in%20Coding%20Agents.md), [Self-Evolving Memory](Self-Evolving%20Memory.md), dan [SatisFix](SatisFix.md).

---

## Keterkaitan Konsep

- **Induk:** [Large Language Model](Large%20Language%20Model.md)
- **Terkait:** [Reasoning Model](Reasoning%20Model.md), [SatisFix](SatisFix.md), [Specification Satisficing](Specification%20Satisficing.md)

---

## Sumber

- **[1]:** [Large Language Models Cannot Self-Correct Reasoning Yet](https://arxiv.org/abs/2310.01798v2) — Batas koreksi diri intrinsik.
- **[2]:** [Self-Refine](https://arxiv.org/abs/2303.17651) — Perbaikan iteratif dengan umpan balik mandiri.
- **[3]:** [Training Language Models to Self-Correct via Reinforcement Learning](https://arxiv.org/abs/2409.12917) — SCoRe.
- **[4]:** [CRITIC](https://arxiv.org/abs/2305.11738) — Koreksi diri dengan kritik berbantuan alat.
- **[5]:** [Reflexion](https://arxiv.org/abs/2303.11366) — Agen bahasa dengan RL verbal.
- **[6]:** [Enhancing Self-Consistency and Performance of Pre-Trained Language Models through Natural Language Inference](https://arxiv.org/abs/2211.11875) — ConCoRD.
- **[7]:** [Automatically Correcting Large Language Models](https://arxiv.org/abs/2308.03188) — Survei strategi koreksi otomatis.
- **[8]:** [Eliciting and Mitigating Specification Satisficing in Coding Agents](https://arxiv.org/abs/2611.16289) — SatisFix.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
