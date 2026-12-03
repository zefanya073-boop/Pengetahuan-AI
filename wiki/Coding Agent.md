---
layout: default
title: "Coding Agent"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# Coding Agent

*Status: `draft` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> [AI Agent](AI%20Agent.md) yang membantu pengembangan perangkat lunak, dari menulis kode hingga pengujian. Terkait dengan [SWE-bench Pro](SWE-bench%20Pro.md).

---

## Poin Utama

- **Manfaat:** Kadang mempercepat penyelesaian perangkat lunak dan kini rutin membuka pull request di repositori terbuka.
- **Risiko:** Ada risiko mutu yang substansial, termasuk [Specification Satisficing](Specification%20Satisficing.md).
- **Jenis Tugas:** Analisis 7.156 PR menemukan jenis tugas lebih menentukan penerimaan daripada pilihan agen, dengan selisih 29 poin persentase.
- **Mutu Pasca-Merge:** PR agen yang berhasil di-merge belum tentu bermutu; isu mutu tetap muncul setelah merge.
- **Kaitan:** Lihat [SWE-bench Pro](SWE-bench%20Pro.md) dan [Agent Harness](Agent%20Harness.md).

---

## Contoh / Penerapan

- **Di Alam Liar:** Studi 37.623 PR dari lima agen komersial membandingkan mutu kode dan pemeliharaan pasca-merge terhadap baseline manusia.
- **Di Wiki Ini:** Dirujuk oleh [AI Agent](AI%20Agent.md) dan [Eliciting and Mitigating Specification Satisficing in Coding Agents](Eliciting%20and%20Mitigating%20Specification%20Satisficing%20in%20Coding%20Agents.md); baca juga [SWE-bench Pro](SWE-bench%20Pro.md).

---

## Keterkaitan Konsep

- **Induk:** [AI Agent](AI%20Agent.md)
- **Terkait:** [SWE-bench Pro](SWE-bench%20Pro.md), [Boundary Contracts](Boundary%20Contracts.md)

---

## Sumber

- **Ensiklopedia:** [AI-assisted software development (Wikipedia)](https://en.wikipedia.org/wiki/AI-assisted_software_development) — Ensiklopedia tentang penggunaan LLM dan agen AI untuk menulis, men-debug, menguji, dan mendokumentasikan perangkat lunak.
- **Makalah:** [Eliciting and Mitigating Specification Satisficing](https://arxiv.org/abs/2611.16289) — Mendefinisikan specification satisficing pada coding agent dan mengusulkan SatisFix untuk menguranginya.
- **Makalah:** [Comparing AI Coding Agents: Task-Stratified PR Acceptance](https://arxiv.org/abs/2602.08915) — Membandingkan lima coding agent populer menurut jenis tugas dan waktu berdasarkan penerimaan pull request.
- **Makalah:** [Post-Merge Code Quality in Agent-Generated PRs](https://arxiv.org/abs/2601.20109) — Menginvestigasi masalah mutu kode setelah merge pada pull request buatan agen di repositori nyata.
- **Makalah:** [Not All Agents Are Equal](https://arxiv.org/abs/2609.17598) — Mempelajari 37.623 PR dari lima agen komersial untuk menilai mutu kode dan pemeliharaan setelah merge.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
