---
layout: default
title: "Adversarial Suffix"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# Adversarial Suffix

*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Akhiran yang ditempelkan pada kueri untuk memaksimalkan peluang [Large Language Model](Large%20Language%20Model.md) memberi respons afirmatif alih-alih menolak. Terkait dengan [Jailbreak](Jailbreak.md).

---

## Poin Utama

- **Otomatis:** Akhiran dibuat otomatis, bukan rekayasa manual seperti kebanyakan [Jailbreak](Jailbreak.md) sebelumnya.
- **Kuantisasi:** Ada akhiran yang tidak berbahaya bagi model penuh tetapi menembus model terkuantisasi.
- **Kaitan:** Lihat [AI Security](AI%20Security.md).
- **Pertahanan:** SmoothLLM mengacak karakter pada beberapa salinan prompt lalu menggabungkan hasilnya, karena akhiran adversarial rapuh terhadap perubahan kecil.

---

## Contoh / Penerapan

- **Di Wiki Ini:** Dirujuk oleh [Jailbreak](Jailbreak.md); baca juga [AI Security](AI%20Security.md).

---

## Keterkaitan Konsep

- **Induk:** [Jailbreak](Jailbreak.md)
- **Terkait:** [AI Security](AI%20Security.md), [Prompt Injection](Prompt%20Injection.md)

---

## Sumber

- **Makalah:** [Universal and Transferable Adversarial Attacks on Aligned Language Models](https://arxiv.org/abs/2307.15043) — Usulan metode optimasi otomatis akhiran adversarial yang dapat menembus dan berpindah lintas LLM terselaras.
- **Makalah:** [Jagged Robustness](https://arxiv.org/abs/2611.27424) — Audit ketidakmerataan transfer keamanan dan ketahanan LLM di bawah kompresi kuantisasi parameter.
- **Pertahanan:** [SmoothLLM](https://arxiv.org/abs/2310.03684) — Pertahanan pengacakan karakter pada beberapa salinan prompt untuk melumpuhkan serangan jailbreak berbasis akhiran adversarial.
- **Situs Proyek:** [LLM Attacks](https://llm-attacks.org/) — Halaman proyek resmi penelitian serangan adversarial universal pada LLM dari tim Carnegie Mellon dan mitra.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
