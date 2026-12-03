---
layout: default
title: "Credit Assignment"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# Credit Assignment

*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Penentuan tindakan atau observasi mana yang berjasa atas hasil akhir dalam [Reinforcement Learning](Reinforcement%20Learning.md). Terkait dengan [Reward Signal](Reward%20Signal.md).

---

## Poin Utama

- **Masalah:** Reward jawaban akhir tidak menunjukkan observasi yang mendukung jawaban.
- **Solusi:** [MedPACT](MedPACT.md) menggabungkan kredit langsung dan prospektif dalam [GRPO](GRPO.md).
- **Temporal & Multi-Agen:** Penentuan kredit temporal menelusuri tindakan tertunda sepanjang trajektori, sedangkan metode kontrafaktual memisahkan kontribusi tiap agen pada [Multi-Agent System](Multi-Agent%20System.md).

---

## Contoh / Penerapan

- **Di Wiki Ini:** Dirujuk oleh [MedPACT](MedPACT.md) dan [Reinforcement Learning](Reinforcement%20Learning.md); baca juga [Reward Signal](Reward%20Signal.md).

---

## Keterkaitan Konsep

- **Induk:** [Reinforcement Learning](Reinforcement%20Learning.md)
- **Terkait:** [Reward Signal](Reward%20Signal.md), [Agentic Reinforcement Learning](Agentic%20Reinforcement%20Learning.md)

---

## Sumber

- **Makalah:** [Agentic Reinforcement Learning with Immediate and Prospective Credit Assignment for Medical Visual Reasoning](https://arxiv.org/abs/2611.33777) — MedPACT melatih kebijakan observasi selektif untuk VQA medis dengan kredit langsung dan prospektif.
- **Survei:** [A Survey of Temporal Credit Assignment in Deep Reinforcement Learning](https://arxiv.org/abs/2312.01072v2) — Survei masalah penugasan kredit temporal: mengaitkan tindakan agen RL dengan konsekuensi jangka panjangnya.
- **Makalah:** [Counterfactual Multi-Agent Policy Gradients](https://arxiv.org/abs/1705.08926) — COMA memakai baseline kontrafaktual untuk menugaskan kredit pada tiap agen dalam RL multi-agen kooperatif.
- **Ensiklopedia:** [Reinforcement learning (Wikipedia)](https://en.wikipedia.org/wiki/Reinforcement_learning) — Ensiklopedia tentang RL, yaitu cara agen bertindak di lingkungan dinamis untuk memaksimalkan sinyal reward.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
