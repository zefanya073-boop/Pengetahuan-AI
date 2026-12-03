---
layout: default
title: "Retrieval-Augmented Generation"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# Retrieval-Augmented Generation

*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Teknik agar [Large Language Model](Large%20Language%20Model.md) mengambil dan memakai informasi baru dari sumber eksternal. Terkait dengan [Agentic Memory](Agentic%20Memory.md).

---

## Poin Utama

- **Alur:** Model merujuk dokumen tertentu, lalu menjawab kueri.
- **Memori:** BRIDGE, RAG minimal, setara SOTA sebelumnya pada dua uji [Agentic Memory](Agentic%20Memory.md).
- **Kaitan:** Lihat [Memory Poisoning](Memory%20Poisoning.md).
- **Asal:** Lewis dkk. (2020) menggabungkan memori parametrik model seq2seq dengan memori non-parametrik berupa indeks vektor Wikipedia.

---

## Contoh / Penerapan

- **Di Wiki Ini:** Dirujuk oleh [Agentic Memory dan Context Management](Agentic%20Memory%20dan%20Context%20Management.md); baca juga [Agentic Memory](Agentic%20Memory.md).

---

## Keterkaitan Konsep

- **Induk:** [Large Language Model](Large%20Language%20Model.md)
- **Terkait:** [Agentic Memory](Agentic%20Memory.md), [Memory Poisoning](Memory%20Poisoning.md)

---

## Sumber

- **Ensiklopedia:** [Retrieval-augmented generation (Wikipedia)](https://en.wikipedia.org/wiki/Retrieval-augmented_generation) — Ensiklopedia tentang RAG, teknik agar LLM mengambil dokumen eksternal sebelum menjawab.
- **Makalah:** [RAG in a Trenchcoat](https://arxiv.org/abs/2611.22179v1) — Menunjukkan memori RAG minimal (BRIDGE) setara sistem memori agen yang lebih kompleks pada benchmark yang diuji.
- **Makalah:** [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401) — RAG menggabungkan memori parametrik dengan pengambilan dokumen untuk tugas padat pengetahuan.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
