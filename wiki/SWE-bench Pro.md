---
layout: default
title: "SWE-bench Pro"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# SWE-bench Pro

*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> [Benchmark](Benchmark.md) 1.865 masalah perangkat lunak realistis tingkat perusahaan untuk [Coding Agent](Coding%20Agent.md). SWE-bench Pro dirancang lebih sulit dan lebih tahan kontaminasi daripada SWE-bench asli.

---

## Poin Utama

- **Skala:** 1.865 masalah dari 41 repositori aktif, dibagi menjadi 11 repositori publik, 12 held-out, dan 18 komersial. [1]
- **Papan Peringkat:** Leaderboard resmi Scale membandingkan tingkat penyelesaian model pada subset publik. [2]
- **Pendahulu:** SWE-bench asli memuat 2.294 isu GitHub nyata dari 12 repositori Python. [3]
- **Mitigasi:** SatisFix menaikkan Pass@1 rata-rata 7,06% pada subset sulit SWE-bench Pro. [4]

| Benchmark Terkait | Temuan | Sumber |
|---|---|---|
| **DeepSWE** | 113 tugas orisinal jangka panjang | [5] |
| **SWE-bench Multimodal** | 617 tugas dari 17 pustaka JavaScript | [6] |
| **SWE-agent** | Antarmuka agen-komputer, 12,5% pass@1 di SWE-bench | [7] |
| **Repeated Sampling** | SWE-bench Lite naik dari 15,9% ke 56% dengan 250 sampel | [8] |

> **⚠️ Batasan / Risiko**
>
> Angka papan peringkat berubah cepat dan bergantung pada scaffold agen; bandingkan hanya hasil dengan pengaturan yang sama. [2][7]

---

## Contoh / Penerapan

- **Evaluasi Coding Agent:** Dipakai untuk menguji metode seperti [SatisFix](SatisFix.md) pada tugas sulit. [4]
- **Di Wiki Ini:** Dirujuk oleh [Benchmark](Benchmark.md) dan [Eliciting and Mitigating Specification Satisficing in Coding Agents](Eliciting%20and%20Mitigating%20Specification%20Satisficing%20in%20Coding%20Agents.md); baca juga [DeepSWE](DeepSWE.md).

---

## Keterkaitan Konsep

- **Induk:** [Benchmark](Benchmark.md)
- **Terkait:** [DeepSWE](DeepSWE.md), [Programming](Programming.md)

---

## Sumber

- **[1]:** [SWE-Bench Pro](https://arxiv.org/abs/2509.16941v2) — 1.865 masalah perangkat lunak tingkat perusahaan.
- **[2]:** [SWE-Bench Pro Leaderboard](https://labs.scale.com/leaderboard/swe_bench_pro_public) — Papan peringkat resmi Scale.
- **[3]:** [SWE-bench](https://arxiv.org/abs/2310.06770) — Isu GitHub nyata.
- **[4]:** [Eliciting and Mitigating Specification Satisficing in Coding Agents](https://arxiv.org/abs/2611.16289) — SatisFix.
- **[5]:** [DeepSWE](https://arxiv.org/abs/2607.07946v1) — Tugas rekayasa perangkat lunak orisinal jangka panjang.
- **[6]:** [SWE-bench Multimodal](https://arxiv.org/abs/2410.03859) — Domain perangkat lunak visual.
- **[7]:** [SWE-agent](https://arxiv.org/abs/2405.15793) — Antarmuka agen-komputer.
- **[8]:** [Large Language Monkeys](https://arxiv.org/abs/2407.21787) — Penskalaan compute inferensi dengan sampling berulang.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
