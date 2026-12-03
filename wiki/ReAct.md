---
layout: default
title: "ReAct"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# ReAct

*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Paradigma *Reasoning and Acting* yang menyelingi jejak penalaran eksplisit (*Thought*) dengan tindakan ke lingkungan (*Action*) dan pengamatan hasil (*Observation*) pada [Large Language Model](Large%20Language%20Model.md). Pola ini menjadi fondasi loop eksekusi banyak [AI Agent](AI%20Agent.md) modern.

---

## Poin Utama

- **Sinergi Penalaran-Tindakan:** Jejak penalaran membantu menyusun rencana, melacak kemajuan, dan menangani pengecualian, sementara tindakan mengambil fakta eksternal yang nyata.
- **Pengurangan Halusinasi:** Interaksi dengan lingkungan atau basis pengetahuan menekan [Hallucination](Hallucination.md) dan perambatan kesalahan yang sering muncul pada [Chain-of-Thought](Chain-of-Thought.md) murni.
- **Keterbacaan & Kendali:** Langkah berpikir dan panggilan alat yang eksplisit mempermudah evaluasi, audit, serta koreksi manusia (*human-in-the-loop*).
- **Perluasan Reflektif:** Pola ReAct sering dipadukan dengan refleksi verbal seperti Reflexion untuk memperbaiki strategi antarcobaan lewat umpan balik lingkungan.

> **⚠️ Batasan / Risiko**
>
> Loop berulang memperpanjang jendela konteks dan biaya token, serta dapat terjebak pengulangan tindakan tanpa henti jika tidak dibatasi [Agent Harness](Agent%20Harness.md).

---

## Contoh / Penerapan

- **Pencarian & Pengambilan Keputusan:** Pada evaluasi asli, ReAct melampaui metode penalaran saja pada tanya jawab multi-langkah (HotpotQA) dan tugas interaktif (ALFWorld, WebShop).
- **Di Wiki Ini:** Menjadi pola inti [AI Agent](AI%20Agent.md) dan [Tool Calling](Tool%20Calling.md); lihat juga [Chain-of-Thought](Chain-of-Thought.md) dan [Self-Correction](Self-Correction.md).

---

## Keterkaitan Konsep

- **Induk:** [AI Agent](AI%20Agent.md)
- **Terkait:** [Tool Calling](Tool%20Calling.md), [Chain-of-Thought](Chain-of-Thought.md), [Agent Harness](Agent%20Harness.md)

---

## Sumber

- **Makalah Utama:** [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629) — Memperkenalkan ReAct yang menyelingi jejak penalaran dan tindakan agar LLM dapat merencanakan sekaligus mengambil informasi dari lingkungan.
- **Halaman Proyek:** [ReAct Project Page](https://react-lm.github.io/) — Halaman proyek ReAct berisi ringkasan metode, contoh, dan tautan kode.
- **Makalah Terkait:** [Reflexion: Language Agents with Verbal Reinforcement Learning](https://arxiv.org/abs/2303.11366) — Reflexion: agen bahasa belajar dari kesalahan lewat refleksi verbal yang disimpan di memori.
- **Survei:** [A Survey on Large Language Model based Autonomous Agents](https://arxiv.org/abs/2308.11432) — Survei agen otonom berbasis LLM yang membahas konstruksi, penerapan, dan evaluasinya.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
