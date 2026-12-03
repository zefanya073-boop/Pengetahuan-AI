---
layout: default
title: "SafeBridge"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# SafeBridge

*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Metode alignment untuk [Looped Language Model](Looped%20Language%20Model.md) di berbagai kedalaman rekuren. Terkait dengan [AI Alignment](AI%20Alignment.md).

---

## Poin Utama

- **Komponen:** Kontrol ringan per kedalaman, penjembatanan state selektif, dan supervisi keamanan bersama.
- **Hasil:** Mengurangi keberhasilan serangan [Jailbreak](Jailbreak.md) secara substansial.
- **Kaitan:** Lihat [Looped Language Model](Looped%20Language%20Model.md).
- **Latar Arsitektur:** Model berulang mewarisi gagasan Universal Transformers yang menerapkan blok sama berkali-kali.

---

## Contoh / Penerapan

- **Di Wiki Ini:** Dirujuk oleh [Jailbreak](Jailbreak.md) dan [Riset AI arXiv 1-28 Oktober 2026](Riset%20AI%20arXiv%201-28%20Oktober%202026.md); baca juga [Looped Language Model](Looped%20Language%20Model.md).

---

## Keterkaitan Konsep

- **Induk:** [AI Alignment](AI%20Alignment.md)
- **Terkait:** [Jailbreak](Jailbreak.md), [Looped Language Model](Looped%20Language%20Model.md)

---

## Sumber

- **Makalah:** [Safe at One Loop, Risky at Another](https://arxiv.org/abs/2610.10625v2) — Menunjukkan keselamatan LoopLM berbeda antar kedalaman rekuren dan mengusulkan SafeBridge untuk menyelaraskannya.
- **Konteks:** [Jailbroken: How Does LLM Safety Training Fail?](https://arxiv.org/abs/2307.02483) — Menjelaskan keberhasilan jailbreak lewat dua mode kegagalan: tujuan yang bersaing dan generalisasi yang tidak sepadan.
- **Konteks:** [Universal Transformers](https://arxiv.org/abs/1807.03819) — Universal Transformers menerapkan blok Transformer bersama secara berulang dengan jumlah langkah adaptif.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
