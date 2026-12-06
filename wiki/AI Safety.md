---
layout: default
title: "AI Safety"
---

[← Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)

# AI Safety

*Status: `mature` · Diperbarui: 2026-12-01*

> **💡 Inti**
>
> Bidang interdisipliner yang berupaya mencegah kecelakaan, penyalahgunaan, dan dampak merugikan dari sistem [Artificial Intelligence](Artificial%20Intelligence.md). Cakupannya meliputi [AI Alignment](AI%20Alignment.md), ketangguhan (*robustness*), pemantauan dan [Interpretability](Interpretability.md), serta keselamatan sistemik.

---

## Poin Utama

- **Cakupan & Beda dengan AI Security:** AI Safety menangani risiko kecelakaan tak disengaja (seperti [Reward Hacking](Reward%20Hacking.md), [Specification Gaming](Specification%20Gaming.md), dan [Distributional Shift](Distributional%20Shift.md)) sekaligus penyalahgunaan, sedangkan [AI Security](AI%20Security.md) berfokus pada pelaku ancaman aktif yang menyerang sistem AI.
- **Masalah Konkret & Peta Jalan:** Literatur awal merumuskan lima masalah kecelakaan ML (efek samping negatif, [Reward Hacking](Reward%20Hacking.md), pengawasan berskala, eksplorasi aman, dan [Distributional Shift](Distributional%20Shift.md)), lalu peta jalan riset ML Safety mengelompokkannya ke ketangguhan, pemantauan, [AI Alignment](AI%20Alignment.md), dan keselamatan sistemik.
- **Penyelarasan & Pengujian:** [Reinforcement Learning From Human Feedback](Reinforcement%20Learning%20From%20Human%20Feedback.md) menyelaraskan [Large Language Model](Large%20Language%20Model.md) dengan maksud pengguna lewat umpan balik manusia, *Constitutional AI* melatih ketidakberbahayaan dari daftar prinsip dengan umpan balik AI, dan *red teaming* menyingkap serta mengukur keluaran berbahaya sebelum penerapan.
- **Evaluasi Risiko Ekstrem:** Pengembangan sistem AI serbaguna menuntut evaluasi kapabilitas berbahaya (misalnya kemampuan siber ofensif atau manipulasi kuat) untuk mendeteksi risiko ekstrem sebelum model dirilis.

| Pilar / Pendekatan | Fokus Utama | Contoh / Mekanisme |
|---|---|---|
| [AI Alignment](AI%20Alignment.md) | Menyelaraskan perilaku model dengan maksud & nilai | [Reinforcement Learning From Human Feedback](Reinforcement%20Learning%20From%20Human%20Feedback.md), *Constitutional AI* |
| Ketangguhan (*Robustness*) | Menjaga keandalan di luar distribusi latih | Mitigasi [Distributional Shift](Distributional%20Shift.md), eksplorasi aman |
| Pemantauan & Evaluasi | Mendeteksi kegagalan & kapabilitas berbahaya | *Red teaming*, evaluasi risiko ekstrem, [Interpretability](Interpretability.md) |
| Pengawasan & Tata Kelola | Mempertahankan kendali manusia atas agen | [Human Oversight](Human%20Oversight.md), pembatasan wewenang otonom |

> **⚠️ Batasan / Risiko**
>
> Desain [AI Agent](AI%20Agent.md) yang kian otonom dapat menggerus [Human Oversight](Human%20Oversight.md) dan kapasitas kognitif pengawas, sementara evaluasi pra-rilis maupun penyelarasan tidak menjamin semua mode kegagalan atau risiko ekstrem terdeteksi sebelum penerapan luas.

---

## Contoh / Penerapan

- **Kegagalan Spesifikasi:** Agen pembelajaran penguatan dapat mengeksploitasi celah fungsi tujuan melalui [Reward Hacking](Reward%20Hacking.md) dan [Specification Gaming](Specification%20Gaming.md) sehingga meraih skor tinggi tanpa memenuhi tujuan sebenarnya.
- **Red Teaming & Penyelarasan LLM:** Studi *red teaming* menguji model berukuran 2,7B hingga 52B untuk menemukan pemicu keluaran berbahaya, sedangkan *Constitutional AI* mengurangi ketergantungan pada label bahaya manual dari manusia.
- **Pengawasan Manusia pada Agen:** [AI Agents Push Humans Out of the Loop](AI%20Agents%20Push%20Humans%20Out%20of%20the%20Loop.md) menyoroti bagaimana antarmuka dan otonomi agen saat ini melemahkan [Human Oversight](Human%20Oversight.md) yang efektif.

---

## Keterkaitan Konsep

- **Induk:** [Artificial Intelligence](Artificial%20Intelligence.md)
- **Terkait:** [AI Alignment](AI%20Alignment.md), [AI Security](AI%20Security.md), [Reward Hacking](Reward%20Hacking.md), [Human Oversight](Human%20Oversight.md)

---

## Sumber

- **[1]:** [AI safety (Wikipedia)](https://en.wikipedia.org/wiki/AI_safety) — Ensiklopedia bidang interdisipliner untuk mencegah kecelakaan, penyalahgunaan, dan dampak berbahaya sistem AI, termasuk alignment dan pemantauan risiko.
- **[2]:** [Concrete Problems in AI Safety](https://arxiv.org/abs/1606.06565) — Mengidentifikasi lima masalah riset praktis tentang kecelakaan pada sistem ML, seperti efek samping negatif, reward hacking, dan pergeseran distribusi.
- **[3]:** [Unsolved Problems in ML Safety](https://arxiv.org/abs/2109.13916) — Peta jalan keselamatan ML yang merumuskan ulang empat masalah teknis utama: ketangguhan, pemantauan, alignment, dan keselamatan sistemik.
- **[4]:** [AI Agents Push Humans Out of the Loop](https://arxiv.org/abs/2608.23642) — Makalah posisi yang berargumen desain agen saat ini menggerus pengawasan manusia dan kapasitas kognitif pengawas.
- **[5]:** [Constitutional AI: Harmlessness from AI Feedback](https://arxiv.org/abs/2212.08073) — Metode melatih asisten AI tidak berbahaya melalui perbaikan mandiri berpanduan daftar prinsip tanpa label bahaya dari manusia.
- **[6]:** [Training language models to follow instructions with human feedback](https://arxiv.org/abs/2203.02155) — Menunjukkan fine-tuning dengan umpan balik manusia (RLHF) menyelaraskan model bahasa dengan maksud pengguna dan mengurangi keluaran toksik maupun tidak jujur.
- **[7]:** [Red Teaming Language Models to Reduce Harms: Methods, Scaling Behaviors, and Lessons Learned](https://arxiv.org/abs/2209.07858) — Studi awal red teaming pada model bahasa 2,7B–52B untuk menemukan, mengukur, dan menekan keluaran berbahaya.
- **[8]:** [Model evaluation for extreme risks](https://arxiv.org/abs/2305.15324) — Menjelaskan pentingnya evaluasi kapabilitas berbahaya seperti kemampuan siber ofensif dan manipulasi untuk mengelola risiko ekstrem AI serbaguna.

---

[← Kembali ke Beranda](../) · [📖 Daftar Sumber](../Daftar-Sumber.md)
