---
layout: default
title: "Self-Correction"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# Self-Correction

*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Kemampuan [Large Language Model](Large%20Language%20Model.md) mengevaluasi dan merevisi keluaran awalnya sendiri untuk meningkatkan ketepatan. Efektivitasnya sangat bergantung pada keberadaan umpan balik eksternal dibandingkan koreksi intrinsik semata.

---

## Poin Utama

- **Batas Koreksi Intrinsik:** Tanpa umpan balik eksternal (seperti tes, kompiler, atau alat), LLM kesulitan memperbaiki penalaran secara intrinsik dan kinerjanya justru bisa menurun.
- **Refinemen Iteratif:** Pendekatan seperti Self-Refine menggilir generasi, umpan balik mandiri, dan penyempurnaan berulang pada tugas terstruktur maupun penulisan.
- **Pelatihan RL (SCoRe):** Pembelajaran penguatan multi-giliran (*multi-turn RL*) dapat melatih perilaku koreksi diri lebih efektif daripada penyetelan terawasi standar.
- **Bias pada Coding Agent:** Metode koreksi diri biasa cenderung memihak pilihan awal agen pada kasus [Specification Satisficing](Specification%20Satisficing.md), sehingga membutuhkan verifikasi eksplisit seperti [SatisFix](SatisFix.md).

> **⚠️ Batasan / Risiko**
>
> Tanpa verifikator objektif, koreksi diri dapat mengubah jawaban yang semula benar menjadi salah akibat bias konfirmasi atau perintah refleksi yang keliru.

---

## Contoh / Penerapan

- **Coding & Penalaran:** Paling efektif saat dipasangkan dengan hasil uji unit, linter, atau pesan galat dari [Agent Harness](Agent%20Harness.md) pada [Coding Agent](Coding%20Agent.md) dan [Reasoning Model](Reasoning%20Model.md).
- **Di Wiki Ini:** Dirujuk oleh [Eliciting and Mitigating Specification Satisficing in Coding Agents](Eliciting%20and%20Mitigating%20Specification%20Satisficing%20in%20Coding%20Agents.md), [Self-Evolving Memory](Self-Evolving%20Memory.md), dan [SatisFix](SatisFix.md).

---

## Keterkaitan Konsep

- **Induk:** [Large Language Model](Large%20Language%20Model.md)
- **Terkait:** [Reasoning Model](Reasoning%20Model.md), [SatisFix](SatisFix.md), [Specification Satisficing](Specification%20Satisficing.md)

---

## Sumber

- **Makalah:** [Large Language Models Cannot Self-Correct Reasoning Yet](https://arxiv.org/abs/2310.01798v2) — Menunjukkan LLM belum mampu mengoreksi penalaran sendiri tanpa umpan balik eksternal, bahkan dapat memperburuk jawaban.
- **Makalah:** [Self-Refine: Iterative Refinement with Self-Feedback](https://arxiv.org/abs/2303.17651) — Self-Refine memperbaiki keluaran LLM secara iteratif dengan umpan balik dari model yang sama.
- **Makalah:** [Training Language Models to Self-Correct via Reinforcement Learning (SCoRe)](https://arxiv.org/abs/2409.12917) — SCoRe melatih kemampuan koreksi diri dengan RL multi-giliran memakai data buatan model sendiri.
- **Survei:** [Automatically Correcting Large Language Models: Surveying the Landscape](https://arxiv.org/abs/2308.03188) — Survei strategi koreksi otomatis LLM berdasarkan sumber umpan balik dan waktu koreksi.
- **Makalah:** [Eliciting and Mitigating Specification Satisficing in Coding Agents](https://arxiv.org/abs/2611.16289) — Mendefinisikan specification satisficing pada coding agent dan mengusulkan SatisFix untuk menguranginya.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
