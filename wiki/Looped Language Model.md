---
layout: default
title: "Looped Language Model"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# Looped Language Model

*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Model bahasa yang memakai parameter bersama berulang kali pada beberapa kedalaman rekuren. Terkait dengan [Large Language Model](Large%20Language%20Model.md) dan [SafeBridge](SafeBridge.md).

---

## Poin Utama

- **Efisiensi:** Menskalakan kemampuan secara hemat parameter.
- **Keamanan:** Keberhasilan [Jailbreak](Jailbreak.md) dapat naik pada kedalaman lebih besar.
- **Kaitan:** Lihat [SafeBridge](SafeBridge.md).
- **Akar Gagasan:** Universal Transformers menerapkan blok transformer yang sama secara berulang dengan jumlah langkah adaptif.

---

## Contoh / Penerapan

- **Di Wiki Ini:** Dirujuk oleh [Jailbreak](Jailbreak.md) dan [Riset AI arXiv 1-28 Oktober 2026](Riset%20AI%20arXiv%201-28%20Oktober%202026.md); baca juga [SafeBridge](SafeBridge.md).

---

## Keterkaitan Konsep

- **Induk:** [Large Language Model](Large%20Language%20Model.md)
- **Terkait:** [SafeBridge](SafeBridge.md), [Transformer](Transformer.md)

---

## Sumber

- **Makalah:** [Safe at One Loop, Risky at Another](https://arxiv.org/abs/2610.10625v2) — Menunjukkan keselamatan LoopLM berbeda antar kedalaman rekuren sehingga perlu penyelarasan di setiap kedalaman.
- **Konteks:** [Looped Transformers as Optimizers](https://arxiv.org/abs/2609.37379v1) — Mengkaji prinsip desain looped Transformer sebagai pengoptimal iteratif untuk penskalaan kedalaman.
- **Makalah:** [Universal Transformers](https://arxiv.org/abs/1807.03819) — Universal Transformers menerapkan blok Transformer bersama secara berulang dengan jumlah langkah adaptif.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
