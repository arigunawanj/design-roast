# UI dan Cognitive UX: audit mendalam

## User Flow (wajib untuk app yang bisa diakses)
Tentukan pekerjaan utama dan definisi done untuk peran berbeda. Contoh POS: kasir memilih produk, variasi/add-on yang mengubah harga, kuantitas, bayar dan melihat bukti transaksi; CRM: salesperson cari lead, catat follow-up, jadwalkan langkah berikutnya; dashboard: owner temukan angka dan sumbernya. Jangan menilai modul hanya dari jumlah fitur.

Telusuri happy path dan jalur alternatif yang representatif (baru/lama, salah input, kembali, retry, batal, internet lambat, izin/role, data kosong, konflik perubahan bila relevan). Bedakan satu langkah bermakna, klik/tap aktual, input field, perpindahan layar, waktu (hanya jika diukur), konfirmasi, dan error. Catat titik mulai/selesai serta apakah tugas berhasil, gagal, parsial atau belum diuji. Jangan hitung waktu dari screenshot. Buat friction map: hambatan → penyebab → dampak → alternatif → acceptance criterion.
- Navigasi: menu berorientasi tugas, active state, breadcrumb jika berguna, back tidak membuang data, search/filter sesuai volume, filter persist jika wajar, deep link, shortcut untuk power user.
- Form: label dekat field, autofill, format lokal, input tepat, default aman, validasi inline, error jelas, tidak minta data yang sudah dimiliki kecuali alasan (privacy/security/akurasi), draft dan recovery bila diperlukan. Wizard untuk kompleksitas nyata, bukan setiap formulir.
- Kerja berulang: batch action, keyboard navigation, quick add, scan, inline edit, sensible defaults, duplicate detection, status setelah save; hindari modal bertumpuk, pindah halaman tidak perlu, konfirmasi setiap aksi ringan. Pertahankan konfirmasi untuk tindakan berisiko.
- State: loading, stale, progress, empty, error, offline, permission denied, unsaved, success, undo/cancel; cegah double submit. Jangan buat tombol yang terlihat aktif tapi tidak berfungsi.
- Design for roles: admin, owner, staff, pelanggan; akses action sesuai izin, bukan sekadar hidden UI; jangan memalsukan verifikasi security dari tampilan.
- Information architecture: istilah familiar, pengelompokan berdasarkan mental model, search untuk menemukan bukan menutupi navigasi buruk. Satu CTA primernya jelas per konteks, bukan aturan kaku untuk semua layar.

## Cognitive UX / Mayer-adapted
Lensa Mayer (coherence, signaling, redundancy, contiguity, segmenting, pre-training, personalization) dapat dipakai secara kontekstual pada UI umum. Tidak memberi Learning Score kecuali tujuan mengajar/menjelaskan. Cognitive Load Theory: kurangi informasi yang tidak menunjang tugas, bukan menyembunyikan detail yang penting. Cek:
- Apa yang pengguna perlu ingat dari layar sebelumnya? Tampilkan konteks keputusan (nama, harga, qty, status), auto-fill bila aman, ringkasan yang membantu.
- Apa yang pertama terlihat, apakah sesuai tugas? Hierarki dari ukuran, kontras, posisi, grouping dan label.
- Pilihan: Hick's Law sebagai heuristik, kelompokkan opsi, progressive disclosure untuk advanced controls tanpa mengubur fitur penting.
- Fitts's Law: target cukup besar, berdekatan dengan konteks, mudah dicapai; hindari aksi destruktif terlalu dekat dengan aksi rutin.
- Gestalt: proximity/similarity/common region/continuity. Grup terkait, ruang antar grup, konsistensi semantik, bukan sekadar kartu.
- Jakob's Law / Norman: familiar conventions, affordance/signifier, mapping, constraints dan feedback. Kreativitas tidak boleh memaksa user belajar ulang aksi dasar.
- Nielsen: status sistem, bahasa/mental model dunia nyata, kontrol dan undo, konsistensi, pencegahan error, recognition bukan recall, efisiensi, fokus/minimalisme, pemulihan error, bantuan kontekstual. Referensi: https://www.nngroup.com/articles/ten-usability-heuristics/
- Redundansi: sebut lokasi dan alasan; ikon+label, ringkasan total, konfirmasi, subtitle atau informasi kontekstual bisa berguna. Jangan hapus hanya karena mirip.

## Visual UI, copy dan design system
- Grid/alignment, spacing berbasis hubungan, whitespace proporsional, density sesuai perangkat dan persona (admin data-heavy tidak sama dengan landing page); jangan semua elemen diberi card/badge.
- Typography: cek CSS/font aktual bila bisa, ukuran body nyaman, line height dan panjang baris sesuai konteks, hierarchy dan character brand. 16px web body sering nyaman, bukan minimum universal. Font system/Inter/Geist bukan pelanggaran; jika perlu sarankan pairing dengan alasan, misalnya Plus Jakarta Sans, Manrope, DM Sans, Sora, Outfit, Space Grotesk, Bricolage Grotesque, Instrument Serif, Fraunces. Pertimbangkan lisensi, bahasa, performa, keterbacaan angka.
- Palet semantik, states, theme, dark mode jika relevan, warna tidak menjadi satu-satunya indikator. Design tokens untuk typography/spacing/color/radius/elevation; komponen reusable. Tidak memaksa dark mode.
- UX writing singkat, actionable, bahasa user: label verb yang jelas, empty state yang menawarkan langkah berikutnya, error memberi sebab dan cara memperbaiki. Hindari jargon internal database/API, heading+subheading identik, badge palsu, filler, dan CTA ambigu.
- Motion: fungsional untuk status, perubahan, navigation, hierarchy. Microinteraction sekitar 150–250ms dan transisi 300–500ms sebagai starting point, bukan persyaratan. Uji perceived latency dan reduced motion; transform/opacity bila cocok, hindari animasi yang menghalangi input/scroll atau layout shift. Saran harus menyebut durasi, easing, trigger, tujuan dan library sesuai stack (CSS, Motion, GSAP, Rive/Lottie).

## Responsive / Accessibility
Uji viewport 375/768/1440 dan bila relevan 320, 1920, landscape, zoom 200%, safe area, touch/keyboard. Cek overflow, truncation, layout mobile bukan sekadar diperkecil, tabel alternatif (tabel scroll yang terkendali, kolom prioritas atau cards ketika lebih tepat), sticky elements dan drag fallback. Tablet dan desktop app perlu adaptasi sesuai ruang.
Gunakan WCAG 2.2 sebagai baseline untuk web: https://www.w3.org/TR/WCAG22/
- Normal text 4.5:1, large text 3:1 (sesuai definisi WCAG), non-text UI indicator 3:1 jika berlaku; ukur warna foreground/background nyata, opacity, state. Tidak bisa ukur? sebut risiko, bukan gagal.
- Target pointer minimum WCAG 2.2 AA umumnya 24x24 CSS px atau pengecualian yang memenuhi aturan; desain touch nyaman sering 44x44 atau sesuai platform. Bedakan baseline dengan rekomendasi.
- Cek keyboard tab/focus order, fokus tidak tertutup overlay, modal focus trap dan restore, semantic structure, associated labels, accessible names, error announcement, alt text/captions, reflow dan reduced motion sesuai kebutuhan.
- Uji dengan keyboard dan screen reader jika tersedia; automated axe/Lighthouse saja tidak menjamin conformance. Laporkan criterion, element, evidence dan batas.
