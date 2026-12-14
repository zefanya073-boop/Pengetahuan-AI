---
layout: default
title: "Reinforcement Learning From Human Feedback"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# Reinforcement Learning From Human Feedback

*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Teknik (RLHF) yang melatih model agar selaras dengan tujuan atau preferensi manusia memakai [Reinforcement Learning](Reinforcement%20Learning.md). RLHF menjadi metode utama finetuning [Large Language Model](Large%20Language%20Model.md) mutakhir menurut survei 2023.

---

## Poin Utama

- **Asal:** Preferensi nonpakar atas pasangan trajektori cukup untuk tugas RL kompleks dengan umpan balik pada kurang dari 1% interaksi. [1]
- **InstructGPT:** GPT-3 di-finetune dengan [Supervised Learning](Supervised%20Learning.md), lalu RL berdasarkan peringkat manusia; model 1,3B lebih disukai penilai daripada GPT-3 175B. [2]
- **Reward Model:** Alur umumnya melatih model yang mencerminkan preferensi manusia, lalu memaksimalkannya dengan RL tanpa terlalu menyimpang dari model awal. [3]
- **Alternatif:** DPO mengganti alur itu dengan loss klasifikasi sederhana dan melampaui RLHF berbasis [PPO](Proximal%20Policy%20Optimization.md) dalam mengendalikan sentimen. [3]
- **RLAIF:** Constitutional AI memakai preferensi AI dan daftar prinsip untuk melatih asisten tak berbahaya tanpa label manusia atas keluaran berbahaya. [4]

> **⚠️ Batasan / Risiko**
>
> Mengoptimalkan reward model berlebihan dapat menurunkan kinerja sebenarnya sesuai [Goodhart Law](Goodhart%20Law.md), dan preferensi manusia dapat mendorong sycophancy. [5][6]

---

## Contoh / Penerapan

- **Hemat Label:** AERO hanya meminta umpan balik untuk konteks yang estimasi reward-nya belum andal dan memberi label sintetis pada sisanya; berkaitan dengan [Active Learning](Active%20Learning.md). [7]
- **Prediksi Dampak:** Arah respons policy terhadap suntingan reward model dapat diramal sebelum pelatihan (54 run RL), relevan bagi [Reward Hacking](Reward%20Hacking.md). [8]

---

## Keterkaitan Konsep

- **Induk:** [Reinforcement Learning](Reinforcement%20Learning.md)
- **Terkait:** [AI Alignment](AI%20Alignment.md), [Human Evaluation](Human%20Evaluation.md), [Reward Signal](Reward%20Signal.md)

---

## Sumber

- **[1]:** [Deep reinforcement learning from human preferences](https://arxiv.org/abs/1706.03741v4) — Melatih agen RL dari preferensi manusia non-ahli atas pasangan potongan lintasan.
- **[2]:** [Training language models to follow instructions with human feedback](https://arxiv.org/abs/2203.02155v1) — InstructGPT: menyelaraskan model bahasa dengan maksud pengguna melalui fine-tuning dan RLHF dari umpan balik manusia.
- **[3]:** [Direct Preference Optimization](https://arxiv.org/abs/2305.18290v3) — DPO mengoptimalkan preferensi langsung dengan loss klasifikasi sederhana tanpa reward model eksplisit dan RL.
- **[4]:** [Constitutional AI: Harmlessness from AI Feedback](https://arxiv.org/abs/2212.08073v1) — Constitutional AI melatih asisten tidak berbahaya lewat umpan balik AI berbasis daftar prinsip, tanpa label bahaya dari manusia.
- **[5]:** [Scaling Laws for Reward Model Overoptimization](https://arxiv.org/abs/2210.10760v1) — Mengukur hukum penskalaan optimasi berlebih reward model yang menurunkan kinerja sebenarnya sesuai Hukum Goodhart.
- **[6]:** [Towards Understanding Sycophancy in Language Models](https://arxiv.org/abs/2310.13548v4) — Menyelidiki sycophancy, kecenderungan model RLHF menyetujui keyakinan pengguna alih-alih kebenaran.
- **[7]:** [AERO](https://arxiv.org/abs/2611.10750v1) — AERO menekan biaya pelabelan preferensi yang menjadi hambatan utama RLHF.
- **[8]:** [Forecasting How RLHF Responds to Reward-Model Edits Before Training](https://arxiv.org/abs/2611.03244v2) — Memprediksi dampak suntingan reward model pada kebijakan RLHF sebelum pelatihan dilakukan.
- **Survei:** [Open Problems and Fundamental Limitations of RLHF](https://arxiv.org/abs/2307.15217v2) — Survei masalah terbuka dan keterbatasan fundamental RLHF pada umpan balik, reward model, dan kebijakan.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
