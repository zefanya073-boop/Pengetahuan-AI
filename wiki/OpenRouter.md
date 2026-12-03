---
layout: default
title: "OpenRouter"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# OpenRouter

*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Gerbang API terpadu dan katalog ratusan [Large Language Model](Large%20Language%20Model.md) dari beragam penyedia melalui antarmuka kompatibel OpenAI. Layanan ini mendukung perutean penyedia otomatis serta dipakai dalam audit keamanan skala besar seperti [Nevan](Nevan.md).

---

## Poin Utama

- **Akses Terpadu:** Menyediakan satu titik akhir API dan kunci tunggal untuk memanggil ratusan model komersial maupun sumber terbuka dari banyak infrastruktur.
- **Perutean & Failover:** Mendukung pengaturan prioritas penyedia (*provider routing*) serta *fallback* otomatis saat terjadi batas laju (*rate limit*) atau gangguan layanan.
- **Pengelolaan Biaya:** Memusatkan pemantauan pemakaian, batas anggaran, dan perbandingan harga antarpenyedia pada satu dasbor.
- **Skala Audit Nevan:** Dalam audit [Nevan](Nevan.md), sebanyak 363 model teks dari katalog OpenRouter diuji dan flag rahasia bocor dari 296 model.

> **⚠️ Batasan / Risiko**
>
> Penambahan lapisan perantara memerlukan perhatian pada kebijakan retensi data penyedia hilir serta potensi perbedaan perilaku model antar-host.

---

## Contoh / Penerapan

- **Integrasi Coding Agent:** Dipakai sebagai penyedia bawaan di [OpenCode](OpenCode.md) untuk berpindah model cepat atau mengatur fallback otomatis saat sesi coding panjang.
- **Di Wiki Ini:** Dirujuk oleh [Nevan](Nevan.md) dan [OpenCode](OpenCode.md); terkait keamanan [System Prompt](System%20Prompt.md).

---

## Keterkaitan Konsep

- **Induk:** [Large Language Model](Large%20Language%20Model.md)
- **Terkait:** [OpenCode](OpenCode.md), [System Prompt](System%20Prompt.md), [Inference](Inference.md)

---

## Sumber

- **Dokumentasi:** [OpenRouter Quickstart](https://openrouter.ai/docs/quickstart) — Panduan memulai OpenRouter untuk mengakses banyak model lewat satu API yang kompatibel.
- **Dokumentasi:** [Provider Routing (OpenRouter)](https://openrouter.ai/docs/features/provider-routing) — Dokumentasi pengaturan perutean permintaan ke berbagai penyedia model, termasuk urutan dan fallback.
- **Katalog:** [OpenRouter Models](https://openrouter.ai/models) — Katalog lebih dari 700 LLM dengan perbandingan harga, panjang konteks, dan benchmark.
- **Makalah:** [Nevan](https://arxiv.org/abs/2611.21956) — Audit penegakan hierarki instruksi pada 363 model OpenRouter yang menjaga flag rahasia di system prompt.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
