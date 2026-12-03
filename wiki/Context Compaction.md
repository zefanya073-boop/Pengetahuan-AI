---
layout: default
title: "Context Compaction"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# Context Compaction

*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Pemadatan riwayat interaksi menjadi ringkasan agar [AI Agent](AI%20Agent.md) tetap bekerja dalam batas konteks. Terkait dengan [Context Management](Context%20Management.md).

---

## Poin Utama

- **Lossy:** CompAct-Bench menemukan penurunan akurasi substansial bahkan pada model frontier.
- **Kepatuhan:** ARCBench menemukan aturan jarang terhapus, tetapi tetap dilanggar setelah pemadatan.
- **Terlatih:** MEMENTO (Qwen3-8B) menaikkan akurasi tanya jawab buku dari 36,9% ke 67,8% dengan maksimal 20 ribu token konteks.
- **Otorisasi:** Ringkasan buatan model dapat terbaca sebagai ucapan pengguna sehingga melemahkan pertahanan [Prompt Injection](Prompt%20Injection.md).
- **Kaitan:** Lihat [Summarization](Summarization.md) dan [Agentic Memory](Agentic%20Memory.md).

---

## Contoh / Penerapan

- **Di Wiki Ini:** Dirujuk oleh [Agentic Memory dan Context Management](Agentic%20Memory%20dan%20Context%20Management.md) dan [Context Management](Context%20Management.md); baca juga [Summarization](Summarization.md).

---

## Keterkaitan Konsep

- **Induk:** [Context Management](Context%20Management.md)
- **Terkait:** [Summarization](Summarization.md), [Agentic Memory](Agentic%20Memory.md)

---

## Sumber

- **Makalah:** [CompAct-Bench](https://arxiv.org/abs/2611.25673v1) — Benchmark untuk mengukur dampak pemadatan konteks kerja agen terhadap kinerja tugas berjangka panjang.
- **Makalah:** [Do Agents Still Follow the Rules?](https://arxiv.org/abs/2611.03223v1) — Pengenalan ARCBench di atas harness pi untuk mengevaluasi kepatuhan aturan agen setelah riwayat konteks dipadatkan.
- **Makalah:** [MEMENTO: Learning Context Management](https://arxiv.org/abs/2611.00244v1) — Pelatihan agen MEMENTO berbasis Qwen3-8B agar mampu merangkum dan mengelola konteks panjang secara efektif.
- **Makalah:** [LLM Agent Authorization Across Context Compaction](https://arxiv.org/abs/2611.32194v1) — Temuan bahwa pemadatan konteks otomatis menyisipkan ringkasan model sebagai pesan pengguna sehingga memecah atribusi otorisasi agen.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
