---
layout: default
title: "GRPO"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# GRPO

*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Group Relative Policy Optimization, algoritma [Reinforcement Learning](Reinforcement%20Learning.md) yang diperkenalkan bersama DeepSeekMath. Terkait dengan [Proximal Policy Optimization](Proximal%20Policy%20Optimization.md).

---

## Poin Utama

- **Hasil:** DeepSeekMath 7B mencapai 51,7% pada MATH.
- **Biaya:** Metode semacam ini kerap membutuhkan ribuan rollout, alasan yang diajukan [GEPA](GEPA.md).
- **Kaitan:** Lihat [Proximal Policy Optimization](Proximal%20Policy%20Optimization.md).
- **Tanpa Critic:** GRPO menaksir baseline dari rata-rata reward sekelompok jawaban, sehingga tidak perlu model nilai terpisah; DeepSeek-R1 memakainya untuk melatih penalaran.

---

## Contoh / Penerapan

- **Di Wiki Ini:** Dirujuk oleh [MedPACT](MedPACT.md) dan [Reinforcement Learning](Reinforcement%20Learning.md); baca juga [Proximal Policy Optimization](Proximal%20Policy%20Optimization.md).

---

## Keterkaitan Konsep

- **Induk:** [Reinforcement Learning](Reinforcement%20Learning.md)
- **Terkait:** [Proximal Policy Optimization](Proximal%20Policy%20Optimization.md), [Reasoning Model](Reasoning%20Model.md)

---

## Sumber

- **Makalah:** [DeepSeekMath](https://arxiv.org/abs/2402.03300v3) — Makalah yang memperkenalkan DeepSeekMath 7B dan algoritma GRPO untuk meningkatkan penalaran matematis model bahasa.
- **Makalah:** [GEPA](https://arxiv.org/abs/2507.19457v2) — Optimizer prompt berbasis refleksi bahasa alami yang dibandingkan kinerjanya terhadap reinforcement learning seperti GRPO.
- **Makalah:** [DeepSeek-R1](https://arxiv.org/abs/2501.12948) — Demonstrasi bahwa kemampuan penalaran LLM dapat dipicu melalui reinforcement learning murni tanpa banyak demonstrasi manusia.
- **Implementasi:** [GRPO Trainer (Hugging Face TRL)](https://huggingface.co/docs/trl/main/en/grpo_trainer) — Dokumentasi resmi pelatihan GRPO dalam pustaka TRL dari Hugging Face.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
