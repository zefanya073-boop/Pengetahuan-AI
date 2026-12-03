---
layout: default
title: "Context Management"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# Context Management

*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Penentuan informasi yang dipertahankan [AI Agent](AI%20Agent.md) dalam jendela konteks terbatas. Terkait dengan [Context Engineering](Context%20Engineering.md).

---

## Poin Utama

- **MEMENTO:** Melatih Qwen3-8B menulis catatan ringkas melalui [Context Compaction](Context%20Compaction.md).
- **CTXAgent:** Memberi model wewenang memutuskan kapan dan apa yang dipadatkan.
- **Lossy:** CompAct-Bench menunjukkan pemadatan tetap menurunkan akurasi tugas lanjutan, bahkan pada model frontier.
- **Memori Minimal:** BRIDGE, RAG sederhana, setara SOTA sebelumnya pada LongMemEval-S dan BEAM.
- **Kaitan:** Lihat [Context Engineering](Context%20Engineering.md).

---

## Contoh / Penerapan

- **Di Wiki Ini:** Dirujuk oleh [Agentic Memory dan Context Management](Agentic%20Memory%20dan%20Context%20Management.md); baca juga [Context Engineering](Context%20Engineering.md).

---

## Keterkaitan Konsep

- **Induk:** [AI Agent](AI%20Agent.md)
- **Terkait:** [Context Engineering](Context%20Engineering.md), [Agentic Memory](Agentic%20Memory.md), [Agentic Memory dan Context Management](Agentic%20Memory%20dan%20Context%20Management.md)

---

## Sumber

- **Makalah:** [MEMENTO](https://arxiv.org/abs/2611.00244v1) — MEMENTO melatih model menulis catatan pemadatan yang efektif untuk agen pemroses konteks panjang.
- **Makalah:** [CTXAgent](https://arxiv.org/abs/2610.34425v1) — Menguji model yang mengelola konteksnya sendiri dengan dua alat untuk memutuskan kapan dan apa yang dipadatkan.
- **Makalah:** [CompAct-Bench](https://arxiv.org/abs/2611.25673v1) — Benchmark kemampuan LLM memadatkan konteks kerja pada tugas agen jangka panjang.
- **Makalah:** [RAG in a Trenchcoat](https://arxiv.org/abs/2611.22179v1) — Menunjukkan memori RAG minimal (BRIDGE) setara sistem memori agen yang lebih kompleks pada benchmark yang diuji.
- **Panduan:** [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) — Artikel Anthropic tentang strategi mengkurasi dan mengelola konteks agen AI secara efektif.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
