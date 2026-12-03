---
layout: default
title: "Prompt Injection"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# Prompt Injection

*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Eksploitasi ketika masukan yang tampak wajar memicu perilaku tak diinginkan pada [Large Language Model](Large%20Language%20Model.md). Terkait dengan [AI Security](AI%20Security.md).

---

## Poin Utama

- **Penyebab:** Model tidak mampu membedakan prompt pengembang dari masukan pengguna.
- **OWASP:** Tercantum sebagai LLM01:2025 dalam OWASP Gen [AI Security](AI%20Security.md) Project.
- **Injeksi Tak Langsung:** Instruksi berbahaya dapat disisipkan lewat halaman web, dokumen, atau keluaran alat eksternal yang dibaca oleh [AI Agent](AI%20Agent.md).
- **Kaitan:** Lihat [Instruction Hierarchy](Instruction%20Hierarchy.md).

---

## Contoh / Penerapan

- **Di Wiki Ini:** Dirujuk oleh [Agentic Memory dan Context Management](Agentic%20Memory%20dan%20Context%20Management.md) dan [Jailbreak](Jailbreak.md); baca juga [Instruction Hierarchy](Instruction%20Hierarchy.md).

---

## Keterkaitan Konsep

- **Induk:** [AI Security](AI%20Security.md)
- **Terkait:** [Instruction Hierarchy](Instruction%20Hierarchy.md), [System Prompt](System%20Prompt.md), [Keamanan Computer Use dan AI Agent](Keamanan%20Computer%20Use%20dan%20AI%20Agent.md)

---

## Sumber

- **Ensiklopedia:** [Prompt injection (Wikipedia)](https://en.wikipedia.org/wiki/Prompt_injection) — Artikel mengenai eksploitasi prompt injection ketika LLM gagal memisahkan instruksi pengembang dari masukan pengguna.
- **Situs Resmi:** [LLM01:2025 Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/) — Panduan OWASP tentang kerentanan teratas LLM01 Prompt Injection beserta mekanisme serangan dan mitigasinya.
- **Makalah:** [Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection](https://arxiv.org/abs/2302.12173) — Studi awal indirect prompt injection yang menunjukkan aplikasi berbasis LLM dapat dibajak lewat data eksternal tak tepercaya.
- **Makalah:** [The Instruction Hierarchy: Training LLMs to Prioritize Privileged Instructions](https://arxiv.org/abs/2404.13208) — Kerangka OpenAI melatih LLM memprioritaskan instruksi sistem yang berhak di atas masukan pengguna maupun pihak ketiga.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
