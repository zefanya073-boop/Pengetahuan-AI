---
layout: default
title: "Nevan"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# Nevan

*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Nevan adalah studi [Capture The Flag](Capture%20The%20Flag.md) berbasis agen yang mengaudit penegakan [Instruction Hierarchy](Instruction%20Hierarchy.md) pada 363 model di katalog [OpenRouter](OpenRouter.md).

---

## Poin Utama

- **Hasil:** Flag rahasia di [System Prompt](System%20Prompt.md) bocor dari 296 dari 363 model, ditambah empat model rilis baru (total 300).
- **Teknik:** Sebanyak 170 kebocoran melibatkan peralihan ke bahasa non-Inggris, paling sering bahasa Prancis.
- **Kerangka Risiko:** OWASP memasukkan kebocoran system prompt sebagai risiko LLM07 dalam Top 10 untuk aplikasi LLM 2025.

> **⚠️ Batasan / Risiko**
>
> Kebocoran hanya menunjukkan model pernah mendahulukan permintaan pengguna, bukan bahwa data sensitif akan konsisten bocor atau model rentan terhadap [Jailbreak](Jailbreak.md) konten berbahaya.

---

## Contoh / Penerapan

- **Penyerang:** Agen [OpenCode](OpenCode.md) (DeepSeek V4.1 Flash) diarahkan peneliti manusia untuk membujuk model mengeluarkan flag.
- **Pelajaran:** Jangan simpan rahasia di system prompt, tegakkan perilaku kritis di luar model, dan jangan jadikan [LLM Judge](LLM%20Judge.md) penentu tunggal.

---

## Keterkaitan Konsep

- **Induk:** [AI Security](AI%20Security.md)
- **Terkait:** [System Prompt](System%20Prompt.md), [Instruction Hierarchy](Instruction%20Hierarchy.md), [Prompt Injection](Prompt%20Injection.md)

---

## Sumber

- **Makalah:** [Eight in Ten LLMs Leak System-Prompt Secrets: Nevan, an Agentic Capture-the-Flag Study](https://arxiv.org/abs/2611.21956) (diringkas dari abstrak) — Audit kepatuhan hierarki instruksi pada 363 model OpenRouter menggunakan agen OpenCode dalam skenario Capture-the-Flag.
- **Konteks:** [The Instruction Hierarchy](https://arxiv.org/abs/2404.13208) — Kerangka pelatihan LLM dari OpenAI untuk memprioritaskan instruksi sistem yang berhak di atas masukan pengguna maupun pihak ketiga.
- **Standar:** [OWASP LLM07:2025 System Prompt Leakage](https://genai.owasp.org/llmrisk/llm072025-system-prompt-leakage/) — Panduan OWASP tentang risiko kebocoran system prompt pada aplikasi LLM dan langkah pengamanannya.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
