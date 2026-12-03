---
layout: default
title: "System Prompt"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# System Prompt

*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Instruksi dari pengembang aplikasi untuk [Large Language Model](Large%20Language%20Model.md), yang semestinya berprioritas lebih tinggi daripada masukan pengguna dalam [Instruction Hierarchy](Instruction%20Hierarchy.md).

---

## Poin Utama

- **Masalah:** LLM kerap memberi system prompt prioritas setara teks tak tepercaya, sehingga rentan [Prompt Injection](Prompt%20Injection.md) dan [Jailbreak](Jailbreak.md).
- **Mitigasi:** Melatih GPT-3.5 dengan hierarki instruksi meningkatkan ketangguhan secara drastis.

---

## Contoh / Penerapan

- **Audit:** [Nevan](Nevan.md) memperoleh flag dari system prompt pada 296 dari 363 model.
- **Uji Aturan:** [RuLES](RuLES.md) memuat 14 skenario teks untuk mengukur kepatuhan aturan.

---

## Keterkaitan Konsep

- **Induk:** [Large Language Model](Large%20Language%20Model.md)
- **Terkait:** [Instruction Hierarchy](Instruction%20Hierarchy.md), [Prompt Injection](Prompt%20Injection.md), [Prompt Optimization](Prompt%20Optimization.md)

---

## Sumber

- **Makalah:** [The Instruction Hierarchy: Training LLMs to Prioritize Privileged Instructions](https://arxiv.org/abs/2404.13208) — Melatih LLM memprioritaskan instruksi berprivilese agar tahan terhadap prompt injection dan jailbreak.
- **Makalah:** [Can LLMs Follow Simple Rules?](https://arxiv.org/abs/2311.04235) — RuLES menguji apakah LLM dapat mengikuti aturan sederhana dari pengembang dalam skenario terprogram.
- **Makalah:** [Eight in Ten LLMs Leak System-Prompt Secrets](https://arxiv.org/abs/2611.21956) — Audit 363 model OpenRouter yang menemukan delapan dari sepuluh LLM membocorkan rahasia di system prompt.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
