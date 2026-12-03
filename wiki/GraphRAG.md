---
layout: default
title: "GraphRAG"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# GraphRAG

*Status: `draft` · Diperbarui: 2026-12-03*

> **💡 Inti**
>
> Pendekatan [Retrieval-Augmented Generation](Retrieval-Augmented%20Generation.md) yang membangun graf pengetahuan berstruktur untuk menjawab kueri lokal maupun global lintas seluruh korpus dokumen. Teknik ini melengkapi pencarian vektor standar pada [Large Language Model](Large%20Language%20Model.md) melalui peringkasan komunitas hierarkis.

---

## Poin Utama

- **Ekstraksi Graf Pengetahuan:** [Large Language Model](Large%20Language%20Model.md) mengekstrak entitas, relasi, dan klaim utama dari teks mentah untuk membentuk graf pengetahuan terstruktur.
- **Deteksi Komunitas Hierarkis:** Algoritma pengelompokan graf (seperti Leiden) mempartisi entitas yang saling berkaitan erat menjadi komunitas bertingkat dari spesifik ke umum.
- **Pencarian Lokal & Global:** *Local Search* menggabungkan lingkungan entitas dengan potongan teks terkait, sedangkan *Global Search* menjalankan *map-reduce* atas ringkasan komunitas untuk [Summarization](Summarization.md) berbasis kueri.
- **Tiga Tahap Kerangka:** Literatur survei memetakan GraphRAG ke pengindeksan berbasis graf, pengambilan dipandu topologi graf (*subgraph*), dan pembangkitan jawaban terstruktur.

> **⚠️ Batasan / Risiko**
>
> Pembangunan indeks graf dan ringkasan komunitas membutuhkan biaya token [Inference](Inference.md) serta waktu prapemrosesan jauh lebih besar daripada RAG vektor biasa, terutama pada korpus yang sering berubah.

---

## Contoh / Penerapan

- **Microsoft GraphRAG:** Kerangka sumber terbuka untuk analisis korpus privat berskala besar yang mengungguli RAG vektor pada pertanyaan tematik global lintas dokumen.
- **Memori & Basis Pengetahuan:** Relevan untuk mengelola jejaring catatan terhubung seperti Personal Knowledge Management dan pengayaan konteks [Agentic Memory](Agentic%20Memory.md) guna menekan [Hallucination](Hallucination.md).

---

## Keterkaitan Konsep

- **Induk:** [Retrieval-Augmented Generation](Retrieval-Augmented%20Generation.md)
- **Terkait:** [Large Language Model](Large%20Language%20Model.md), [Summarization](Summarization.md), [Context Engineering](Context%20Engineering.md), [Agentic Memory](Agentic%20Memory.md)

---

## Sumber

- **Makalah Utama:** [From Local to Global: A Graph RAG Approach to Query-Focused Summarization](https://arxiv.org/abs/2404.16130) — Usulan GraphRAG yang memadukan ekstraksi graf pengetahuan dan ringkasan komunitas untuk menjawab kueri global lintas korpus.
- **Survei Akademik:** [Graph Retrieval-Augmented Generation: A Survey](https://arxiv.org/abs/2408.08921) — Survei sistematis metodologi GraphRAG yang mencakup pengindeksan graf, pengambilan subgraph, dan pembangkitan jawaban.
- **Repositori Resmi:** [microsoft/graphrag (GitHub)](https://github.com/microsoft/graphrag) — Repositori sumber terbuka sistem RAG berbasis graf modular dari Microsoft.
- **Dokumentasi:** [Microsoft GraphRAG Documentation](https://microsoft.github.io/graphrag/) — Dokumentasi resmi alur indeks, penyetelan prompt, dan mekanisme kueri lokal maupun global di GraphRAG.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
