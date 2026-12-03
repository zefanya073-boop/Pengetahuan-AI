---
layout: default
title: "Self-Evolving Memory"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# Self-Evolving Memory

*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Sistem [Agentic Memory](Agentic%20Memory.md) yang menggunakan agen [Large Language Model](Large%20Language%20Model.md) untuk menilai kinerja, mendiagnosis kegagalan, dan merevisi isi memorinya sendiri secara berkelanjutan. Pendekatan ini menggabungkan memori jangka panjang dengan siklus [Self-Correction](Self-Correction.md).

---

## Poin Utama

- **Organisasi Dinamis:** Arsitektur seperti A-MEM membangun catatan terhubung layaknya Zettelkasten yang menautkan dan memperbarui memori lama secara otomatis saat pengalaman baru masuk.
- **Ekstraksi & Konsolidasi:** Sistem produksi seperti Mem0 mengekstrak fakta inti lintas percakapan lalu menyaring atau memperbarui entri usang demi efisiensi [Context Engineering](Context%20Engineering.md).
- **Derau Evaluasi:** Kajian 2026 menunjukkan sedikitnya separuh peningkatan satu langkah pada sistem memori berevolusi berada dalam rentang derau evaluasi.
- **Regresi Lintas Tugas:** Suntingan memori yang memperbaiki satu kasus kerap merusak kinerja pada pertanyaan lain yang tidak ditargetkan.

> **⚠️ Batasan / Risiko**
>
> Revisi memori otonom tanpa verifikasi ketat rentan terhadap drift kualitas, regresi tersembunyi, serta amplifikasi [Memory Poisoning](Memory%20Poisoning.md).

---

## Contoh / Penerapan

- **Asisten Jangka Panjang:** Memungkinkan agen mengingat preferensi pengguna dan pelajaran kegagalan antarsesi tanpa penulisan ulang manual oleh pengembang.
- **Di Wiki Ini:** Dirujuk oleh [Agentic Memory dan Context Management](Agentic%20Memory%20dan%20Context%20Management.md) dan [Riset AI Terbaru arXiv Oktober-November 2026](Riset%20AI%20Terbaru%20arXiv%20Oktober-November%202026.md); bandingkan dengan [Latent Memory](Latent%20Memory.md).

---

## Keterkaitan Konsep

- **Induk:** [Agentic Memory](Agentic%20Memory.md)
- **Terkait:** [Self-Correction](Self-Correction.md), [Context Engineering](Context%20Engineering.md), [Memory Poisoning](Memory%20Poisoning.md)

---

## Sumber

- **Makalah:** [Where Self-Evolving Memory Systems Lose Their Gains](https://arxiv.org/abs/2611.39847) — Menganalisis mengapa sistem memori yang berevolusi sendiri membaik di awal lalu mandek, dengan menguji asumsi evaluasi dan suntingannya.
- **Makalah:** [A-MEM: Agentic Memory for LLM Agents](https://arxiv.org/abs/2502.12110v11) — A-MEM mengorganisasi memori agen LLM secara dinamis sebagai jaringan catatan tertaut ala Zettelkasten.
- **Makalah:** [Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory](https://arxiv.org/abs/2504.19413) — Mem0: arsitektur memori jangka panjang yang dapat diskalakan untuk menjaga konsistensi dialog multi-sesi.
- **Survei:** [A Survey on the Memory Mechanism of Large Language Model based Agents](https://arxiv.org/abs/2404.13501) — Survei mekanisme memori agen berbasis LLM: sumber, bentuk, operasi, dan evaluasinya.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
