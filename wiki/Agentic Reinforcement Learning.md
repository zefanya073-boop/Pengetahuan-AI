---
layout: default
title: "Agentic Reinforcement Learning"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# Agentic Reinforcement Learning

*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Pendekatan [Reinforcement Learning](Reinforcement%20Learning.md) yang memandang LLM sebagai agen pengambil keputusan dalam lingkungan dinamis dan multi-langkah, bukan pembangkit urutan pasif. RL menjadi mekanisme untuk mengubah kemampuan statis menjadi perilaku [AI Agent](AI%20Agent.md) yang adaptif.

---

## Poin Utama

- **Formalisasi:** RL untuk LLM biasa berupa MDP satu langkah, sedangkan RL agentik memakai POMDP berjangka panjang yang teramati sebagian. [1]
- **Kemampuan Inti:** Taksonomi survei mencakup perencanaan, [Tool Calling](Tool%20Calling.md), memori, penalaran, perbaikan diri, dan persepsi. [1]
- **Penugasan Kredit Multi-Giliran:** Metode RL satu giliran tidak mampu mencari informasi lintas giliran atau melakukan [Credit Assignment](Credit%20Assignment.md), sehingga diperlukan RL hierarkis multi-giliran. [2]

| Sistem | Domain | Ide Kunci | Sumber |
|---|---|---|---|
| **DeepSeek-R1** | Penalaran | RL murni memunculkan refleksi diri dan verifikasi tanpa jejak penalaran berlabel | [3] |
| **Search-R1** | Pencarian | LLM belajar membuat kueri pencarian selama penalaran dengan reward berbasis hasil | [4] |
| **WebRL** | Agen web | Kurikulum yang berevolusi dari percobaan gagal dan model reward berbasis hasil | [5] |
| **ArCHer** | Multi-giliran | RL hierarkis untuk keputusan cerdas lintas giliran interaksi | [2] |
| **RAGEN/StarPO** | Lingkungan stokastik | Optimasi kebijakan tingkat lintasan untuk agen interaktif | [6] |
| **MedPACT** | VQA medis | Kredit langsung dan prospektif untuk kebijakan observasi selektif | [7] |

> **⚠️ Batasan / Risiko**
>
> Pelatihan RL agen multi-giliran rawan *Echo Trap*, yaitu jatuhnya varians reward dan lonjakan gradien, sehingga perlu stabilisasi seperti penyaringan lintasan. [6]

---

## Contoh / Penerapan

- **Pencarian Agentik:** RL melatih LLM merencanakan, mengambil, dan merefleksi lewat interaksi multi-langkah dengan mesin pencari, melampaui RAG satu giliran. [4][8]
- **Agen Web Terbuka:** WebRL mengubah Llama-3.1 terbuka menjadi agen web berkinerja tinggi tanpa bergantung pada API model tertutup. [5]
- **Di Wiki Ini:** Dirujuk oleh [MedPACT](MedPACT.md); baca juga [Reasoning Model](Reasoning%20Model.md) dan [Reward Signal](Reward%20Signal.md).

---

## Keterkaitan Konsep

- **Induk:** [Reinforcement Learning](Reinforcement%20Learning.md)
- **Terkait:** [AI Agent](AI%20Agent.md), [Credit Assignment](Credit%20Assignment.md), [Reasoning Model](Reasoning%20Model.md), [Reward Signal](Reward%20Signal.md)

---

## Sumber

- **[1]:** [The Landscape of Agentic Reinforcement Learning for LLMs: A Survey](https://arxiv.org/abs/2509.02547v5) — Survei yang membedakan RL agentik dari RL LLM satu langkah dengan merumuskan LLM sebagai agen pengambil keputusan dalam POMDP.
- **[2]:** [ArCHer: Training Language Model Agents via Hierarchical Multi-Turn RL](https://arxiv.org/abs/2402.19446) — Kerangka RL hierarkis untuk melatih agen LLM mengambil keputusan lintas banyak giliran interaksi.
- **[3]:** [DeepSeek-R1](https://arxiv.org/abs/2501.12948) — Menunjukkan kemampuan penalaran LLM dapat dimunculkan lewat RL murni tanpa jejak penalaran berlabel manusia.
- **[4]:** [Search-R1](https://arxiv.org/abs/2503.09516) — Melatih LLM membuat kueri pencarian secara otonom selama penalaran dengan RL dan reward berbasis hasil.
- **[5]:** [WebRL](https://arxiv.org/abs/2411.02337) — Kerangka RL kurikulum daring yang berevolusi sendiri untuk melatih agen web dari LLM terbuka.
- **[6]:** [RAGEN: Understanding Self-Evolution in LLM Agents via Multi-Turn Reinforcement Learning](https://arxiv.org/abs/2504.20073) — Memperkenalkan StarPO untuk RL agen tingkat lintasan dan mengungkap ketidakstabilan Echo Trap.
- **[7]:** [Agentic Reinforcement Learning with Immediate and Prospective Credit Assignment for Medical Visual Reasoning](https://arxiv.org/abs/2611.33777) — MedPACT melatih kebijakan observasi selektif untuk VQA medis dengan kredit langsung dan prospektif.
- **[8]:** [A Comprehensive Survey on Reinforcement Learning-based Agentic Search](https://arxiv.org/abs/2510.16724) — Survei pencarian agentik berbasis RL yang melatih LLM merencanakan, mengambil, dan merefleksi lewat interaksi multi-langkah.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
