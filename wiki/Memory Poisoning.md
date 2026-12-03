---
layout: default
title: "Memory Poisoning"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# Memory Poisoning

*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Serangan yang menanam informasi berbahaya dalam memori [AI Agent](AI%20Agent.md) untuk dieksploitasi kemudian. Terkait dengan [AI Security](AI%20Security.md).

---

## Poin Utama

- **AgentPoison:** Serangan backdoor terhadap memori atau basis pengetahuan [Retrieval-Augmented Generation](Retrieval-Augmented%20Generation.md).
- **Pertahanan:** Penegakan label asal-usul menghentikan serangan kecuali konfirmasi buruk disetujui pengguna simulasi.
- **Vektor Injeksi:** Serangan *PoisonedRAG* meracuni korpus eksternal dan *MINJA* menyuntikkan memori palsu cukup lewat interaksi kueri tanpa akses langsung ke basis data.
- **Kaitan:** Lihat [Agentic Memory](Agentic%20Memory.md).

---

## Contoh / Penerapan

- **Di Wiki Ini:** Dirujuk oleh [Agentic Memory dan Context Management](Agentic%20Memory%20dan%20Context%20Management.md); baca juga [Agentic Memory](Agentic%20Memory.md).

---

## Keterkaitan Konsep

- **Induk:** [AI Security](AI%20Security.md)
- **Terkait:** [Agentic Memory](Agentic%20Memory.md), [Prompt Injection](Prompt%20Injection.md)

---

## Sumber

- **Makalah:** [AgentPoison: Red-teaming LLM Agents via Poisoning Memory or Knowledge Bases](https://arxiv.org/abs/2407.12784v1) — AgentPoison: serangan red-team yang meracuni memori atau basis pengetahuan agen LLM dengan pemicu tersembunyi.
- **Makalah:** [Ask, Forget, Repair: What Provenance-Gated Agent Memory Costs Across Six Language Models](https://arxiv.org/abs/2611.36401v1) — Mengukur biaya pertahanan memori berbasis asal-usul terhadap peracunan memori pada enam model bahasa.
- **Makalah:** [PoisonedRAG: Knowledge Corruption Attacks to Retrieval-Augmented Generation](https://arxiv.org/abs/2402.07867) — PoisonedRAG menyisipkan teks jahat ke basis pengetahuan agar RAG menghasilkan jawaban pilihan penyerang.
- **Makalah:** [Memory Injection Attacks on LLM Agents via Query-Only Interaction (MINJA)](https://arxiv.org/abs/2503.03704) — MINJA menyuntikkan rekaman jahat ke bank memori agen hanya melalui interaksi kueri biasa.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
