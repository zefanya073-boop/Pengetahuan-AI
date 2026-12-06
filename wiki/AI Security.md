---
layout: default
title: "AI Security"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# AI Security

*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Disiplin keamanan komputer dan *adversarial machine learning* yang melindungi sistem AI—data latih, bobot model, antarmuka prompt, hingga alat eksternal—dari serangan disengaja sepanjang siklus hidupnya. Berbeda dari [AI Safety](AI%20Safety.md) yang juga mencakup kegagalan tak disengaja, AI Security berfokus pada pelaku ancaman aktif seperti [Prompt Injection](Prompt%20Injection.md), [Jailbreak](Jailbreak.md), dan peracunan data.

---

## Poin Utama

- **Taksonomi Serangan (NIST AI 100-2):** Mengelompokkan serangan *adversarial machine learning* dalam hierarki konseptual berdasarkan jenis metode ML, tahap siklus hidup serangan, serta tujuan, sasaran, kemampuan, dan pengetahuan penyerang.
- **Permukaan Serangan LLM (OWASP):** Aplikasi berbasis [Large Language Model](Large%20Language%20Model.md) menghadapi risiko spesifik seperti [Prompt Injection](Prompt%20Injection.md) langsung maupun tidak langsung, kebocoran data sensitif, keluaran tak aman, serta wewenang agen berlebih.
- **Injeksi Tak Langsung & Sufiks Adversarial:** Masukan eksternal yang dibaca aplikasi dapat membajak alur kontrol LLM (*indirect prompt injection*), sementara sufiks [Adversarial Suffix](Adversarial%20Suffix.md) otomatis terbukti universal dan dapat ditransfer lintas model terselaraskan.
- **Peracunan Data & Memori:** Penyerang dapat menyisipkan sampel berbahaya pada dataset pelatihan berskala web secara praktis (*split-view poisoning*) atau meracuni basis memori agen melalui [Memory Poisoning](Memory%20Poisoning.md).

| Kategori Ancaman | Tahap / Vektor | Pertahanan Utama |
|---|---|---|
| [Prompt Injection](Prompt%20Injection.md) & [Jailbreak](Jailbreak.md) | Inferensi (masukan pengguna / konten eksternal) | [Instruction Hierarchy](Instruction%20Hierarchy.md), segregasi konten eksternal, validasi keluaran |
| Peracunan Data & [Memory Poisoning](Memory%20Poisoning.md) | Pelatihan dataset web / penyimpanan memori | Kurasi dataset dan pemantauan integritas data pelatihan |
| Penyalahgunaan Alat & Agen | Eksekusi aksi eksternal | [Agent Sandboxing](Agent%20Sandboxing.md), hak istimewa minimal (*least privilege*), persetujuan manusia |

> **⚠️ Batasan / Risiko**
>
> Pertahanan di tingkat model semata seperti penyelarasan atau [Instruction Hierarchy](Instruction%20Hierarchy.md) tidak menjamin kekebalan penuh terhadap serangan adaptif; keamanan produksi menuntut pertahanan berlapis di tingkat infrastruktur dan sistem.

---

## Contoh / Penerapan

- **Kerangka Ancaman Industri:** MITRE ATLAS menyediakan basis pengetahuan taktik dan teknik serangan AI dunia nyata, sedangkan OWASP Top 10 for LLM Applications memandu audit keamanan aplikasi generatif.
- **Pertahanan Berlapis Agen:** Pada [AI Agent](AI%20Agent.md) dan [Computer Use](Computer%20Use.md), isolasi lingkungan melalui [Agent Sandboxing](Agent%20Sandboxing.md) serta kebijakan egress jaringan menahan dampak meski model berhasil dibajak oleh masukan tak tepercaya.
- **Prioritas Instruksi:** Pelatihan [Instruction Hierarchy](Instruction%20Hierarchy.md) mengajarkan model memprioritaskan [System Prompt](System%20Prompt.md) pengembang di atas instruksi pengguna dan data pihak ketiga yang tidak tepercaya.

---

## Keterkaitan Konsep

- **Induk:** [AI Safety](AI%20Safety.md)
- **Terkait:** [Prompt Injection](Prompt%20Injection.md), [Jailbreak](Jailbreak.md), [Memory Poisoning](Memory%20Poisoning.md), [Agent Sandboxing](Agent%20Sandboxing.md), [Instruction Hierarchy](Instruction%20Hierarchy.md)

---

## Sumber

- **[1]:** [AI 100-2 E2025: Adversarial Machine Learning — A Taxonomy and Terminology of Attacks and Mitigations (NIST)](https://csrc.nist.gov/pubs/ai/100/2/e2025/final) — Publikasi resmi NIST yang membakukan taksonomi serangan adversarial machine learning dan strategi mitigasinya.
- **[2]:** [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) — Daftar risiko keamanan utama aplikasi berbasis Large Language Model beserta panduan mitigasi dari OWASP GenAI Security Project.
- **[3]:** [LLM01:2025 Prompt Injection (OWASP)](https://genai.owasp.org/llmrisk/llm01-prompt-injection/) — Dokumentasi OWASP LLM01:2025 tentang cara penyerang memanipulasi perilaku model lewat masukan dan strategi pertahanannya.
- **[4]:** [mitre-atlas/atlas-data (GitHub)](https://github.com/mitre-atlas/atlas-data) — Repositori resmi data taktik, teknik, dan studi kasus MITRE ATLAS untuk ancaman terhadap sistem AI.
- **[5]:** [Not what you've signed up for: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection](https://arxiv.org/abs/2302.12173) — Makalah yang memaparkan serangan indirect prompt injection untuk membajak aplikasi terintegrasi LLM lewat konten eksternal.
- **[6]:** [Universal and Transferable Adversarial Attacks on Aligned Language Models](https://arxiv.org/abs/2307.15043) — Makalah yang menunjukkan sufiks adversarial otomatis dapat menembus penyelarasan dan ditransfer antar-LLM.
- **[7]:** [The Instruction Hierarchy: Training LLMs to Prioritize Privileged Instructions](https://arxiv.org/abs/2404.13208) — Usulan pelatihan hierarki instruksi agar LLM memprioritaskan system prompt pengembang di atas masukan tak tepercaya.
- **[8]:** [Poisoning Web-Scale Training Datasets is Practical](https://arxiv.org/abs/2302.10149) — Studi yang membuktikan serangan peracunan dataset pelatihan berskala web seperti split-view poisoning praktis dilakukan pada 10 dataset populer.
- **[9]:** [Adversarial machine learning (Wikipedia)](https://en.wikipedia.org/wiki/Adversarial_machine_learning) — Ensiklopedia tentang serangan terhadap algoritma machine learning dan pertahanannya.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
