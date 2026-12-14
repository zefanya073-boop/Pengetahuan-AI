---
layout: default
title: "Retrieval-Augmented Generation"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# Retrieval-Augmented Generation

*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Teknik agar [Large Language Model](Large%20Language%20Model.md) mengambil informasi dari sumber eksternal lalu memakainya untuk menjawab. RAG menggabungkan memori parametrik model dengan memori non-parametrik berupa indeks dokumen, dan kini juga dipakai sebagai [Agentic Memory](Agentic%20Memory.md).

---

## Poin Utama

- **Asal:** Lewis dkk. (2020) memadukan model seq2seq pralatih dengan indeks vektor padat Wikipedia; RAG menghasilkan teks lebih spesifik dan faktual. [1]
- **Pendahulu & Varian:** REALM melatih retriever laten saat pralatih, unggul 4–16% di Open-QA [2]; Fusion-in-Decoder makin baik seiring bertambahnya passage [3]; RETRO menyamai GPT-3 dengan 25 kali lebih sedikit parameter. [4]
- **Paradigma:** Survei membagi RAG menjadi Naive, Advanced, dan Modular. [5]
- **Memori Agen:** BRIDGE, memori RAG minimal, setara state of the art di LongMemEval-S dan BEAM dengan sekitar 5–7 ribu token per kueri. [6]

| Pengembangan | Ide | Sumber |
|---|---|---|
| **Self-RAG** | Mengambil sesuai kebutuhan dan mengkritik keluaran sendiri | [7] |
| **GraphRAG** | Graf entitas dan ringkasan komunitas untuk pertanyaan global | [8] |

> **⚠️ Batasan / Risiko**
>
> Basis pengetahuan dapat diracuni: lima teks berbahaya per pertanyaan cukup mencapai keberhasilan serangan 90% [9]; lihat [Memory Poisoning](Memory%20Poisoning.md). Probe adversarial BRIDGE juga menunjukkan tidak ada arsitektur memori yang selalu unggul. [6]

---

## Contoh / Penerapan

- **Tanya-Jawab Terbuka:** RAG mencapai hasil terbaik pada tiga tugas QA domain terbuka saat diperkenalkan. [1]
- **Di Wiki Ini:** Dirujuk oleh [Agentic Memory dan Context Management](Agentic%20Memory%20dan%20Context%20Management.md); baca juga [Agentic Memory](Agentic%20Memory.md).

---

## Keterkaitan Konsep

- **Induk:** [Large Language Model](Large%20Language%20Model.md)
- **Terkait:** [Agentic Memory](Agentic%20Memory.md), [Memory Poisoning](Memory%20Poisoning.md)

---

## Sumber

- **[1]:** [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401) — RAG memadukan memori parametrik dan non-parametrik (NeurIPS 2020).
- **[2]:** [REALM](https://arxiv.org/abs/2002.08909) — Pralatih model bahasa dengan retriever laten.
- **[3]:** [Leveraging Passage Retrieval with Generative Models for Open Domain Question Answering](https://arxiv.org/abs/2007.01282) — Pembaca generatif atas banyak passage.
- **[4]:** [Improving language models by retrieving from trillions of tokens](https://arxiv.org/abs/2112.04426) — RETRO dengan basis data 2 triliun token.
- **[5]:** [Retrieval-Augmented Generation for Large Language Models: A Survey](https://arxiv.org/abs/2312.10997) — Survei paradigma RAG.
- **[6]:** [RAG in a Trenchcoat](https://arxiv.org/abs/2611.22179v1) — Memori RAG minimal BRIDGE untuk sistem agen.
- **[7]:** [Self-RAG](https://arxiv.org/abs/2310.11511) — Pengambilan sesuai kebutuhan dengan refleksi diri.
- **[8]:** [From Local to Global: A Graph RAG Approach](https://arxiv.org/abs/2404.16130) — GraphRAG untuk ringkasan berfokus kueri.
- **[9]:** [PoisonedRAG](https://arxiv.org/abs/2402.07867) — Serangan perusakan pengetahuan pada RAG.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
