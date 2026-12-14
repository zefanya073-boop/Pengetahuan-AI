---
layout: default
title: "Hallucination"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# Hallucination

*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Halusinasi adalah pernyataan masuk akal tetapi keliru yang dihasilkan [Large Language Model](Large%20Language%20Model.md), termasuk isi yang tidak sesuai dengan konteks yang diberikan. Masalah ini mengurangi keandalan sistem AI dan menjadi perhatian [AI Safety](AI%20Safety.md). [1][2]

---

## Poin Utama

- **Penyebab:** Pelatihan dan evaluasi memberi imbalan untuk menebak daripada mengakui ketidakpastian. [3]
- **Saran Evaluasi:** Penskoran [Benchmark](Benchmark.md) dominan perlu diubah agar tidak menghukum jawaban yang mengakui ketidakpastian. [3]
- **TruthfulQA:** Model terbaik saat itu jujur pada 58% dari 817 pertanyaan, manusia 94%, dan model terbesar umumnya paling tidak jujur. [4]
- **FActScore:** Memecah teks panjang menjadi fakta atomik; ChatGPT saat itu hanya mencapai 58% pada biografi tokoh. [5]
- **RAG:** [Retrieval-Augmented Generation](Retrieval-Augmented%20Generation.md) menghasilkan teks lebih faktual daripada baseline parametrik, tetapi survei mencatat masih ada keterbatasan. [6][7]
- **Deteksi:** Metodenya mencakup verifikasi klaim, entropi semantik, self-consistency, dan [LLM Judge](LLM%20Judge.md). [8]

> **⚠️ Batasan / Risiko**
>
> Teknik prompt seperti mengizinkan jawaban "tidak tahu" dan verifikasi sitasi mengurangi halusinasi tetapi tidak menghilangkannya. [2]

---

## Contoh / Penerapan

- **Mitigasi Prompt:** Anthropic menyarankan mengizinkan model menjawab "tidak tahu", mengutip langsung dokumen, dan memverifikasi klaim dengan sitasi; lihat [Context Engineering](Context%20Engineering.md). [2]
- **Multimodal:** HalluWord menyediakan 91.869 respons dari enam [Vision-Language Model](Vision-Language%20Model.md) dengan anotasi halusinasi tingkat kata. [9]

---

## Keterkaitan Konsep

- **Induk:** [AI Safety](AI%20Safety.md)
- **Terkait:** [Large Language Model](Large%20Language%20Model.md), [Retrieval-Augmented Generation](Retrieval-Augmented%20Generation.md), [LLM Judge](LLM%20Judge.md)

---

## Sumber

- **[1]:** [Why language models hallucinate (OpenAI)](https://openai.com/index/why-language-models-hallucinate/) — Riset OpenAI yang menjelaskan halusinasi model bahasa dan bagaimana evaluasi yang lebih baik meningkatkan keandalan.
- **[2]:** [Reduce hallucinations (Claude Platform Docs)](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations) — Panduan Anthropic untuk menekan halusinasi dengan mengizinkan ketidakpastian, kutipan langsung, dan verifikasi sitasi.
- **[3]:** [Why Language Models Hallucinate](https://arxiv.org/abs/2509.04664v1) — Berargumen model bahasa berhalusinasi karena pelatihan dan evaluasi memberi imbalan pada tebakan alih-alih mengakui ketidakpastian.
- **[4]:** [TruthfulQA](https://arxiv.org/abs/2109.07958v2) — TruthfulQA: 817 pertanyaan di 38 kategori untuk mengukur apakah model meniru kepalsuan umum manusia.
- **[5]:** [FActScore](https://arxiv.org/abs/2305.14251v2) — FActScore memecah teks panjang menjadi fakta atomik dan mengukur persentase yang didukung sumber.
- **[6]:** [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401v4) — RAG menggabungkan memori parametrik dengan pengambilan dokumen untuk tugas padat pengetahuan.
- **[7]:** [A Survey on Hallucination in Large Language Models](https://arxiv.org/abs/2311.05232v2) — Survei taksonomi, penyebab, deteksi, dan mitigasi halusinasi pada LLM.
- **[8]:** [Plausible but Ungrounded](https://arxiv.org/abs/2611.39468v1) — Tinjauan yang menjelaskan mengapa LLM berhalusinasi dan bagaimana kesalahan itu dapat dideteksi serta dikurangi.
- **[9]:** [HalluWord](https://arxiv.org/abs/2611.40884v1) — HalluWord: dataset 91.869 anotasi tingkat kata untuk melatih detektor halusinasi yang dapat dipakai lintas VLM.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
