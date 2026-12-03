---
layout: default
title: "Agent Sandboxing"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# Agent Sandboxing

*Status: `draft` · Diperbarui: 2026-12-03*

> **💡 Inti**
>
> Isolasi lingkungan eksekusi agen AI agar kode dan tindakan yang tidak tepercaya tidak dapat merusak host, data, atau jaringan. Menjadi lapisan pertahanan utama bagi [Coding Agent](Coding%20Agent.md) dan [Computer Use](Computer%20Use.md).

---

## Poin Utama

- **Masalah:** Container biasa (runc) berbagi kernel host, sehingga kurang memadai untuk menjalankan kode buatan agen yang tidak tepercaya.
- **Pertahanan Berlapis:** Sandbox produksi menggabungkan batas isolasi, batas sumber daya, kontrol jaringan, pembatasan izin, dan pemantauan.

| Pendekatan | Mekanisme | Kompromi |
|---|---|---|
| Container | Namespace dan cgroup, kernel bersama | Cepat, isolasi terlemah |
| gVisor | Kernel ruang pengguna mencegat syscall | Tanpa virtualisasi bersarang, ada overhead |
| MicroVM (Firecracker, Kata) | Kernel tamu terpisah per beban kerja | Isolasi terkuat, biaya boot dan memori |

> **⚠️ Batasan / Risiko**
>
> Sandbox tidak menangkal [Prompt Injection](Prompt%20Injection.md) di dalam izin yang sah, dan artefak model berbahaya tetap berjalan dalam batas yang diizinkan.

---

## Contoh / Penerapan

- **Kubernetes:** Proyek Agent Sandbox (kubernetes-sigs) memakai gVisor lewat `runtimeClassName` untuk beban kerja agen.
- **MicroVM:** Firecracker menjalankan microVM ringan yang dirancang untuk beban kerja multi-tenant.
- **Kontrol Produksi:** Panduan MLflow menekankan isolasi, pembatasan akses, dan audit tindakan agen.

---

## Keterkaitan Konsep

- **Induk:** [AI Security](AI%20Security.md), [AI Agent](AI%20Agent.md)
- **Terkait:** [Boundary Contracts](Boundary%20Contracts.md), [Prompt Injection](Prompt%20Injection.md), [Agent-to-Agent Protocol](Agent-to-Agent%20Protocol.md)

---

## Sumber

- **Panduan:** [How to Sandbox AI Agents](https://northflank.com/blog/how-to-sandbox-ai-agents) — Panduan perbandingan microVM, gVisor, dan container beserta praktik terbaik isolasi eksekusi kode agen AI.
- **Kubernetes:** [Agent Sandbox: gVisor Isolation](https://agent-sandbox.sigs.k8s.io/docs/use-cases/gvisor-isolation/) — Dokumentasi pengerasan isolasi beban kerja Agent Sandbox di Kubernetes dengan kernel userspace gVisor.
- **Runtime:** [gVisor Documentation](https://gvisor.dev/docs/) — Dokumentasi resmi kernel aplikasi gVisor berbahasa Go untuk mengisolasi sistem operasi host dari aplikasi.
- **MicroVM:** [Firecracker](https://firecracker-microvm.github.io/) — Proyek virtualisasi sumber terbuka untuk menjalankan microVM ringan pada layanan multi-tenant.
- **Praktik:** [Sandboxing AI Agents: Production Controls](https://mlflow.org/articles/sandboxing-ai-agents/) — Artikel MLflow tentang tiga kontrol produksi penting dalam pengamanan sandbox bagi agen AI.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
