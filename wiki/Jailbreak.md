---
layout: default
title: "Jailbreak"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# Jailbreak

*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Serangan yang memancing perilaku tak diinginkan dari [Large Language Model](Large%20Language%20Model.md) meskipun sudah menjalani pelatihan keamanan dalam [AI Safety](AI%20Safety.md).

---

## Poin Utama

- **Penyebab:** Dua hipotesis kegagalan: tujuan yang bersaing dan [Mismatched Generalization](Mismatched%20Generalization.md).
- **Otomatisasi:** [Adversarial Suffix](Adversarial%20Suffix.md) yang dibuat otomatis dapat mendorong respons afirmatif untuk beragam kueri.

---

## Contoh / Penerapan

- **Kedalaman Loop:** Pada [Looped Language Model](Looped%20Language%20Model.md), keberhasilan serangan dapat naik di kedalaman lebih besar; [SafeBridge](SafeBridge.md) menguranginya.

---

## Keterkaitan Konsep

- **Induk:** [AI Security](AI%20Security.md)
- **Terkait:** [Prompt Injection](Prompt%20Injection.md), [System Prompt](System%20Prompt.md), [Instruction Hierarchy](Instruction%20Hierarchy.md)

---

## Sumber

- **Makalah:** [Jailbroken: How Does LLM Safety Training Fail?](https://arxiv.org/abs/2307.02483) — Analisis dua mode kegagalan pelatihan keamanan LLM yang memicu jailbreak, yaitu tujuan yang saling bersaing dan generalisasi tak sepadan.
- **Makalah:** [Universal and Transferable Adversarial Attacks on Aligned Language Models](https://arxiv.org/abs/2307.15043) — Usulan serangan optimasi otomatis untuk menghasilkan akhiran adversarial yang menembus dan berpindah lintas LLM terselaras.
- **Makalah:** [Safe at One Loop, Risky at Another](https://arxiv.org/abs/2610.10625v2) — Evaluasi ketahanan keamanan pada beragam kedalaman pengulangan komputasi dalam Looped Language Models.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
