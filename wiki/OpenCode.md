---
layout: default
title: "OpenCode"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# OpenCode

*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> [Coding Agent](Coding%20Agent.md) sumber terbuka lintas antarmuka (terminal, desktop, dan ekstensi IDE) yang agnostik penyedia dan mendukung berbagai [Large Language Model](Large%20Language%20Model.md). Sering dipasangkan dengan [OpenRouter](OpenRouter.md) untuk akses banyak model melalui satu kunci API.

---

## Poin Utama

- **Agnostik Model:** Mendukung model dari berbagai penyedia termasuk Claude, GPT, Gemini, dan ratusan model lewat integrasi bawaan [OpenRouter](OpenRouter.md).
- **Konfigurasi Fleksibel:** Pengaturan penyedia, perutean, dan fallback dapat ditetapkan pada berkas proyek `opencode.json` tanpa terkunci pada satu vendor.
- **Ekosistem Terbuka:** Kode sumber tersedia secara terbuka di GitHub dengan dokumentasi resmi untuk integrasi alat, [Model Context Protocol](Model%20Context%20Protocol.md), dan alur kerja pengembang.
- **Penggunaan Riset:** Dipakai sebagai agen penyerang otomatis dalam studi audit kebocoran rahasia [Nevan](Nevan.md).

> **⚠️ Batasan / Risiko**
>
> Kebebasan menghubungkan banyak penyedia dan alat lokal memperluas permukaan serangan jika tidak diimbangi [Agent Sandboxing](Agent%20Sandboxing.md) dan pembatasan [Boundary Contracts](Boundary%20Contracts.md).

---

## Contoh / Penerapan

- **Alur Coding Harian:** Pengembang menjalankan `opencode` di terminal proyek lalu memilih penyedia lewat `/connect` dan daftar model lewat `/models`.
- **Di Wiki Ini:** Dirujuk oleh [Nevan](Nevan.md); pelengkap praktis bagi [Agent Harness](Agent%20Harness.md) dan [OpenRouter](OpenRouter.md).

---

## Keterkaitan Konsep

- **Induk:** [Coding Agent](Coding%20Agent.md)
- **Terkait:** [OpenRouter](OpenRouter.md), [Agent Harness](Agent%20Harness.md), [Model Context Protocol](Model%20Context%20Protocol.md)

---

## Sumber

- **Situs Resmi:** [OpenCode](https://opencode.ai/) — Situs resmi OpenCode, coding agent sumber terbuka yang terhubung dengan model dari lebih dari 200 penyedia.
- **Dokumentasi:** [OpenCode Documentation](https://opencode.ai/docs/) — Panduan instalasi OpenCode sebagai CLI, aplikasi desktop, web, atau Docker serta konfigurasi penyedia modelnya.
- **Repositori:** [anomalyco/opencode (GitHub)](https://github.com/anomalyco/opencode) — Repositori kode sumber resmi proyek coding agent terbuka OpenCode di GitHub.
- **Makalah:** [Nevan](https://arxiv.org/abs/2611.21956) — Studi Capture-the-Flag yang memakai OpenCode sebagai agen penyerang untuk menguji kebocoran rahasia system prompt pada 363 model OpenRouter.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
