---
layout: default
title: "Tool Calling"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# Tool Calling

*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Kemampuan [Large Language Model](Large%20Language%20Model.md) memilih dan memanggil fungsi, modul, atau API eksternal dengan argumen terstruktur untuk memperluas kemampuannya melampaui teks. Mekanisme ini menjadi tulang punggung eksekusi [AI Agent](AI%20Agent.md) dan [Agent Harness](Agent%20Harness.md).

---

## Poin Utama

- **Toolformer:** Menunjukkan LLM dapat belajar mandiri memutuskan API mana yang dipanggil, kapan dipanggil, serta argumen apa yang diteruskan ke keluaran.
- **Model Teraugmentasi:** Survei *Augmented Language Models* memetakan pemanggilan alat (kalkulator, pencarian, penerjemah kode) sebagai cara mengatasi batas penalaran dan pengetahuan statis.
- **Akurasi API (Gorilla & BFCL):** Model terlatih khusus seperti Gorilla menekan halusinasi nama/argumen API, sedangkan *Berkeley Function Calling Leaderboard* mengevaluasi ketepatan pemanggilan fungsi secara standar.
- **Standardisasi Protokol:** [Model Context Protocol](Model%20Context%20Protocol.md) menyatukan penemuan dan pemanggilan alat antaraplikasi lewat skema JSON-RPC 2.0 yang seragam.

> **⚠️ Batasan / Risiko**
>
> Definisi alat yang terlalu banyak membebani [Context Management](Context%20Management.md), dan pemanggilan alat tanpa pembatasan membuka risiko [Prompt Injection](Prompt%20Injection.md) serta eksekusi berbahaya tanpa [Agent Sandboxing](Agent%20Sandboxing.md).

---

## Contoh / Penerapan

- **Loop Agen:** Dipakai dalam pola [ReAct](ReAct.md) untuk menjalankan pencarian web, kueri basis data, dan eksekusi kode pada [Coding Agent](Coding%20Agent.md).
- **Di Wiki Ini:** Dirujuk oleh [MedPACT](MedPACT.md), [Model Context Protocol](Model%20Context%20Protocol.md), dan [Perkembangan AI Agent November 2026](Perkembangan%20AI%20Agent%20November%202026.md).

---

## Keterkaitan Konsep

- **Induk:** [AI Agent](AI%20Agent.md)
- **Terkait:** [ReAct](ReAct.md), [Agent Harness](Agent%20Harness.md), [Model Context Protocol](Model%20Context%20Protocol.md)

---

## Sumber

- **Makalah:** [Toolformer: Language Models Can Teach Themselves to Use Tools](https://arxiv.org/abs/2302.04761v1) — Toolformer: model bahasa belajar sendiri kapan dan bagaimana memanggil API eksternal secara self-supervised.
- **Survei:** [Augmented Language Models: a Survey](https://arxiv.org/abs/2302.07842v1) — Survei model bahasa yang diperkuat kemampuan penalaran dan penggunaan alat eksternal.
- **Makalah:** [Gorilla: Large Language Model Connected with Massive APIs](https://arxiv.org/abs/2305.15334) — Gorilla: LLM yang di-fine-tune untuk menulis panggilan API secara akurat dari dokumentasi besar.
- **Benchmark:** [Berkeley Function Calling Leaderboard (BFCL)](https://gorilla.cs.berkeley.edu/leaderboard.html) — Papan peringkat BFCL V4 yang mengevaluasi kemampuan function calling dan agentik LLM.
- **Spesifikasi:** [MCP Specification 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28) — Spesifikasi resmi MCP versi 2026-07-28 yang mendefinisikan pesan, kapabilitas, dan alur protokol.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
