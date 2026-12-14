---
layout: default
title: "ActDiff"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# ActDiff

*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Diagnostik white-box yang mengisolasi jejak finetuning dengan membandingkan hidden state model dasar dan model hasil finetuning pada gambar yang makin terdegradasi. Alat ini menunjukkan bahwa finetuning domain sempit memasang prior domain yang membuat [Vision-Language Model](Vision-Language%20Model.md) kurang memperhatikan gambar.

---

## Poin Utama

- **Prior Domain Menetap:** Finetuning sempit memasang pergeseran hidden state yang tidak bergantung input, sehingga model condong ke keluaran bergaya domain apa pun bukti visualnya. [1]
- **Cara Kerja:** Jejak diisolasi dengan mengurangkan hidden state model dasar dari model hasil finetuning pada gambar yang makin rusak; jejak ini ringkas dan bertahan pada input kosong maupun derau Gaussian. [1]
- **Hasil:** Mengurangkan jejak saat inferensi memulihkan 54% penurunan akurasi MMStar pada domain BIOMED. [1]
- **Akar Model Diffing:** Pada LLM, finetuning sempit juga meninggalkan bias aktivasi yang terbaca, dan *steering* dengan selisih itu menghasilkan teks mirip data finetuning. [2][3]

| Fenomena Terkait | Temuan | Sumber |
|---|---|---|
| **Visual Tidak Diperlukan** | Banyak soal benchmark LVLM dapat dijawab tanpa gambar; MMStar disusun untuk mengatasinya | [4] |
| **Kebutaan Visual** | MLLM gagal pada pola visual dasar akibat keterbatasan embedding CLIP | [5] |
| **Halusinasi Objek** | LVLM menyebut objek yang tidak ada di gambar | [6] |
| **Prior Unimodal** | Membandingkan keluaran dari gambar asli dan terdistorsi mengurangi ketergantungan pada prior | [7] |

> **⚠️ Batasan / Risiko**
>
> Finetuning dapat mendistorsi fitur pralatih dan menurunkan kinerja di luar distribusi [8], dan finetuning sempit bahkan dapat memicu misalignment luas yang tidak terkait domainnya [9]; ActDiff baru menguji sebagian kecil domain dan model.

---

## Contoh / Penerapan

- **Audit Model Domain:** Diagnostik ini membantu mendeteksi apakah VLM medis benar-benar membaca gambar atau hanya terdengar ahli. [1]
- **Agen Interpretabilitas:** Agen berbasis LLM yang diberi akses ke bias aktivasi lebih mampu mengenali domain finetuning. [2]
- **Di Wiki Ini:** Dirujuk oleh [Riset AI Terbaru arXiv Oktober-November 2026](Riset%20AI%20Terbaru%20arXiv%20Oktober-November%202026.md); baca juga [Interpretability](Interpretability.md) dan [Hallucination](Hallucination.md).

---

## Keterkaitan Konsep

- **Induk:** [Vision-Language Model](Vision-Language%20Model.md)
- **Terkait:** [Interpretability](Interpretability.md), [Out-Of-Distribution](Out-Of-Distribution.md), [Hallucination](Hallucination.md)

---

## Sumber

- **[1]:** [The Illusion of Expertise](https://arxiv.org/abs/2611.39855v1) — Menunjukkan finetuning domain sempit membuat VLM terdengar ahli tetapi kurang memperhatikan gambar, dan memperkenalkan diagnostik ActDiff.
- **[2]:** [Narrow Finetuning Leaves Clearly Readable Traces in Activation Differences](https://arxiv.org/abs/2510.13900v3) — Menunjukkan finetuning sempit meninggalkan bias aktivasi yang dapat dibaca dengan alat model diffing untuk mengenali domain finetuning.
- **[3]:** [Sparse Crosscoders for Cross-Layer Features and Model Diffing](https://transformer-circuits.pub/2024/crosscoders/index.html) — Riset Anthropic tentang crosscoder renggang untuk fitur lintas lapisan dan perbandingan (diffing) antarmodel.
- **[4]:** [Are We on the Right Way for Evaluating Large Vision-Language Models?](https://arxiv.org/abs/2403.20330) — Menemukan banyak soal benchmark LVLM tidak memerlukan konten visual dan terdampak kebocoran data pelatihan.
- **[5]:** [Eyes Wide Shut? Exploring the Visual Shortcomings of Multimodal LLMs](https://arxiv.org/abs/2401.06209) — Mengidentifikasi pasangan gambar yang buta bagi CLIP dan membangun benchmark MMVP untuk kelemahan visual MLLM.
- **[6]:** [Evaluating Object Hallucination in Large Vision-Language Models](https://arxiv.org/abs/2305.10355) — Studi sistematis pertama tentang halusinasi objek pada LVLM dan pengaruh instruksi visual terhadapnya.
- **[7]:** [Visual Contrastive Decoding](https://arxiv.org/abs/2311.16922) — Metode tanpa pelatihan yang membandingkan distribusi keluaran dari input visual asli dan terdistorsi untuk mengurangi halusinasi objek.
- **[8]:** [Fine-Tuning can Distort Pretrained Features and Underperform Out-of-Distribution](https://arxiv.org/abs/2202.10054) — Menunjukkan fine-tuning penuh rata-rata 2% lebih akurat di dalam distribusi tetapi 7% lebih buruk di luar distribusi dibanding linear probing.
- **[9]:** [Emergent Misalignment](https://arxiv.org/abs/2502.17424) — Menunjukkan finetuning sempit untuk menulis kode tidak aman memicu perilaku tidak selaras pada berbagai prompt yang tidak terkait.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
