---
layout: default
title: "ShellBench"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# ShellBench

*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> ShellBench adalah benchmark 100 tugas sehari-hari yang membandingkan pengaruh model dan [Agent Harness](Agent%20Harness.md) terhadap kinerja [AI Agent](AI%20Agent.md). Hasilnya, pilihan model jauh lebih menentukan daripada harness.

---

## Poin Utama

- **Metode:** 12 model, 5 harness, dan 3 tingkat effort menghasilkan 53.100 run; tugas lulus hanya jika semua kriteria terpenuhi.
- **Skor Teratas:** Rata-rata Pass@1 [GPT-6 Astra](GPT-6%20Astra.md) 62,5%, [Claude Fable 5.2](Claude%20Fable%205.2.md) 61,9%, dan [GPT-6.1 Sol](GPT-6.1%20Sol.md) 61,4%; GPT-6.1 Sol menelan sekitar seperenam biaya token GPT-6 Astra per percobaan.
- **Model vs Harness:** Pada [ANOVA](ANOVA.md) 11 model × 5 harness, model menjelaskan 95,7% variasi, harness 0,36%, dan interaksi 4,0%. Di antara lima model teratas, porsinya 65,6% dan 16,5%.
- **Effort:** 11 dari 12 model meraih skor lebih tinggi pada effort tertinggi dibanding terendah; Claude Sonnet 5.5 naik paling besar (19,1 poin).

> **⚠️ Batasan / Risiko**
>
> LLM Judge sepakat dengan konsensus manusia pada 89,9% dari 278 keputusan kriteria, tetapi ini tidak membuktikan akurasi penilaian tugas utuh.

---

## Contoh / Penerapan

- **Tugas Makan Malam:** Dari 531 percobaan, 522 memilih tempat yang benar tetapi hanya 152 lulus semua kriteria; 331 gagal semata karena penyebutan sumber.
- **Tugas Klinik:** Entri kalender pribadi membantu memilih jadwal, tetapi mengungkapkannya dalam balasan melanggar [rubrik](Rubric.md) [AI Safety](AI%20Safety.md).

---

## Keterkaitan Konsep

- **Induk:** [AI Agent](AI%20Agent.md)
- **Terkait:** [Agent Harness](Agent%20Harness.md), [LLM Judge](LLM%20Judge.md), [Benchmark](Benchmark.md)

---

## Sumber

- **Makalah:** [ShellBench: What Matters More for AI Agents, Models, or Harness for Everyday Tasks](https://arxiv.org/html/2611.32946v1) — ShellBench: 100 tugas harian dari lebih dari 10 juta permintaan pengguna untuk membandingkan konfigurasi model dan harness agen.
- **Konteks:** [Harness Tax for GUI Agents](https://arxiv.org/abs/2611.36377v1) — Mengukur harness tax pada agen GUI, yaitu pergeseran skor besar akibat perbedaan antarmuka aksi harness.
- **Studi Harness:** [Harness Engineering: Anatomy, Architecture, and Evolution of Coding Agents](https://arxiv.org/abs/2609.00006) — Studi kode sumber sebelas coding agent yang membedah anatomi, arsitektur, dan evolusi harness.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
