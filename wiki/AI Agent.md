---
layout: default
title: "AI Agent"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# AI Agent

*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> [Sistem AI](Artificial%20Intelligence.md) yang dapat mengejar tujuan, mengambil keputusan, dan bertindak secara otonom, berbeda dari AI sebagai alat untuk tugas sempit. Banyak agen modern dibangun di atas [Large Language Model](Large%20Language%20Model.md).

---

## Poin Utama

- **ReAct:** [ReAct](ReAct.md) menyelingi jejak penalaran dan tindakan; penalaran memandu rencana, tindakan mengambil informasi dari luar.
- **Riset:** Agen berbasis [LLM](Large%20Language%20Model.md) memanfaatkan pengetahuan web skala besar, berbeda dari agen lama yang dilatih di lingkungan terisolasi.
- **Arsitektur:** Survei 2026 memetakan komponen agen menjadi inti kebijakan (LLM), memori, perencana, dan router alat, ditambah pola orkestrasi.
- **Rumus Praktis:** Agen = model + [Agent Harness](Agent%20Harness.md) yang menyediakan loop, [Tool Calling](Tool%20Calling.md), konteks, dan kontrol keamanan.

---

## Contoh / Penerapan

- **Evaluasi:** [ShellBench](ShellBench.md) membandingkan pengaruh model dan [Agent Harness](Agent%20Harness.md) pada tugas sehari-hari.

---

## Keterkaitan Konsep

- **Induk:** [Artificial Intelligence](Artificial%20Intelligence.md)
- **Terkait:** [Large Language Model](Large%20Language%20Model.md), [Human Oversight](Human%20Oversight.md), [Coding Agent](Coding%20Agent.md)

---

## Sumber

- **Ensiklopedia:** [AI agent (Wikipedia)](https://en.wikipedia.org/wiki/AI_agent) — Ensiklopedia tentang agen AI sebagai sistem yang mengejar tujuan dan bertindak otonom, termasuk sejarah dan jenisnya.
- **Makalah:** [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629) — Memperkenalkan ReAct yang menyelingi jejak penalaran dan tindakan agar LLM dapat merencanakan sekaligus mengambil informasi dari lingkungan.
- **Makalah:** [A Survey on Large Language Model based Autonomous Agents](https://arxiv.org/abs/2308.11432) — Survei agen otonom berbasis LLM yang membahas konstruksi, penerapan, dan evaluasinya.
- **Makalah:** [ShellBench](https://arxiv.org/html/2611.32946v1) — ShellBench: 100 tugas harian dari lebih dari 10 juta permintaan pengguna untuk membandingkan konfigurasi model dan harness agen.
- **Survei:** [AI Agent Systems: Architectures, Applications, and Evaluation](https://arxiv.org/abs/2601.01743) — Survei arsitektur sistem agen AI meliputi penalaran, perencanaan, memori, penggunaan alat, orkestrasi, dan evaluasi.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
