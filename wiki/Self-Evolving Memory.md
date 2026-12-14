---
layout: default
title: "Self-Evolving Memory"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# Self-Evolving Memory

*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Sistem [Agentic Memory](Agentic%20Memory.md) yang memakai agen [Large Language Model](Large%20Language%20Model.md) untuk menilai kinerja, mendiagnosis kegagalan, dan merevisi isi memorinya sendiri. Kajian 2026 menunjukkan banyak peningkatan yang tampak ternyata masih dalam derau evaluasi.

---

## Poin Utama

- **Derau Evaluasi:** Sedikitnya separuh peningkatan satu langkah yang diterima masih berada dalam derau evaluasi. [1]
- **Organisasi Dinamis:** A-MEM membangun catatan terhubung bergaya Zettelkasten dan memperbarui memori lama. [2]
- **Ekstraksi & Konsolidasi:** Mem0 unggul 26% relatif atas OpenAI di LOCOMO dengan latensi p95 91% lebih rendah. [3]
- **Refleksi:** Generative Agents menyimpan observasi lalu merefleksikannya menjadi rencana [4]; Reflexion menyimpan refleksi verbal di memori episodik. [5]

| Arsitektur Memori | Ide | Sumber |
|---|---|---|
| **MemGPT** | Manajemen konteks virtual bertingkat seperti sistem operasi | [6] |
| **Voyager** | Pustaka skill yang terus tumbuh di Minecraft | [7] |
| **Survei** | Desain dan evaluasi memori agen | [8] |
| **BRIDGE** | Memori RAG minimal setara state of the art | [9] |

> **⚠️ Batasan / Risiko**
>
> Revisi memori otonom tanpa evaluasi ketat rentan menerima peningkatan semu [1] dan memperbesar [Memory Poisoning](Memory%20Poisoning.md).

---

## Contoh / Penerapan

- **Asisten Jangka Panjang:** Agen mengingat preferensi pengguna dan pelajaran kegagalan antarsesi. [3][5]
- **Di Wiki Ini:** Dirujuk oleh [Agentic Memory dan Context Management](Agentic%20Memory%20dan%20Context%20Management.md) dan [Riset AI Terbaru arXiv Oktober-November 2026](Riset%20AI%20Terbaru%20arXiv%20Oktober-November%202026.md); bandingkan dengan [Latent Memory](Latent%20Memory.md).

---

## Keterkaitan Konsep

- **Induk:** [Agentic Memory](Agentic%20Memory.md)
- **Terkait:** [Self-Correction](Self-Correction.md), [Context Engineering](Context%20Engineering.md), [Memory Poisoning](Memory%20Poisoning.md)

---

## Sumber

- **[1]:** [Where Self-Evolving Memory Systems Lose Their Gains](https://arxiv.org/abs/2611.39847) — Mode kegagalan loop evolusi memori.
- **[2]:** [A-MEM: Agentic Memory for LLM Agents](https://arxiv.org/abs/2502.12110v11) — Memori agen bergaya Zettelkasten.
- **[3]:** [Mem0](https://arxiv.org/abs/2504.19413) — Memori jangka panjang skala produksi.
- **[4]:** [Generative Agents](https://arxiv.org/abs/2304.03442) — Simulasi perilaku dengan observasi, rencana, dan refleksi.
- **[5]:** [Reflexion](https://arxiv.org/abs/2303.11366) — Refleksi verbal di memori episodik.
- **[6]:** [MemGPT](https://arxiv.org/abs/2310.08560) — LLM sebagai sistem operasi.
- **[7]:** [Voyager](https://arxiv.org/abs/2305.16291) — Agen embodied terbuka dengan pustaka skill.
- **[8]:** [A Survey on the Memory Mechanism of Large Language Model based Agents](https://arxiv.org/abs/2404.13501) — Survei mekanisme memori agen.
- **[9]:** [RAG in a Trenchcoat](https://arxiv.org/abs/2611.22179v1) — Memori minimal untuk sistem agen.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
