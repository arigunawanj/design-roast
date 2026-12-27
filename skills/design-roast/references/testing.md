# Evidence, testing dan implementasi

Pilih alat sesuai yang benar-benar tersedia; jangan klaim Playwright, browser, Figma, FFmpeg, Lighthouse, axe-core atau screen reader sudah digunakan bila tidak. Baca repo/AGENTS/rules jika source diberikan; jangan install dependency atau melakukan tindakan live berisiko tanpa izin. Jangan menguji menggunakan real customer data. Jangan mengirim rahasia ke situs eksternal.

## Live / source workflow
1. Identifikasi platform dan target; gunakan browser/preview sah atau jalankan existing app lokal jika memungkinkan. Ambil screenshot baseline dan viewport, catat URL/path, build/browser, role, date dan keterbatasan. Jangan meminta login kecuali benar-benar diperlukan.
2. Tentukan tugas utama sebagai scenario: initial state, expected success, persona, data uji, success condition. Gunakan Playwright/browser untuk jalankan langkah normal serta edge-case yang feasible. Navigasi, filter, form, error validation, keyboard, cancel/back, refresh, loading/empty/error/success, mobile dan permission. Tidak perlu menyapu semua halaman jika scope lebih kecil.
3. Catat fakta: steps, clicks/taps, field input manual & repeated, page transitions, task success/fail, error, measured elapsed bila instrumen/waktu tersedia. Jangan memperkirakan lalu melabeli hasil sebagai pengukuran. Screenshot tidak membuktikan task success.
4. Untuk aksesibilitas, kombinasikan manual keyboard, semantic/accessible tree, contrast computation, dan automated checker bila tersedia. Cek WCAG 2.2 criterion resmi. Lighthouse/performance: ukur jika tersedia, laporkan kondisi run dan jangan samakan lab dengan pengalaman semua pengguna.
5. Untuk video gunakan media tools untuk frame dan timestamp; audio hanya bila dapat dinilai. Untuk Figma/asset, lihat render, component structure, variant dan constraints bila tersedia. Untuk kode tanpa runtime, laporkan code-level evidence dan batasnya.
6. Kelompokkan temuan dengan ID (DR-001 dst.), severity, evidence type, lokasi, task, principle, impact, rekomendasi, acceptance criteria, effort, status. Hipotesis perlu test lanjutan, bukan penalti faktual. Jika perangkat/kondisi tak bisa diuji, laporkan. Simpan screenshot/log jika diminta dengan path yang benar.

Contoh acceptance criteria: "Setelah memilih produk, kasir dapat memilih varian/add-on, melihat perubahan total sebelum bayar, dan mengubahnya dari keranjang tanpa kehilangan item lain; uji keyboard/touch dan add-on optional/required." Bukan sekadar "UI lebih simpel".

## Implementasi / regression
- Jika user hanya meminta roast/audit, jangan ubah desain atau source. Jika meminta improve/create, pilih prioritas berdasarkan tujuan, pertahankan business logic, data, permission, validasi, branding yang diminta, dan compatibility. Ubah dalam scope. Jangan pindahkan framework atau rewrite tanpa alasan dan izin.
- Rancang alur alternatif berdasar mental model; periksa happy/edge paths dan trade-off. Gunakan prototype/wireframe bila perlu. Jangan optimasi klik dengan menghapus perlindungan.
- Test perubahan dengan alat existing; unit/integration/e2e/visual/axe jika tersedia. Jika tidak tersedia tulis belum dijalankan. Jangan mengklaim implementasi benar-benar nyaman tanpa user validation.
- Laporkan before/after dengan metrik yang sebanding, test coverage dan failures, file atau komponen yang diubah, remaining risks, dan langkah validasi user. Jangan memberi skor improvement fiktif.
- Evaluasi usability nyata dengan user representatif: task success, time-on-task, errors, perceived effort, alasan kebingungan, dan konteks. Untuk konten, validasi pemahaman atau A/B metrik sesuai tujuan. Jangan menyimpulkan causal outcome dari AI review.

## Skenario sanity check untuk audit
- Screenshot dashboard saja: flow, actual contrast jika tidak terukur, responsive, audio/motion, dan functional state tidak diberi skor seolah-olah sudah diuji.
- Kasir POS: produk + add-on beda harga; lihat subtotal, edit qty, invalid add-on, bayar dengan data uji, status receipt; flow usulan tidak menghapus validasi.
- MCP expense agent: timeout setelah request, preview dan konfirmasi relevan, idempotent retry atau cek status, manual fallback; tidak membuat transaksi nyata.
- Carousel edukasi: Mayer aktif dan Voice/Temporal N/A pada static; subtitle tidak otomatis dikurangi, jelaskan coverage.
- Poster promo: penjelasan harga dan syarat dipertahankan, tidak ada Learning Score jika murni jualan; tidak mengklaim CTR.
