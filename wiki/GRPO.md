---
layout: default
title: "GRPO"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# GRPO

*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Group Relative Policy Optimization, varian [Proximal Policy Optimization](Proximal%20Policy%20Optimization.md) yang diperkenalkan bersama DeepSeekMath untuk meningkatkan penalaran matematis sambil menghemat memori PPO. GRPO menjadi dasar banyak resep pelatihan penalaran berbasis [Reinforcement Learning](Reinforcement%20Learning.md).

---

## Poin Utama

- **Asal:** DeepSeekMath 7B, dilatih lanjut dengan 120 miliar token matematika lalu GRPO, mencapai 51,7% di MATH dan 60,9% dengan self-consistency 64 sampel. [1]
- **Turunan dari PPO:** PPO memungkinkan beberapa epoch pembaruan minibatch per sampel data [2]; PPO klasik bergantung pada estimasi keunggulan seperti GAE dan jaringan nilai. [3]
- **Penalaran Murni RL:** DeepSeek-R1 menunjukkan kemampuan penalaran dapat dipicu lewat RL murni tanpa trajektori penalaran berlabel manusia. [4]
- **Bias Panjang:** GRPO memiliki bias optimasi yang menggelembungkan panjang jawaban, terutama jawaban salah; Dr. GRPO menghapusnya. [5]

| Varian / Alternatif | Gagasan | Sumber |
|---|---|---|
| **DAPO** | Decoupled clip dan sampling dinamis; 50 poin AIME 2024 dengan Qwen2.5-32B | [6] |
| **Dr. GRPO** | Menghapus bias panjang; resep R1-Zero 7B mencapai 43,3% AIME 2024 | [5] |
| **RLOO / REINFORCE** | Banyak komponen PPO tidak diperlukan untuk RLHF | [7] |
| **GEPA** | Optimasi prompt reflektif melampaui GRPO dengan rollout hingga 35 kali lebih sedikit | [8] |

> **⚠️ Batasan / Risiko**
>
> RL berbasis GRPO membutuhkan banyak rollout [8], dan contoh pelatihan Qwen2.5-0.5B di 8 GPU dengan TRL memakan sekitar satu hari. [9]

---

## Contoh / Penerapan

- **Pustaka Siap Pakai:** Hugging Face TRL menyediakan `GRPOTrainer` untuk melatih model bahasa dengan GRPO. [9]
- **Di Wiki Ini:** Dirujuk oleh [MedPACT](MedPACT.md) dan [Reinforcement Learning](Reinforcement%20Learning.md); baca juga [Proximal Policy Optimization](Proximal%20Policy%20Optimization.md).

---

## Keterkaitan Konsep

- **Induk:** [Reinforcement Learning](Reinforcement%20Learning.md)
- **Terkait:** [Proximal Policy Optimization](Proximal%20Policy%20Optimization.md), [Reasoning Model](Reasoning%20Model.md), [GEPA](GEPA.md)

---

## Sumber

- **[1]:** [DeepSeekMath](https://arxiv.org/abs/2402.03300v3) — DeepSeekMath 7B mencapai 51,7% di MATH dan memperkenalkan GRPO, varian PPO yang menghemat memori.
- **[2]:** [Proximal Policy Optimization Algorithms](https://arxiv.org/abs/1707.06347) — PPO, metode policy gradient yang memungkinkan beberapa epoch pembaruan minibatch dan lebih sederhana daripada TRPO.
- **[3]:** [High-Dimensional Continuous Control Using Generalized Advantage Estimation](https://arxiv.org/abs/1506.02438) — GAE, estimator keunggulan berbobot eksponensial yang menurunkan varians, dipadukan dengan jaringan nilai.
- **[4]:** [DeepSeek-R1](https://arxiv.org/abs/2501.12948) — Kemampuan penalaran LLM dapat dipicu lewat RL murni tanpa trajektori penalaran berlabel manusia.
- **[5]:** [Understanding R1-Zero-Like Training: A Critical Perspective](https://arxiv.org/abs/2503.20783) — Mengungkap bias panjang pada GRPO dan mengusulkan Dr. GRPO; resep minimalis 7B mencapai 43,3% di AIME 2024.
- **[6]:** [DAPO: An Open-Source LLM Reinforcement Learning System at Scale](https://arxiv.org/abs/2503.14476) — Sistem RL skala besar sumber terbuka yang mencapai 50 poin AIME 2024 dengan basis Qwen2.5-32B.
- **[7]:** [Back to Basics: Revisiting REINFORCE Style Optimization for Learning from Human Feedback in LLMs](https://arxiv.org/abs/2402.14740) — Varian REINFORCE yang lebih sederhana melampaui PPO, DPO, dan RAFT untuk RLHF.
- **[8]:** [GEPA](https://arxiv.org/abs/2507.19457v2) — Optimasi prompt reflektif yang melampaui GRPO rata-rata 6% dengan rollout jauh lebih sedikit.
- **[9]:** [GRPO Trainer (Hugging Face TRL)](https://huggingface.co/docs/trl/main/en/grpo_trainer) — Dokumentasi resmi pelatihan GRPO dalam pustaka TRL dari Hugging Face.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
