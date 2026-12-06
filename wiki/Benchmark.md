---
layout: default
title: "Benchmark"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# Benchmark

*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Uji terstandar yang dirancang untuk mengukur, mendiagnosis, dan membandingkan kinerja sistem AI—khususnya [Large Language Model](Large%20Language%20Model.md) dan [AI Agent](AI%20Agent.md)—secara objektif pada ragam tugas. Evolusinya bergerak dari uji pengetahuan statis menuju evaluasi holistik multi-metrik, pemecahan masalah rekayasa nyata, hingga tolok ukur dinamis.

---

## Poin Utama

- **Evaluasi Multitugas & Holistik:** [MMLU](MMLU.md) menguji akurasi pengetahuan lintas 57 bidang, BIG-bench memetakan kemampuan baru seiring skala model, dan [HELM](HELM.md) mengukur 7 metrik pada 16 skenario inti (termasuk akurasi, bias, dan efisiensi) demi transparansi.
- **Penalaran & Pemrograman:** *HumanEval* mengukur kebenaran fungsional sintesis program Python dari *docstring*, sedangkan *GSM8K* menyediakan 8,5 ribu soal cerita matematika sekolah dasar untuk menguji penalaran matematis multi-langkah.
- **Evaluasi Agen & Rekayasa Nyata:** *SWE-bench* menghimpun 2.294 masalah GitHub nyata, diperluas oleh [SWE-bench Pro](SWE-bench%20Pro.md) (1.865 masalah tingkat perusahaan dari 41 repositori) dan [ShellBench](ShellBench.md) (100 tugas harian) untuk menilai [Coding Agent](Coding%20Agent.md) dan agen otonom.
- **Tolok Ukur Dinamis:** *Dynabench* memakai pembuatan dataset berbasis *human-and-model-in-the-loop* agar soal baru terus menantang model dan tidak cepat usang.

| Benchmark | Fokus Evaluasi | Skala / Karakteristik |
|---|---|---|
| [MMLU](MMLU.md) | Pengetahuan & pemahaman multitugas | 57 bidang, dari matematika dasar hingga hukum |
| HumanEval | Sintesis kode Python | Kebenaran fungsional program dari *docstring* |
| GSM8K | Penalaran matematika multi-langkah | 8,5 ribu soal cerita matematika sekolah dasar |
| SWE-bench / [SWE-bench Pro](SWE-bench%20Pro.md) | Rekayasa perangkat lunak nyata | 2.294 isu GitHub / 1.865 masalah tingkat perusahaan |
| [HELM](HELM.md) | Evaluasi holistik multi-metrik | 7 metrik pada 16 skenario inti (akurasi, bias, efisiensi) |

> **⚠️ Batasan / Risiko**
>
> Tolok ukur statis rentan terhadap kontaminasi data latih, saturasi skor yang cepat saat model makin besar, serta [Goodhart Law](Goodhart%20Law.md) ketika optimasi skor benchmark menggantikan perbaikan kemampuan dunia nyata.

---

## Contoh / Penerapan

- **Diagnostik Penalaran & Kode:** *HumanEval* digunakan sejak evaluasi Codex (28,8% vs 0% GPT-3) dan *GSM8K* menjadi standar pembanding teknik seperti [Chain-of-Thought](Chain-of-Thought.md).
- **Evaluasi Agen:** [ShellBench](ShellBench.md) membandingkan konfigurasi model dan harness pada tugas sehari-hari, sedangkan [SWE-bench Pro](SWE-bench%20Pro.md) menilai ketangguhan agen pada repositori perusahaan.
- **Pembaruan Dataset Berkelanjutan:** Platform *Dynabench* melibatkan anotator manusia untuk menyusun contoh yang masih mengecoh model mutakhir.

---

## Keterkaitan Konsep

- **Induk:** [Artificial Intelligence](Artificial%20Intelligence.md)
- **Terkait:** [LLM Judge](LLM%20Judge.md), [ShellBench](ShellBench.md), [Large Language Model](Large%20Language%20Model.md), [Goodhart Law](Goodhart%20Law.md)

---

## Sumber

- **[1]:** [Language model benchmark (Wikipedia)](https://en.wikipedia.org/wiki/Language_model_benchmark) — Ensiklopedia tentang uji standar untuk membandingkan kemampuan model bahasa dalam pemahaman, pembangkitan, dan penalaran.
- **[2]:** [Measuring Massive Multitask Language Understanding](https://arxiv.org/abs/2009.03300) — MMLU: uji akurasi multitugas pada 57 bidang, dari matematika dasar hingga hukum.
- **[3]:** [Holistic Evaluation of Language Models](https://arxiv.org/abs/2211.09110) — HELM: evaluasi holistik model bahasa lintas skenario dan metrik demi transparansi.
- **[4]:** [ShellBench](https://arxiv.org/html/2611.32946v1) — ShellBench: 100 tugas harian dari lebih dari 10 juta permintaan pengguna untuk membandingkan konfigurasi model dan harness agen.
- **[5]:** [SWE-Bench Pro](https://arxiv.org/abs/2509.16941v2) — SWE-Bench Pro: 1.865 masalah perangkat lunak tingkat perusahaan dari 41 repositori aktif.
- **[6]:** [Evaluating Large Language Models Trained on Code](https://arxiv.org/abs/2107.03374) — Memperkenalkan Codex dan set evaluasi HumanEval untuk mengukur kebenaran fungsional sintesis program Python dari docstring.
- **[7]:** [Training Verifiers to Solve Math Word Problems](https://arxiv.org/abs/2110.14168) — Memperkenalkan GSM8K, dataset 8,5 ribu soal cerita matematika sekolah dasar untuk mendiagnosis penalaran matematis multi-langkah.
- **[8]:** [SWE-bench: Can Language Models Resolve Real-World GitHub Issues?](https://arxiv.org/abs/2310.06770) — Kerangka evaluasi berisi 2.294 masalah rekayasa perangkat lunak yang diambil dari isu GitHub nyata.
- **[9]:** [Beyond the Imitation Game: Quantifying and extrapolating the capabilities of language models](https://arxiv.org/abs/2206.04615) — BIG-bench: tolok ukur kolaboratif untuk mengukur dan mengekstrapolasi kemampuan kuantitatif maupun kualitatif model bahasa seiring skala.
- **[10]:** [Dynabench: Rethinking Benchmarking in NLP](https://arxiv.org/abs/2104.14337) — Platform sumber terbuka untuk pembuatan dataset dan tolok ukur dinamis berbasis human-and-model-in-the-loop guna mengatasi saturasi benchmark statis.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
