# Rubrik, coverage, scoring dan prioritas

Gunakan rubrik sesuai artefak. Jangan rata-ratakan seluruh jenis desain sekaligus. Untuk halaman dengan fungsi utama jualan, nilai sebagai UI dan gunakan content sebagai lensa diagnostik, bukan dua penalti. Untuk logo/poster jangan nilai navigasi. Untuk konsep belum dirender, tandai hasil eksekusi/N/A. Untuk kampanye yang berisi banyak artefak, laporkan skor masing-masing dan temuan lintas kanal.

## Rubrik UI (100)
| Kategori | Bobot |
|---|---:|
| User flow, navigasi, efisiensi tugas | 25 |
| Visual hierarchy, layout, font, warna dan kualitas visual | 15 |
| Cognitive UX: kejelasan, informasi dobel, keputusan, beban ingatan | 15 |
| Functional UX, system status, states dan error recovery | 10 |
| Aksesibilitas dan inklusi | 10 |
| Responsif, adaptif dan platform conventions | 10 |
| Konsistensi dan design system | 5 |
| UX writing dan informasi kontekstual | 5 |
| Motion, perceived performance dan feedback | 5 |

## Rubrik visual statis (100)
| Kategori | Bobot |
|---|---:|
| Komposisi, hierarki, focal point | 20 |
| Tipografi dan keterbacaan | 15 |
| Warna, kontras dan aksesibilitas visual | 15 |
| Pesan, relevansi audiens dan CTA (jika relevan) | 20 |
| Brand, orisinalitas, relevansi gaya | 15 |
| Cognitive clarity, urutan baca, redundansi | 10 |
| Eksekusi, ukuran, crop/format/platform | 5 |

Logo: fokus keterkenalan bentuk, skalabilitas, versi monokrom/warna, kesesuaian brand, fungsi identifikasi; CTA N/A di dalam kategori pesan, bukan penalti. Presentasi: pertimbangkan klaim, data, sumber, urutan dan keterbacaan; Mayer aktif jika menjelaskan.

## Rubrik video/motion (100)
| Kategori | Bobot |
|---|---:|
| Hook, relevansi pembukaan | 15 |
| Komposisi, kualitas visual, warna | 15 |
| Tipografi, subtitle, safe area | 10 |
| Pacing, narasi dan transisi | 20 |
| Motion, timing, easing | 10 |
| Audio, kejernihan dan sinkronisasi | 10 |
| Pesan, CTA/tujuan, platform | 15 |
| Brand, keaslian dan konsistensi | 5 |

## Skala dan cakupan
Untuk setiap kategori beri rating integer 0–10 dengan alasan:
0–2 gagal berat, 3–4 masalah besar, 5–6 sebagian berhasil, 7–8 baik dengan celah, 9–10 sangat baik dengan bukti. Skor berbobot = rating / 10 x bobot. N/A untuk kategori tidak relevan atau tidak bisa dinilai; jelaskan yang mana. Jika kategori hanya sebagian dapat dinilai, nilai bagian yang teramati, sebut batasnya, dan jangan mengklaim seluruhnya diuji. Untuk UI statis (satu screenshot) tanpa bukti alur, User flow, Functional UX, Responsive dan Motion/performance wajib N/A; evaluasi affordance yang tampak dalam Visual/Cognitive UX saja, bukan sebagai bukti fungsi/alur. Jika beberapa screenshot memperlihatkan flow, hanya nilai urutan yang tampak, bukan task success, klik aktual, atau state yang tak terlihat. Bedakan N/A tidak relevan dengan N/A bukti tidak tersedia. Semua audit berbasis screenshot tanpa runtime diberi label Sementara. Jika aspek utama suatu kategori belum teramati, tandai seluruh kategori N/A alih-alih menaikkan coverage dengan rating parsial. Untuk deskripsi screenshot tanpa gambar/artefak, jangan beri skor visual, hanya rekomendasi berlabel hipotesis. Cakupan = jumlah bobot kategori yang dinilai / 100. Skor desain = jumlah nilai berbobot / jumlah bobot dinilai x 100; bulatkan hanya di akhir. Jika tidak ada bukti, jangan beri skor. Bila coverage <80% atau task utama belum bisa diuji pada audit UI live/flow, label **Sementara**. Jika coverage <50%, jangan tampilkan skor akhir gabungan; tampilkan temuan dan coverage saja. Jangan menyetarakan skor audit screenshot dengan tes live.

Modul Mayer: 12 rating 0–10; keluarkan N/A dan rata-rata x 10. Coverage = jumlah prinsip yang dinilai / 12. Jika >40% N/A label sementara; jika coverage <50% jangan gunakan sebagai komponen skor. Modul AI: formula berbobot sama sesuai ai-experience.md, coverage terpisah. Untuk keduanya tampilkan skor tersendiri jika cukup bukti; jika tidak, temuan kualitatif.

Komposisi default:
- Desain umum: 100% desain.
- Desain edukatif: 70% desain + 30% pembelajaran (kompatibel dengan v1).
- Produk AI dengan AI sebagai tugas utama: 80% desain + 20% AI.
- Edukasi + AI sebagai tugas utama: 60% desain + 25% pembelajaran + 15% AI.
- Jika overlay aktif tetapi belum layak dinilai, laporkan skor desain sementara dan jangan pura-pura menghitung nilai gabungan; jelaskan.
- Bobot lain boleh atas permintaan; tulis rumus. Jangan mendenda masalah yang sama pada kategori utama dan overlay semata-mata karena prinsipnya mirip: kelompokkan bukti, bedakan dampak pembelajaran/AI yang benar-benar tersendiri.

## Severity dan cap (kebijakan skor heuristik, bukan standar ilmiah)
P0: tugas inti buntu, risiko kehilangan data serius, hasil destruktif tak terkendali; P1: hambatan utama atau kesalahan dengan dampak tinggi; P2: friction yang bisa diatasi; P3: polishing/kosmetik.
Cap hanya untuk masalah teruji atau teramati secara jelas, bukan dugaan:
- Tugas inti tidak dapat diselesaikan: maksimal 40.
- Risiko kehilangan data serius/aksi AI destruktif tak terkendali: maksimal 50.
- CTA/tombol utama tidak berfungsi pada jalur yang diuji: maksimal 55.
- Mobile rusak parah pada target mobile atau CTA menyesatkan: maksimal 60.
- Kontras teks/CTA utama gagal terukur: maksimal 75.
Gunakan cap terendah jika lebih dari satu berlaku, sebut alasan dan nilai sebelum cap. Jangan beri cap jika unsupported platform di luar target.

Label: 90–100 siap tampil, 75–89 bagus perlu polesan, 60–74 cukup ada PR, 40–59 bermasalah, 0–39 redesign fundamental. Jangan memaksakan distribusi nilai. Prioritaskan P0/P1 di atas visual polishing. Bandingkan before/after hanya bila konteks, cakupan, tugas dan rubrik konsisten. Skor adalah judgment heuristik—not usability test, compliance certificate, atau prediksi bisnis.
