---
layout: default
title: "SatisFix"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# SatisFix

*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Metode mitigasi [Specification Satisficing](Specification%20Satisficing.md) yang memandu [Coding Agent](Coding%20Agent.md) melaporkan opsi solusi beserta alasannya, lalu memverifikasi setiap opsi terhadap deskripsi tugas asli. Pendekatan ini mengatasi bias metode [Self-Correction](Self-Correction.md) biasa terhadap pilihan awal agen.

---

## Poin Utama

- **Mekanisme Dua Tahap:** Agen diminta memaparkan kandidat pilihan serta rasionalnya secara eksplisit, lalu memeriksa kepatuhan tiap kandidat langsung terhadap syarat tugas.
- **Peningkatan di DeepSWE:** Menaikkan Pass@1 agen dasar rata-rata 5,09% pada [DeepSWE](DeepSWE.md) dan mengungguli baseline terbaik sebesar 3,98%.
- **Peningkatan di SWE-bench Pro:** Menaikkan Pass@1 rata-rata 7,06% pada subset sulit [SWE-bench Pro](SWE-bench%20Pro.md).
- **Cakupan Uji:** Dievaluasi lintas lima [Large Language Model](Large%20Language%20Model.md) dan dua kerangka agen berbeda untuk memastikan generalisasi lintas harness.

> **⚠️ Batasan / Risiko**
>
> Penambahan tahap pelaporan dan verifikasi pilihan menambah langkah [Inference](Inference.md) dan bergantung pada kejelasan deskripsi spesifikasi tugas awal.

---

## Contoh / Penerapan

- **Audit Solusi Coding Agent:** Cocok dipasang sebagai gerbang pemeriksaan sebelum patch final dikirimkan agar agen tidak mengambil jalan pintas yang menyimpang dari spesifikasi.
- **Di Wiki Ini:** Dirujuk oleh [Eliciting and Mitigating Specification Satisficing in Coding Agents](Eliciting%20and%20Mitigating%20Specification%20Satisficing%20in%20Coding%20Agents.md); baca juga [Specification Satisficing](Specification%20Satisficing.md) dan [Self-Correction](Self-Correction.md).

---

## Keterkaitan Konsep

- **Induk:** [Specification Satisficing](Specification%20Satisficing.md)
- **Terkait:** [Self-Correction](Self-Correction.md), [Coding Agent](Coding%20Agent.md), [Eliciting and Mitigating Specification Satisficing in Coding Agents](Eliciting%20and%20Mitigating%20Specification%20Satisficing%20in%20Coding%20Agents.md)

---

## Sumber

- **Makalah Utama:** [Eliciting and Mitigating Specification Satisficing in Coding Agents](https://arxiv.org/abs/2611.16289) — Mendefinisikan specification satisficing pada coding agent dan mengusulkan SatisFix untuk menguranginya.
- **Benchmark:** [SWE-bench Pro](https://arxiv.org/abs/2509.16941v2) — SWE-Bench Pro: 1.865 masalah perangkat lunak tingkat perusahaan dari 41 repositori aktif.
- **Benchmark:** [DeepSWE](https://arxiv.org/abs/2607.07946v1) — DeepSWE: benchmark 113 tugas rekayasa perangkat lunak orisinal jangka panjang untuk menghindari kontaminasi data GitHub.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
