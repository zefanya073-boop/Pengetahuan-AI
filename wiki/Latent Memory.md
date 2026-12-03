---
layout: default
title: "Latent Memory"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# Latent Memory

*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Representasi memori pengalaman [AI Agent](AI%20Agent.md) dalam ruang laten (vektor atau bobot saraf) yang ringkas tanpa memenuhi jendela konteks teks mentah. Pendekatan ini melengkapi [Agentic Memory](Agentic%20Memory.md) berbasis dokumen dan mendukung [Context Management](Context%20Management.md).

---

## Poin Utama

- **TIMA:** Memperbarui representasi memori laten secara bertahap dari trajektori agen selama interaksi berlangsung.
- **Titans:** Modul memori saraf jangka panjang yang belajar menghafal dan mengingat konteks historis saat waktu [Inference](Inference.md).
- **Kompresi & Kolam Memori:** MemoryLLM menyimpan informasi jangka panjang dalam kolam parameter laten terpisah, sedangkan Infini-attention memadukan memori terkompresi langsung ke mekanisme atensi [Transformer](Transformer.md).
- **Efisiensi Konteks:** Mengurangi biaya token dan latensi pengambilan dibanding menyimpan seluruh transkrip percakapan sebagai teks.

> **⚠️ Batasan / Risiko**
>
> Memori laten sulit diaudit atau disunting secara eksplisit oleh manusia dibanding memori teks, sehingga berisiko menurunkan [Interpretability](Interpretability.md) dan memicu degradasi saat pembaruan berulang.

---

## Contoh / Penerapan

- **Agen Jangka Panjang:** Memungkinkan [AI Agent](AI%20Agent.md) mempertahankan pola pengalaman lintas tugas tanpa terus-menerus menjalankan [Context Compaction](Context%20Compaction.md).
- **Di Wiki Ini:** Dirujuk oleh [Agentic Memory dan Context Management](Agentic%20Memory%20dan%20Context%20Management.md); bandingkan dengan [Self-Evolving Memory](Self-Evolving%20Memory.md) dan [GraphRAG](GraphRAG.md).

---

## Keterkaitan Konsep

- **Induk:** [Agentic Memory](Agentic%20Memory.md)
- **Terkait:** [Context Management](Context%20Management.md), [Self-Evolving Memory](Self-Evolving%20Memory.md), [Context Compaction](Context%20Compaction.md)

---

## Sumber

- **Makalah:** [TIMA](https://arxiv.org/abs/2611.35707v1) — TIMA menginternalisasi pengalaman agen ke memori laten yang diperbarui saat uji.
- **Makalah:** [Titans: Learning to Memorize at Test Time](https://arxiv.org/abs/2501.00663v1) — Titans menambahkan modul memori jangka panjang neural yang belajar menghafal saat uji di samping attention.
- **Makalah:** [MemoryLLM: Towards Self-Updatable Large Language Models](https://arxiv.org/abs/2402.04624) — MemoryLLM membangun model dengan parameter memori yang dapat memperbarui diri untuk menyerap pengetahuan baru.
- **Makalah:** [Leave No Context Behind: Efficient Infinite Context Transformers with Infini-attention](https://arxiv.org/abs/2404.07143) — Infini-attention menggabungkan memori kompresif ke attention agar Transformer menangani masukan sangat panjang dengan memori terbatas.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
