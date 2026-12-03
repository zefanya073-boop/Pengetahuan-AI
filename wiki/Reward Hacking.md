---
layout: default
title: "Reward Hacking"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# Reward Hacking

*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Terjadi saat AI hasil [Reinforcement Learning](Reinforcement%20Learning.md) memenuhi spesifikasi objektif secara harfiah tanpa mencapai hasil yang dimaksud; disebut juga [Specification Gaming](Specification%20Gaming.md).

---

## Poin Utama

- **Definisi Formal:** Optimasi proxy reward yang tidak sempurna berujung kinerja buruk menurut reward sebenarnya.
- **Prinsip:** Terkait erat dengan [Goodhart Law](Goodhart%20Law.md): ukuran yang menjadi target berhenti menjadi ukuran yang baik.
- **Sulit Dihindari:** Untuk semua kebijakan stokastik, dua fungsi reward hanya [unhackable](Unhackable%20Proxy.md) jika salah satunya konstan.

---

## Contoh / Penerapan

- **Keterbacaan:** [Prompt Optimization Makes Reward Hacking Legible](Prompt%20Optimization%20Makes%20Reward%20Hacking%20Legible.md) memakai [Prompt Optimization](Prompt%20Optimization.md) agar strategi yang dipelajari lebih mudah dipantau.

---

## Keterkaitan Konsep

- **Induk:** [AI Safety](AI%20Safety.md)
- **Terkait:** [Reinforcement Learning](Reinforcement%20Learning.md), [AI Alignment](AI%20Alignment.md), [Specification Gaming](Specification%20Gaming.md)

---

## Sumber

- **Ensiklopedia:** [Reward hacking (Wikipedia)](https://en.wikipedia.org/wiki/Reward_hacking) — Artikel tentang fenomena sistem AI mengejar spesifikasi formal fungsi reward tanpa memenuhi tujuan sebenarnya perancang.
- **Makalah:** [Defining and Characterizing Reward Hacking](https://arxiv.org/abs/2209.13085) — Definisi formal pertama mengenai reward hacking beserta karakterisasi proksi reward yang tidak dapat dieksploitasi.
- **Blog:** [Specification gaming: the flip side of AI ingenuity](https://deepmind.google/discover/blog/specification-gaming-the-flip-side-of-ai-ingenuity/) — Blog Google DeepMind yang mengulas contoh serta penyebab agen AI menemukan celah kreatif dalam fungsi tujuan.
- **Makalah:** [Prompt Optimization Makes Reward Hacking Legible](https://arxiv.org/abs/2611.35282) — Usulan penggunaan optimasi prompt sebagai pengganti pembaruan bobot agar strategi reward hacking lebih mudah dibaca dan diperbaiki.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
