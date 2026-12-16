---
name: apple-design
description: Use when doing UI work. Verify UX acceptance criteria.
version: 1.2.0
author: Artisan, adapted from Peilin Wu
license: MIT
metadata:
  hermes:
    tags: [ux, apple-hig, accessibility, ui-verification]
    related_skills: [principle-experience-first, principle-prove-it-works]
  upstream: https://github.com/dickwu/apple-design-skill/tree/244c4464ceac61de5aedbf5e406fe4734bade999
---

# Apple Design — standar UX Artisan

## When to Use

Pakai untuk desain, build, perubahan kecil, dan audit UI. Terapkan semua kriteria pada ruang lingkup yang berubah; kedalaman pemeriksaan mengikuti risiko. Ini adaptasi metode review [Apple Design Skill](https://github.com/dickwu/apple-design-skill), karya Peilin Wu, bukan panduan resmi Apple. Tidak memasang plugin, menjalankan skrip upstream, atau menyimpan salinan HIG. Untuk HIG, baca halaman resmi yang relevan sebelum mengutip; jika tidak dapat diakses, tandai sumber belum terverifikasi dan pisahkan penilaian desain sendiri.

**Minimize human effort, not merely interface elements.** Kurangi usaha pengguna dari awal sampai tujuan tercapai, bukan sekadar jumlah tombol. Jangan tukar kejelasan, kontrol pengguna, keamanan, atau aksesibilitas dengan tampilan minimal.

Prioritaskan fungsi, keandalan, usability, kenyamanan berulang, lalu delight. Aksesibilitas berlaku di setiap lapisan. Untuk alur utama, studi pengguna, atau audit web/SaaS, baca [UX Quality Framework](references/ux-quality-framework.md). Gunakan heuristik untuk diagnosis, data pengguna untuk menguji hasil, dan 12 acceptance criteria di bawah untuk keputusan rilis. Skor tidak bisa menutupi kegagalan kritis pada fungsi, keamanan, atau aksesibilitas.

## Mulai dari tugas pengguna

1. Tentukan pengguna, tugas utama, platform, alur terdampak, serta design system dan komponen yang sudah ada. Untuk perbaikan, reproduksi dulu di UI aktual. Untuk audit kode, konfirmasi setiap temuan dari perilaku aktual atau tandai sebagai inferensi; sertakan `path:line` bila ada.
2. Gunakan konvensi platform dan design system produk selama standar UX dan aksesibilitas terpenuhi. Apple HIG adalah referensi sesuai platform: pakai pola sistem untuk produk Apple-native; di web dan platform lain, terjemahkan prinsip, jangan salin navigasi, ukuran, atau tampilan Apple secara otomatis. Liquid Glass bukan default; gunakan hanya bila memberi hierarki fungsional pada kontrol/navigasi tanpa menurunkan keterbacaan atau performa.
3. Periksa aksesibilitas dan alur utama sebelum detail visual. Render UI yang sebenarnya: jalankan alur utama dan pemulihannya, uji keadaan yang relevan, lalu rekam bukti. Mockup, kompilasi, dan screenshot saja tidak membuktikan perilaku. Untuk audit aplikasi, ikuti [prosedur audit](references/ux-quality-framework.md#audit-aplikasi) dan gunakan `dogfood` untuk mekanik browser. Awali laporan dengan cakupan yang benar-benar diuji, temuan terverifikasi menurut prioritas, dan batas verifikasi. Jangan campur gejala yang diamati dengan dampak yang belum direproduksi.

## Prioritas keputusan desain

Gunakan enam prioritas ini untuk menentukan urutan perbaikan sebelum polish visual. Keenamnya tidak menggantikan 12 acceptance criteria. Aksesibilitas dan keterlihatan aksi utama tidak boleh dikorbankan demi tampilan minimal.

1. **Clarity:** dari titik masuk dan setiap langkah, cek apakah tujuan, aksi berikutnya, dan hasil yang diharapkan jelas tanpa penjelasan tambahan.
2. **Consistency:** aksi yang sama memakai label, komponen, dan perilaku yang sama, termasuk feedback dan pemulihan error.
3. **Low cognitive load:** uji jalur normal; hilangkan keputusan, input berulang, dan langkah yang tidak membantu tugas.
4. **Responsiveness:** cek bahwa aksi langsung diakui, proses lambat menunjukkan status, dan hasil akhir jelas. Ini mencakup respons interaksi, bukan sekadar layout responsif atau skor performa.
5. **Accessibility:** uji alur yang sama dengan metode input dan teknologi bantu yang relevan; jangan mengandalkan jalur alternatif yang kehilangan fungsi.
6. **Progressive disclosure:** tampilkan aksi utama, informasi wajib, dan konsekuensi penting sebelum keputusan. Tunda opsi lanjutan sampai relevan, dengan pemicu yang jelas dan dapat diakses.

## Acceptance criteria

| Prinsip | Bukti lulus |
| --- | --- |
| Simplicity | Setiap elemen mendukung tugas, orientasi, pemahaman konten, aksesibilitas, atau identitas produk yang memang dibutuhkan. Hapus elemen tanpa fungsi dan duplikasi yang tidak membantu. |
| Navigation | Di setiap langkah, judul, penanda aktif, atau progres yang sesuai menunjukkan posisi. Tujuan berikutnya jelas; jalur kembali/keluar bekerja tanpa kehilangan data yang tidak diharapkan. |
| Discoverability | Aksi utama terlihat di konteks tugas dan labelnya menjelaskan hasil. Tidak bergantung pada hover, gestur tersembunyi, atau ikon ambigu saja. |
| Cognitive load | Alur normal tidak meminta keputusan atau input yang tidak perlu. Pakai default aman jika cocok; tampilkan opsi lanjutan saat dibutuhkan. |
| Feedback | Setiap aksi yang relevan memberi respons yang terlihat atau diumumkan sesuai kebutuhan. Uji idle, loading, sukses, error, kosong, nonaktif, dan offline jika berlaku; tidak ada sukses palsu atau aksi ganda saat menunggu. |
| Error prevention | Uji input salah, submit ganda, dan aksi destruktif yang relevan. Beri petunjuk dan batasan sebelum submit; gunakan konfirmasi untuk tindakan berisiko yang tidak bisa dibalik, bukan untuk setiap aksi. |
| Error recovery | Pesan menyebut masalah dan cara memperbaiki. Pengguna bisa membetulkan, mencoba lagi, atau undo sesuai konteks tanpa mengulang input valid; pertahankan fokus atau arahkan ke lokasi perbaikan secara masuk akal. |
| Accessibility | Web menargetkan WCAG 2.2 AA. Uji keyboard, urutan/fokus terlihat dan tidak tertutup, nama/role/state, kontras, reflow/zoom, target sentuh, dan alur utama dengan teknologi bantu yang relevan. Audit otomatis melengkapi uji manual, bukan bukti konformitas penuh. Native memakai standar aksesibilitas platform. |
| Performance | Web: LCP ≤ 2,5 detik, INP ≤ 200 ms, CLS ≤ 0,1. Review lokal memakai uji lab; produksi memerlukan data pengguna nyata sesuai aturan di bawah. Untuk native, uji respons alur dan target performa proyek; jangan gunakan Core Web Vitals sebagai metrik native. |
| Consistency | Periksa bahwa perubahan memakai token semantik dan komponen reusable yang ada. Pola yang sama punya label, tampilan, dan perilaku konsisten. Jangan membuat abstraksi untuk satu pemakaian tanpa alasan. |
| Motion | Setiap animasi punya fungsi, misalnya memberi umpan balik atau menjaga orientasi. Uji dengan pengaturan reduced motion: fungsi dan informasi tetap tersedia tanpa gerakan; tidak ada animasi yang menghambat aksi berikutnya. |
| Adaptability | Jalankan alur pada lebar representatif mobile, tablet, desktop yang berlaku serta di sekitar titik perubahan layout. Uji input dan ukuran teks yang relevan. Tidak ada clipping, overflow tak disengaja, atau fungsi utama yang hilang. |

## Bukti performa dan keputusan rilis

- **Lab:** ukur LCP/CLS pada build, rute, viewport, perangkat, dan profil jaringan yang dicatat; jalankan interaksi utama untuk memeriksa latensi dengan trace atau pengukuran interaksi. Jangan sebut TBT sebagai INP. Catat alat dan hasil. Lab lulus hanya mencakup kondisi uji lokal, bukan verifikasi produksi.
- **Produksi:** cek ketiga ambang pada persentil ke-75 untuk mobile dan desktop secara terpisah jika berlaku, dari CrUX atau RUM yang representatif. Catat periode, cakupan, dan apakah data berlaku untuk halaman/alur atau hanya origin. Jangan gunakan angka origin untuk mengklaim rute tertentu sudah lulus. Data belum cukup berarti target produksi **Belum terverifikasi**, bukan lulus atau gagal.
- Untuk tiap kriteria dalam scope, gunakan **Lulus**, **Gagal**, **Belum terverifikasi**, atau **Tidak berlaku** (beri alasan). Catat artefak, skenario, dan bukti; pada temuan sebut dampak, lokasi, perbaikan berikutnya. Gagal berarti bukti menunjukkan target tidak tercapai; Belum terverifikasi berarti bukti kurang. Jangan nyatakan **siap rilis** bila ada kriteria yang berlaku berstatus Gagal atau Belum terverifikasi. Prototipe atau hasil review lokal boleh diserahkan dengan status dan keterbatasan yang jelas.

## Referensi resmi sesuai kebutuhan

- [Apple HIG](https://developer.apple.com/design/human-interface-guidelines/): mulai dari Design principles, Accessibility, Layout; pilih Navigation, Feedback, Entering data, Motion, atau topik komponen yang diuji. Untuk native, buka panduan platformnya. Saat mencatat temuan, rujuk halaman dan bagian yang dibaca.
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/): gunakan kriteria A dan AA yang berlaku. Sebut cakupan audit, jangan mengklaim konformitas seluruh produk dari sampel.
- [Web Vitals](https://web.dev/articles/vitals): ambang, pengukuran lab, dan data pengguna nyata.
