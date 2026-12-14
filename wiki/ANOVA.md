---
layout: default
title: "ANOVA"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# ANOVA

*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Analysis of variance, teknik statistik untuk menguji hipotesis bahwa rata-rata dua kelompok atau lebih sama, dengan membandingkan variasi antarkelompok terhadap variasi di dalam kelompok. Dalam riset [Machine Learning](Machine%20Learning.md), ANOVA dipakai untuk menguji apakah perbedaan skor antarmodel pada [Benchmark](Benchmark.md) bermakna secara statistik.

---

## Poin Utama

- **Prinsip:** Rata-rata tiap level dibandingkan dengan rata-rata keseluruhan (*grand mean*), lalu variasi antarlevel dibandingkan dengan variasi di dalam level; dari sinilah nama "analisis varians". [1][2]
- **Asumsi:** Uji klasik mengandaikan populasi berdistribusi normal, sampel independen, dan varians antarkelompok setara. [2][3]
- **Lanjutan:** Penolakan hipotesis nol hanya menyatakan ada rata-rata yang berbeda; uji *post hoc* seperti Tukey HSD diperlukan untuk menentukan pasangan mana yang berbeda. [4][7]

| Varian / Uji Terkait | Kegunaan | Sumber |
|---|---|---|
| **ANOVA Satu Arah** | Satu faktor dengan beberapa level: $y_{ij} = m + a_i + \epsilon_{ij}$ | [1] |
| **ANOVA Dua Arah Bersilang** | Dua faktor; mengestimasi efek utama dan interaksi | [5] |
| **Tukey HSD** | Uji *post hoc* perbandingan berpasangan antarrata-rata | [4] |
| **Levene** | Menguji kesamaan varians; alternatif Bartlett bila data tidak normal | [6] |
| **Kruskal-Wallis** | Versi nonparametrik ANOVA yang menguji kesamaan median | [7] |

> **⚠️ Batasan / Risiko**
>
> Bila asumsi normalitas atau kesamaan varians dilanggar, hasil uji F klasik dapat menyesatkan; gunakan uji Levene untuk memeriksa varians dan Kruskal-Wallis sebagai alternatif nonparametrik. [6][7]

---

## Contoh / Penerapan

- **Python:** `scipy.stats.f_oneway` menjalankan ANOVA satu arah untuk dua kelompok atau lebih, termasuk ukuran sampel berbeda. [3]
- **Model Linear:** `statsmodels` `anova_lm` menyusun tabel ANOVA dari satu atau lebih model linear dengan pilihan jumlah kuadrat tipe I, II, atau III. [8]
- **R:** Fungsi `aov` mencocokkan model ANOVA melalui pemanggilan `lm`. [9]
- **Di Wiki Ini:** Dirujuk oleh [ShellBench](ShellBench.md); baca juga [Benchmark](Benchmark.md).

---

## Keterkaitan Konsep

- **Induk:** [Machine Learning](Machine%20Learning.md)
- **Terkait:** [ShellBench](ShellBench.md), [Benchmark](Benchmark.md)

---

## Sumber

- **[1]:** [NIST/SEMATECH e-Handbook: One-Way ANOVA](https://www.itl.nist.gov/div898/handbook/ppc/section2/ppc231.htm) — Menjelaskan model ANOVA satu arah dengan satu faktor, beberapa level, dan perbandingan variasi dalam serta antarlevel.
- **[2]:** [NIST/SEMATECH e-Handbook: Are the Means Equal?](https://www.itl.nist.gov/div898/handbook/prc/section4/prc43.htm) — Memperkenalkan ANOVA sebagai teknik menguji kesamaan rata-rata beberapa populasi berdistribusi normal.
- **[3]:** [scipy.stats.f_oneway (SciPy)](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.f_oneway.html) — Dokumentasi fungsi SciPy untuk uji ANOVA satu arah beserta asumsi sampel independen, normalitas, dan homogenitas varians.
- **[4]:** [scipy.stats.tukey_hsd (SciPy)](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.tukey_hsd.html) — Dokumentasi uji Tukey HSD sebagai uji post hoc untuk membandingkan rata-rata setiap pasangan sampel.
- **[5]:** [NIST/SEMATECH e-Handbook: Two-Way Crossed ANOVA](https://www.itl.nist.gov/div898/handbook/ppc/section2/ppc232.htm) — Menjelaskan ANOVA dua arah bersilang untuk mengestimasi efek utama tiap faktor serta interaksinya.
- **[6]:** [scipy.stats.levene (SciPy)](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.levene.html) — Dokumentasi uji Levene untuk kesamaan varians sebagai alternatif uji Bartlett bila data menyimpang dari normal.
- **[7]:** [scipy.stats.kruskal (SciPy)](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.kruskal.html) — Dokumentasi uji Kruskal-Wallis H sebagai versi nonparametrik ANOVA yang menguji kesamaan median kelompok.
- **[8]:** [statsmodels.stats.anova.anova_lm](https://www.statsmodels.org/stable/generated/statsmodels.stats.anova.anova_lm.html) — Dokumentasi fungsi statsmodels yang menyusun tabel ANOVA dari model linear dengan jumlah kuadrat tipe I, II, atau III.
- **[9]:** [R Documentation: aov](https://stat.ethz.ch/R-manual/R-devel/library/stats/html/aov.html) — Dokumentasi fungsi R untuk mencocokkan model analisis varians melalui pemanggilan lm.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
