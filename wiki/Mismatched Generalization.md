---
layout: default
title: "Mismatched Generalization"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# Mismatched Generalization

*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Kegagalan pelatihan keamanan menjangkau domain yang sudah dikuasai kemampuan model. Terkait dengan [Jailbreak](Jailbreak.md) dan [AI Safety](AI%20Safety.md).

---

## Poin Utama

- **Pasangan:** Satu dari dua hipotesis penyebab [Jailbreak](Jailbreak.md), bersama tujuan yang bersaing.
- **Temuan:** Kerentanan bertahan meskipun model telah dilatih keamanannya.
- **Kaitan:** Lihat [AI Safety](AI%20Safety.md).
- **Bahasa Langka:** Menerjemahkan prompt berbahaya ke bahasa bersumber daya rendah dapat menembus pengaman GPT-4, karena pelatihan keamanan tidak menjangkau bahasa tersebut.

---

## Contoh / Penerapan

- **Di Wiki Ini:** Dirujuk oleh [Jailbreak](Jailbreak.md); baca juga [AI Safety](AI%20Safety.md).

---

## Keterkaitan Konsep

- **Induk:** [Jailbreak](Jailbreak.md)
- **Terkait:** [AI Safety](AI%20Safety.md), [Out-Of-Distribution](Out-Of-Distribution.md)

---

## Sumber

- **Makalah:** [Jailbroken](https://arxiv.org/abs/2307.02483) — Menjelaskan keberhasilan jailbreak lewat dua mode kegagalan: tujuan yang bersaing dan generalisasi yang tidak sepadan.
- **Konteks:** [Universal and Transferable Adversarial Attacks on Aligned Language Models](https://arxiv.org/abs/2307.15043) — Serangan akhiran adversarial otomatis yang universal dan dapat ditransfer untuk membobol model yang telah diselaraskan.
- **Makalah:** [Low-Resource Languages Jailbreak GPT-4](https://arxiv.org/abs/2310.02446) — Menunjukkan terjemahan prompt berbahaya ke bahasa bersumber daya rendah dapat membobol pengaman GPT-4.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
