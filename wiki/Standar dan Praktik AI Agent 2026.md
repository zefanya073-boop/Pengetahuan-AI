---
layout: default
title: "Standar dan Praktik AI Agent 2026"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# Standar dan Praktik AI Agent 2026

*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Rangkuman standar, SDK, dan panduan resmi untuk membangun [AI Agent](AI%20Agent.md), mencakup arsitektur, memori, alat, dan evaluasi. Catatan ini melengkapi [Perkembangan AI Agent November 2026](Perkembangan%20AI%20Agent%20November%202026.md) yang berbasis makalah.

---

## Poin Utama

- **Arsitektur:** Anthropic membedakan workflow (jalur kode yang ditetapkan) dari agen (LLM mengarahkan proses dan alatnya sendiri), serta menyarankan solusi sesederhana mungkin. [1]
- **SDK:** OpenAI Agents SDK memiliki primitif agen, agen sebagai alat atau handoff, dan guardrail, ditambah tracing bawaan. [2]
- **Agen Jangka Panjang:** [Context Compaction](Context%20Compaction.md) saja tidak cukup; solusi Anthropic memakai agen penyiap lingkungan dan [Coding Agent](Coding%20Agent.md) yang maju bertahap serta meninggalkan artefak jelas. [3]
- **Memori:** Memory tool Claude menyimpan berkas persisten antarsesi yang dibaca saat diperlukan; operasinya dijalankan aplikasi di sisi klien. [4]
- **Alat:** MCP adalah protokol terbuka berbasis JSON-RPC 2.0 untuk [Tool Calling](Tool%20Calling.md); versi 2026-07-28 membawa inti stateless dan penguatan otorisasi. [5][6]
- **Antaragen:** [A2A](Agent-to-Agent%20Protocol.md) menghubungkan agen dengan agen lain tanpa membagikan memori atau alat internal, sedangkan MCP menghubungkan agen dengan alat dan data. [7]
- **Evaluasi:** Tiap tugas diuji dalam beberapa percobaan karena keluaran bervariasi, lalu dinilai grader berdasarkan transkrip dan hasil akhir lingkungan. [8]

> **⚠️ Batasan / Risiko**
>
> Kesalahan agen dapat merambat dan menumpuk antargiliran, dan [Benchmark](Benchmark.md) statis dapat salah menilai solusi kreatif. [8]

---

## Contoh / Penerapan

- **Kegagalan Agen:** Tanpa [Agent Harness](Agent%20Harness.md) yang tepat, agen cenderung mengerjakan terlalu banyak sekaligus atau menyatakan tugas selesai terlalu dini. [3]
- **Standar Pemerintah:** NIST menjalankan prakarsa standar agen untuk interoperabilitas dan [keamanan](AI%20Security.md). [9]

---

## Keterkaitan Konsep

- **Induk:** [AI Agent](AI%20Agent.md)
- **Terkait:** [Agent Harness](Agent%20Harness.md), [Agent-to-Agent Protocol](Agent-to-Agent%20Protocol.md), [Agentic Memory](Agentic%20Memory.md), [Tool Calling](Tool%20Calling.md)

---

## Sumber

- **[1]:** [Building effective agents (Anthropic)](https://www.anthropic.com/engineering/building-effective-agents) — Panduan rekayasa Anthropic tentang pola arsitektur workflow versus agen otonom yang sederhana dan andal.
- **[2]:** [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/) — Dokumentasi resmi OpenAI Agents SDK yang menyediakan primitif agen, handoff, guardrail, dan tracing bawaan.
- **[3]:** [Effective harnesses for long-running agents (Anthropic)](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) — Pola harness agen penyiap dan agen pengkodean inkremental untuk menjaga kemajuan tugas lintas jendela konteks.
- **[4]:** [Memory tool (Claude Platform Docs)](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool) — Dokumentasi alat memori persisten Claude berbasis berkas sisi klien untuk menyimpan dan mengambil informasi antarsesi.
- **[5]:** [MCP Specification 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28) — Spesifikasi terbuka Model Context Protocol versi 2026-07-28 yang menetapkan arsitektur inti stateless berbasis JSON-RPC 2.0.
- **[6]:** [Model Context Protocol Blog](https://blog.modelcontextprotocol.io/) — Blog resmi proyek Model Context Protocol yang memuat pembaruan spesifikasi, otorisasi, dan ekosistem MCP.
- **[7]:** [A2A Protocol](https://a2a-protocol.org/latest/) — Dokumentasi resmi protokol terbuka Agent2Agent untuk komunikasi dan kolaborasi aman antaragen AI tanpa berbagi memori internal.
- **[8]:** [Demystifying evals for AI agents (Anthropic)](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) — Panduan merancang evaluasi agen AI dengan banyak percobaan dan grader berbasis transkrip serta status lingkungan.
- **[9]:** [Agent Standards Initiative (NIST)](https://www.nist.gov/super-intelligence/si-agent-standards-initiative) — Prakarsa standar agen dari NIST untuk mendorong interoperabilitas dan keamanan sistem agen AI.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
