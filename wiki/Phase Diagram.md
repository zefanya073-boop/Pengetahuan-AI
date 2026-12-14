---
layout: default
title: "Phase Diagram"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# Phase Diagram

*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Diagram yang menunjukkan kondisi tempat fase berbeda terjadi dan hidup berdampingan dalam kesetimbangan. Selain alat klasik ilmu material, diagram fase kini dipetakan otomatis dengan [Machine Learning](Machine%20Learning.md) dan agen LLM.

---

## Poin Utama

- **Dasar:** Diagram fase dijelaskan lewat termodinamika, reaksi eutektik dan peritektik, aturan fase Gibbs, kurva pendinginan, dan aturan tuas. [1]
- **Transisi Fase Eksak:** Onsager menghitung fungsi partisi eksak model Ising dua dimensi dan suhu kritis transisi keteraturan; lihat [Spin System](Spin%20System.md). [2]
- **ML Fase Materi:** Jaringan saraf yang dilatih pada konfigurasi spin Monte Carlo mendeteksi parameter keteraturan dan fase topologis [3], termasuk fase kuantum dengan masalah tanda fermion. [4]
- **Tanpa Label:** PCA dan autoencoder variasional menemukan parameter keteraturan model Ising dan XY tanpa label [5][6]; metode "confusion" melatih pada label yang sengaja salah untuk menemukan titik transisi. [7]

| Pendekatan | Contoh | Sumber |
|---|---|---|
| **Terawasi** | Klasifikasi fase dari konfigurasi spin | [3][4] |
| **Tak Terawasi** | PCA dan VAE pada keadaan Monte Carlo | [5][6] |
| **Agen LLM** | [Phasonaut](Phasonaut.md) memetakan diagram fase dari nol lewat [Active Learning](Active%20Learning.md) | [8] |

> **⚠️ Batasan / Risiko**
>
> Klasifikasi fase berbasis ML sering memberi sedikit wawasan kualitatif dan terbatas pada kelas sistem tertentu, masalah yang ingin diatasi pendekatan agen. [8]

---

## Contoh / Penerapan

- **Fisika Spin:** Phasonaut memulihkan diagram fase sistem spin klasik dan kuantum dengan presisi substansial. [8]
- **Di Wiki Ini:** Dirujuk oleh [Phasonaut](Phasonaut.md); baca juga [Spin System](Spin%20System.md).

---

## Keterkaitan Konsep

- **Induk:** [AI For Science](AI%20For%20Science.md)
- **Terkait:** [Spin System](Spin%20System.md), [Phasonaut](Phasonaut.md)

---

## Sumber

- **[1]:** [Phase Diagrams and Solidification (DoITPoMS)](https://www.doitpoms.ac.uk/tlplib/phase-diagrams/index.php) — Paket ajar Universitas Cambridge tentang diagram fase dan solidifikasi.
- **[2]:** [Crystal Statistics. I. A Two-Dimensional Model with an Order-Disorder Transition](https://journals.aps.org/pr/abstract/10.1103/PhysRev.65.117) — Solusi eksak Onsager untuk model Ising dua dimensi (Phys. Rev. 1944).
- **[3]:** [Machine learning phases of matter](https://arxiv.org/abs/1605.01735) — Jaringan saraf mendeteksi parameter keteraturan dan fase topologis dari konfigurasi spin.
- **[4]:** [Machine learning quantum phases of matter beyond the fermion sign problem](https://arxiv.org/abs/1608.07848) — CNN menemukan transisi fase kuantum dari fungsi Green QMC.
- **[5]:** [Discovering Phase Transitions with Unsupervised Learning](https://arxiv.org/abs/1606.00318) — PCA pada konfigurasi spin model Ising.
- **[6]:** [Unsupervised learning of phase transitions](https://arxiv.org/abs/1703.02435) — PCA dan VAE pada model Ising 2D dan XY 3D.
- **[7]:** [Learning phase transitions by confusion](https://arxiv.org/abs/1610.02048) — Menemukan transisi dari kinerja jaringan yang dilatih pada label sengaja salah.
- **[8]:** [Fully Automated Discovery of Phase Diagrams Using Agentic Large Language Models](https://arxiv.org/abs/2611.26749) — Phasonaut, kerangka dua agen LLM untuk memetakan diagram fase.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
