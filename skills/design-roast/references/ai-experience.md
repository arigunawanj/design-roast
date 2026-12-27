# Human-AI Experience Audit

Aktifkan untuk fitur AI, copilot, agent, generative UI, automation atau tindakan melalui MCP. AI slop visual tanpa fitur AI masuk visual-content. Jangan paksa komponen AI ke aplikasi yang tidak perlu. Referensi: Microsoft HAX Toolkit https://www.microsoft.com/en-us/haxtoolkit/ai-guidelines/ (18 pedoman Human-AI Interaction, Amershi et al., CHI 2019). Ini adaptasi audit, bukan skor resmi Microsoft.

| Kategori | Bobot |
|---|---:|
| Discoverability, batas kemampuan dan ekspektasi | 15 |
| Konteks, kualitas input dan klarifikasi | 15 |
| Feedback, progress, latency dan status | 15 |
| User control, approval, reversibility | 20 |
| Error recovery, fallback dan handoff | 15 |
| Trust, sumber/ketidakpastian dan trace | 10 |
| Privasi, permission dan usability pengaturan | 10 |

Nilai dengan scoring reference; tandai yang tidak bisa diuji.

## Walkthrough
- First use: pengguna tahu AI dapat/tidak dapat melakukan apa? Ada brief/examples kontekstual bukan prompt kosong tanpa panduan? Alternatif GUI/manual untuk tugas rutin?
- Input: target/entitas/periode/mata uang/konteks/attachment jelas; klarifikasi penting tanpa interogasi berlebihan; pertahankan user input saat retry, filter dan state. Tampilkan konteks relevan dan memungkinkan edit.
- Proses: status (queued/running/waiting approval/success/error/partial) jelas, progress jujur (jangan fake percentage), stop/cancel jika tersedia, lanjutkan kerja lain jika cocok, notification proporsional.
- Output: format sesuai pekerjaan (tabel, preview, form, chart, diff, link), bukan semua berupa chat panjang; bedakan saran dengan aksi nyata; sumber/provenance dan ketidakpastian yang diketahui; jangan tampilkan confidence angka palsu; edit/copy/export bila dibutuhkan.
- Actions: tampilkan preview perubahan, scope, biaya/konsekuensi, siapa/apa terpengaruh saat relevan; persetujuan untuk aksi irreversible/high-risk, cancel, safe retries/deduplication, undo jika memungkinkan; tindakan kecil/rutin jangan selalu minta konfirmasi. Jangan mengklaim pengiriman/pencatatan sukses sebelum backend mengonfirmasi.
- Long-term: izin granular, data yang dibaca/dikirim/diubah mudah dipahami, log aktivitas, opt-out, reset/ubah preferensi; jangan mengekspos rahasia; batas waktu, retry/manual fallback, handoff ke manusia jika perlu. Verifikasi state setelah gagal sebagian.
- Jangan memaksakan AI jika search/filter/template biasa lebih cepat atau dapat diprediksi; evaluasi per task.

Contoh Kas Ari: prompt transaksi ambigu → tanyakan nominal/kategori yang penting; preview akun, amount, tanggal, dan pihak → persetujuan bila konsekuensial → hasil dengan ID dan status → edit/undo sesuai kebijakan. Jika MCP timeout, UI membedakan gagal/unknown dan menyediakan cara cek transaksi sebelum retry. Ini skenario tes, bukan klaim implementasi.
