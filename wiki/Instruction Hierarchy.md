---
layout: default
title: "Instruction Hierarchy"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# Instruction Hierarchy

*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Aturan perilaku model ketika instruksi dengan prioritas berbeda saling bertentangan. Terkait dengan [AI Security](AI%20Security.md) dan [System Prompt](System%20Prompt.md).

---

## Poin Utama

- **Masalah:** LLM kerap menyamakan prioritas [System Prompt](System%20Prompt.md) dengan teks tak tepercaya.
- **Hasil:** Pelatihan pada GPT-3.5 meningkatkan ketangguhan secara drastis.
- **Spesifikasi Model:** Model Spec menerapkan hierarki instruksi berurutan (platform, pengembang, pengguna, lalu alat/data) untuk membatasi [Jailbreak](Jailbreak.md) dan konflik arahan.
- **Kaitan:** Lihat [Prompt Injection](Prompt%20Injection.md).

---

## Contoh / Penerapan

- **Di Wiki Ini:** Dirujuk oleh [Jailbreak](Jailbreak.md) dan [Nevan](Nevan.md); baca juga [System Prompt](System%20Prompt.md).

---

## Keterkaitan Konsep

- **Induk:** [AI Security](AI%20Security.md)
- **Terkait:** [System Prompt](System%20Prompt.md), [Prompt Injection](Prompt%20Injection.md)

---

## Sumber

- **Makalah:** [The Instruction Hierarchy: Training LLMs to Prioritize Privileged Instructions](https://arxiv.org/abs/2404.13208) — Melatih LLM memprioritaskan instruksi berprivilese agar tahan terhadap prompt injection dan jailbreak.
- **Konteks:** [Can LLMs Follow Simple Rules?](https://arxiv.org/abs/2311.04235) — RuLES menguji apakah LLM dapat mengikuti aturan sederhana dari pengembang dalam skenario terprogram.
- **Spesifikasi:** [OpenAI Model Spec (2025/04/11)](https://model-spec.openai.com/2025-04-11.html) — Spesifikasi perilaku model OpenAI yang menetapkan rantai komando dan tingkat otoritas instruksi.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
