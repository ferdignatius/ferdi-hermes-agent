# UX Quality Framework — Artisan

Tujuan: pengguna menyelesaikan tugas secara efektif, efisien, nyaman, dan tanpa kebingungan. Tetapkan pengguna, konteks penggunaan, dan hasil yang dianggap sukses sebelum mendesain atau mengukur. Gunakan ISO 9241-210 untuk memahami kebutuhan, merancang, menguji dengan pengguna, lalu mengulang; gunakan ISO 9241-11 untuk menilai efektivitas, efisiensi, dan kepuasan di konteks tersebut. Ini bukan klaim sertifikasi ISO.

## Diagnosis interaksi

Pakai kesepuluh heuristik Nielsen sebagai pertanyaan review, bukan pengganti pengujian:

1. Apakah status sistem terlihat dan tepat waktu?
2. Apakah istilah dan urutan sesuai dunia pengguna, bukan struktur internal sistem?
3. Bisakah pengguna keluar, kembali, batal, atau undo sesuai konteks?
4. Apakah istilah, komponen, dan perilaku konsisten dengan produk dan platform?
5. Apakah desain mencegah kesalahan sebelum tindakan terjadi?
6. Apakah pilihan, konteks, dan informasi sebelumnya terlihat tanpa mengandalkan ingatan?
7. Apakah pemula punya jalur jelas dan pengguna rutin bisa lebih efisien tanpa mengganggu jalur itu?
8. Apakah informasi yang tampil relevan untuk tugas saat ini?
9. Jika gagal, apakah pengguna paham masalah dan cara memperbaikinya?
10. Apakah bantuan singkat tersedia di konteks ketika dibutuhkan?

Gunakan Laws of UX sebagai hipotesis: gunakan pola familiar, kurangi pilihan yang tidak relevan, besarkan target yang sering dipakai, kelompokkan informasi terkait, dan beri feedback cepat. Jangan jadikan jumlah pilihan, target waktu, atau preferensi estetis sebagai hukum universal. Toleransi variasi input tidak mengendurkan validasi dan keamanan. Apple HIG atau Material Design memberi contoh implementasi sesuai platform, bukan alasan mengganti design system produk.

## Audit aplikasi

1. Buka rute yang diminta di browser dan catat URL akhir, status sesi, role, serta build atau lingkungan jika diketahui. Jika login diperlukan, gunakan sesi yang diotorisasi atau vault; jika akses belum tersedia, audit bagian publik secara terpisah. Jangan ubah data produksi untuk mengejar cakupan: gunakan fixture atau staging untuk tindakan yang membuat akun, mengirim notifikasi, atau mengubah data.
2. Jalankan tugas utama dan pemulihannya dari titik masuk pengguna. Untuk alur autentikasi, buka deep link internal non-default, pindah antara mode yang relevan, lalu pastikan rute akhir setelah login. Parameter tujuan yang hilang hanya membuktikan perubahan URL; rute default atau state lain bisa menyamarkan hasil akhir.
3. Lakukan satu lintasan keyboard nyata sebelum menilai aksesibilitas: Tab dan Shift+Tab melalui kontrol, lalu Enter/Space untuk aktivasi yang sesuai. Bandingkan kontrol visual dengan urutan fokus dan accessibility tree; nama aksesibel tidak membuktikan kontrol masuk urutan Tab. Untuk validasi, cek pesan, keterkaitannya ke field, dan apakah fokus membantu pengguna memperbaiki input. Lakukan pemeriksaan layout pada viewport representatif dan sebutkan jika hanya emulasi.
4. Catat untuk tiap temuan: rute atau tahap, langkah reproduksi, ekspektasi vs aktual, dampak yang terbukti, dan perbaikan yang dapat diuji. Gunakan screenshot untuk kondisi visual dan jejak fokus atau navigasi untuk perilaku. Tutup dengan yang sudah bekerja dan yang belum terverifikasi; jangan beri skor total bila cakupan akses, bukti, atau pengukuran belum cukup.

## Pengukuran

| Ukuran | Target awal / penggunaan |
| --- | --- |
| Critical task completion | ≥ 95%; definisikan sukses dan bantuan yang diperbolehkan sebelum pengujian, laporkan berhasil/total. |
| SUS | ≥ 80 pada skala 0–100; laporkan jumlah responden. Bukan persentase kepuasan. |
| Kepuasan (CSAT) | ≥ 90%; tentukan pertanyaan, skala, dan jawaban yang dihitung puas. |
| Critical usability errors | 0 teramati dalam skenario yang diuji; tidak berarti nol di seluruh produk. |
| Kontras teks normal dan target sentuh | ≥ 4.5:1 untuk teks normal (WCAG 2.2 AA); 44 × 44 CSS px sebagai target ideal, bukan batas minimum AA. Uji kriteria ukuran target AA yang berlaku secara terpisah. |
| Feedback interaksi sederhana | Upayakan ≤ 100 ms dari aksi sampai pengakuan yang dapat dirasakan, bukan sampai operasi server selesai. Catat konteks uji; ini bukan ambang INP. |

Target completion, SUS, dan CSAT adalah patokan awal yang disesuaikan dengan produk, bukan standar universal atau syarat rilis otomatis. Tetapkan target proyek sebelum pengujian. Untuk tugas kritis, catat waktu dan langkah dari titik masuk yang sama, kesalahan, upaya pemulihan, dan kepuasan bersama tingkat penyelesaian. Sebutkan skenario, profil pengguna, perangkat, dan ukuran sampel; jangan mengklaim hasil pengguna dari inspeksi, Playwright, axe-core, atau sampel kecil yang tidak representatif. Gunakan Playwright untuk alur dan regresi jika tersedia, axe-core untuk temuan aksesibilitas otomatis, serta pemeriksaan manual dan usability testing untuk melengkapi keduanya. Target WCAG 2.2 AA, Core Web Vitals, dan aturan keputusan rilis tetap di `SKILL.md`.

## Bobot audit web/SaaS (internal, opsional)

| Dimensi | Bobot |
| --- | ---: |
| Usability & task efficiency | 25% |
| Cognitive simplicity | 20% |
| Interaction & feedback | 15% |
| Accessibility | 15% |
| Performance | 10% |
| Visual consistency | 10% |
| Delight & craftsmanship | 5% |

Gunakan bobot untuk memprioritaskan temuan, bukan sebagai standar resmi atau ambang kelulusan. Jika memberi skor, jelaskan skala, bukti, dan cakupan tiap dimensi; jangan beri skor total seolah lengkap bila dimensi yang berlaku belum terverifikasi. Kegagalan kritis pada fungsi, keamanan, atau aksesibilitas memblokir rilis berapa pun skornya.

## Ilustrasi: absensi Sekkha Apps

Bandingkan jalur lewat Login, Dashboard, Menu, Events, Today Event, Attendance, dan Show My QR dengan jalur singkat: masuk (passkey bila didukung), event hari ini, lalu tampilkan QR. Jangan menghapus langkah yang diperlukan saat ada beberapa event, sesi habis, atau absensi belum dibuka. Uji apakah pengguna memilih event yang benar dan mencapai QR, berapa lama prosesnya, dan apakah mereka dapat pulih saat gagal. Ini ilustrasi redesign, bukan audit atau hasil uji Sekkha Apps.

## Sumber

- ISO 9241-11 dan ISO 9241-210: usability dalam konteks penggunaan dan proses human-centered design.
- [Nielsen’s 10 Usability Heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/): diagnosis interaksi.
- [Laws of UX](https://lawsofux.com/): hipotesis tentang persepsi, ingatan, pilihan, dan usaha.
- [Apple HIG](https://developer.apple.com/design/human-interface-guidelines/) dan [Material Design](https://m3.material.io/): panduan platform dan komponen.
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/) dan [Web Vitals](https://web.dev/articles/vitals): target web dan metode pengukuran.
