---
layout: default
title: "Large Language Model"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# Large Language Model

*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Model [Machine Learning](Machine%20Learning.md) berbasis [Transformer](Transformer.md) yang dilatih pada korpus teks sangat besar untuk [Natural Language Processing](Natural%20Language%20Processing.md), terutama pembuatan bahasa. Kemampuannya tumbuh seiring skala model, data, dan komputasi, lalu diselaraskan dengan maksud pengguna lewat penyetelan lanjutan.

---

## Poin Utama

- **Arsitektur:** [Transformer](Transformer.md) hanya memakai mekanisme attention tanpa rekurensi dan konvolusi, sehingga mudah diparalelkan; BERT memakai encoder dua arah, sedangkan keluarga GPT memakai decoder autoregresif.
- **Hukum Skala:** Loss turun mengikuti power-law terhadap ukuran model, data, dan komputasi; Chinchilla menunjukkan model dan jumlah token harus diskalakan setara agar optimal-komputasi.
- **Kemampuan Emergen:** Sebagian kemampuan tidak ada pada model kecil tetapi muncul pada model besar, sehingga tidak dapat diprediksi dari ekstrapolasi model kecil.
- **Penyelarasan:** Model lebih besar tidak otomatis mengikuti maksud pengguna; [Reinforcement Learning From Human Feedback](Reinforcement%20Learning%20From%20Human%20Feedback.md) membuat InstructGPT 1,3B lebih disukai penilai daripada GPT-3 175B.

| Tonggak | Temuan Utama | Dampak |
|---|---|---|
| Transformer (2017) | Attention saja, tanpa rekurensi | Fondasi arsitektur LLM modern |
| GPT-3 (2020) | 175B parameter, belajar dari beberapa contoh dalam prompt | [Few-Shot Learning](Few-Shot%20Learning.md) tanpa fine-tuning |
| Chinchilla (2022) | 70B dengan data 4× lebih banyak mengungguli Gopher 280B | Model besar sebelumnya kurang dilatih |
| InstructGPT (2022) | Fine-tuning dengan umpan balik manusia | Lebih jujur dan kurang toksik |

> **⚠️ Batasan / Risiko**
>
> LLM rentan [Hallucination](Hallucination.md), yakni menghasilkan konten masuk akal tetapi tidak faktual, sehingga keluarannya perlu diverifikasi untuk penggunaan yang menuntut keandalan.

---

## Contoh / Penerapan

- **Penalaran:** Prompt [Chain-of-Thought](Chain-of-Thought.md) dengan delapan contoh membuat model 540B mencapai akurasi terbaik di GSM8K, melampaui GPT-3 yang di-fine-tune dengan verifier.
- **Produk:** LLM menjadi dasar [Chatbot](Chatbot.md), [AI Agent](AI%20Agent.md), dan [Reasoning Model](Reasoning%20Model.md) untuk meringkas, menerjemahkan, menulis kode, dan menganalisis teks.

---

## Keterkaitan Konsep

- **Induk:** [Artificial Intelligence](Artificial%20Intelligence.md)
- **Terkait:** [Transformer](Transformer.md), [Hallucination](Hallucination.md), [System Prompt](System%20Prompt.md), [LLM Judge](LLM%20Judge.md)

---

## Sumber

- **[1]:** [Large language model (Wikipedia)](https://en.wikipedia.org/wiki/Large_language_model) — Ensiklopedia tentang LLM yang dilatih pada teks skala besar dan menjadi dasar chatbot modern.
- **[2]:** [Attention Is All You Need](https://arxiv.org/abs/1706.03762) — Memperkenalkan Transformer, arsitektur berbasis attention tanpa rekurensi atau konvolusi.
- **[3]:** [BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding](https://arxiv.org/abs/1810.04805) — Model representasi bahasa yang dilatih awal secara dua arah dan cukup ditambah satu lapisan keluaran untuk banyak tugas.
- **[4]:** [Language Models are Few-Shot Learners](https://arxiv.org/abs/2005.14165) — GPT-3 menunjukkan model bahasa besar dapat belajar tugas baru dari beberapa contoh dalam prompt tanpa fine-tuning.
- **[5]:** [Scaling Laws for Neural Language Models](https://arxiv.org/abs/2001.08361) — Loss model bahasa mengikuti power-law terhadap ukuran model, data, dan komputasi, sedangkan lebar atau kedalaman jaringan berpengaruh kecil.
- **[6]:** [Training Compute-Optimal Large Language Models](https://arxiv.org/abs/2203.15556) — Chinchilla 70B dengan data 4× lebih banyak mengungguli Gopher 280B dan GPT-3 karena model dan token diskalakan setara.
- **[7]:** [Emergent Abilities of Large Language Models](https://arxiv.org/abs/2206.07682) — Membahas kemampuan yang tidak ada pada model kecil tetapi muncul pada model besar sehingga tak dapat diekstrapolasi.
- **[8]:** [Training language models to follow instructions with human feedback](https://arxiv.org/abs/2203.02155) — InstructGPT hasil fine-tuning dengan umpan balik manusia; versi 1,3B lebih disukai daripada GPT-3 175B.
- **[9]:** [Chain-of-Thought Prompting Elicits Reasoning in Large Language Models](https://arxiv.org/abs/2201.11903) — Contoh langkah penalaran antara dalam prompt meningkatkan penalaran aritmetika, akal sehat, dan simbolik pada model besar.
- **[10]:** [A Survey of Large Language Models](https://arxiv.org/abs/2303.18223) — Survei perkembangan model bahasa dari statistik hingga LLM, mencakup pelatihan awal, adaptasi, pemanfaatan, dan evaluasi.
- **[11]:** [A Survey on Hallucination in Large Language Models](https://arxiv.org/abs/2311.05232) — Survei taksonomi, penyebab, deteksi, dan mitigasi halusinasi LLM yang menghasilkan konten masuk akal tetapi tidak faktual.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
