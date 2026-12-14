---
layout: default
title: "System Prompt"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# System Prompt

*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Instruksi dari pengembang aplikasi untuk [Large Language Model](Large%20Language%20Model.md) yang semestinya berprioritas lebih tinggi daripada masukan pengguna dalam [Instruction Hierarchy](Instruction%20Hierarchy.md). Dalam praktik, system prompt sering bocor, diabaikan, atau melemah sepanjang percakapan.

---

## Poin Utama

- **Masalah Prioritas:** LLM kerap memperlakukan system prompt setara teks tak tepercaya; melatih GPT-3.5 dengan hierarki instruksi menaikkan ketangguhan secara drastis. [1]
- **Rantai Komando:** Model Spec OpenAI menetapkan urutan otoritas platform, pengembang, lalu pengguna. [2]
- **Kepatuhan Aturan:** [RuLES](RuLES.md) memakai 14 skenario dengan evaluasi terprogram. [3]
- **Kebocoran:** [Nevan](Nevan.md) memperoleh flag rahasia dari system prompt pada 296 dari 363 model. [4]

| Risiko | Temuan | Sumber |
|---|---|---|
| **Instruction Drift** | Kepatuhan melemah dalam delapan putaran percakapan | [5] |
| **Prompt Injection** | Pembajakan tujuan dan kebocoran prompt | [6] |
| **Pertahanan** | StruQ memisahkan saluran prompt dan data | [7] |
| **Jailbreak** | Tujuan bersaing dan generalisasi tak sepadan | [8] |

> **⚠️ Batasan / Risiko**
>
> Jangan menyimpan rahasia di system prompt: kebocoran terjadi pada sebagian besar model yang diaudit. [4]

---

## Contoh / Penerapan

- **Aplikasi LLM:** Pengembang menetapkan peran, batasan, dan format jawaban lewat system prompt. [1][2]
- **Di Wiki Ini:** Dirujuk oleh [RuLES](RuLES.md), [Nevan](Nevan.md), dan [Instruction Hierarchy](Instruction%20Hierarchy.md).

---

## Keterkaitan Konsep

- **Induk:** [Large Language Model](Large%20Language%20Model.md)
- **Terkait:** [Instruction Hierarchy](Instruction%20Hierarchy.md), [Prompt Injection](Prompt%20Injection.md), [Prompt Optimization](Prompt%20Optimization.md)

---

## Sumber

- **[1]:** [The Instruction Hierarchy](https://arxiv.org/abs/2404.13208) — Melatih LLM memprioritaskan instruksi berprivilese.
- **[2]:** [OpenAI Model Spec (2025/04/11)](https://model-spec.openai.com/2025-04-11.html) — Rantai komando instruksi.
- **[3]:** [Can LLMs Follow Simple Rules?](https://arxiv.org/abs/2311.04235) — RuLES.
- **[4]:** [Eight in Ten LLMs Leak System-Prompt Secrets](https://arxiv.org/abs/2611.21956) — Audit Nevan pada 363 model.
- **[5]:** [Measuring and Controlling Instruction (In)Stability in Language Model Dialogs](https://arxiv.org/abs/2402.10962) — Instruction drift.
- **[6]:** [Ignore Previous Prompt](https://arxiv.org/abs/2211.09527) — Teknik serangan prompt.
- **[7]:** [StruQ](https://arxiv.org/abs/2402.06363) — Kueri terstruktur melawan prompt injection.
- **[8]:** [Jailbroken: How Does LLM Safety Training Fail?](https://arxiv.org/abs/2307.02483) — Mode kegagalan pelatihan keselamatan.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
