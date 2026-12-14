# Agenda Tugas Siswa - TP6 Mini Project Angela

## Latar Belakang dan Masalah
Siswa sering mengalami kesulitan dalam mencatat dan mengingat tugas sekolah. Aplikasi ini dibuat untuk membantu siswa mengelola tugas secara teratur.

## Pengguna dan Tujuan
Pengguna utama aplikasi adalah siswa. Tujuannya adalah mempermudah pencatatan, pencarian, dan pengelolaan status tugas.

## Fitur Utama
- Menambahkan tugas.
- Menampilkan daftar tugas.
- Mencari tugas berdasarkan ID.
- Mengubah status tugas.
- Menyimpan dan memuat data.
- Validasi ID duplikat dan input kosong.
- Validasi tambahan terhadap karakter titik koma.

## Teknologi dan Struktur Berkas
Teknologi yang digunakan adalah Kotlin Console, IntelliJ IDEA, Git, dan GitHub.

- Model.kt: Menyimpan struktur data tugas.
- TugasService.kt: Mengelola fitur tugas.
- Penyimpanan.kt: Membaca dan menyimpan data.
- Main.kt: Menampilkan menu utama aplikasi.
- InfoProyek.kt: Informasi proyek.
- agenda_tugas_tp6.txt: Berkas penyimpanan data.
- README.md: Dokumentasi proyek.

## Cara Menjalankan
1. Buka proyek menggunakan IntelliJ IDEA.
2. Buka file Main.kt.
3. Jalankan fungsi main().
4. Pilih menu sesuai kebutuhan.
5. Masukkan angka 0 untuk keluar.

## Contoh Penggunaan atau Output

=== AGENDA TUGAS ===

1. Tambah tugas
2. Tampilkan tugas
3. Cari tugas
4. Ubah status
5. Simpan data
0. Keluar

Contoh data: T01 - Belajar Kotlin.

## Hasil Pengujian
- Penambahan tugas: berhasil.
- Penolakan judul kosong: berhasil.
- Pencarian tugas tersedia: berhasil.
- Pencarian tugas tidak tersedia: berhasil.
- Perubahan status tugas: berhasil.
- Penolakan pilihan menu yang salah: berhasil.
- Penyimpanan data: berhasil.
- Program keluar secara normal: berhasil.

Hasil pengujian lainnya dicatat pada tabel pengujian Jobsheet.

## Pembagian Tugas dan Branch
Pengembang: Angela.

- main: Branch utama proyek.
- fitur-menu: Pengembangan menu dan fitur utama aplikasi.
- fitur-validasi: Pengembangan validasi tambahan.

Kedua branch fitur telah digabungkan ke main.

## Riwayat Pengembangan Ringkas
Pengembangan dilakukan secara bertahap menggunakan Git, mulai dari pembuatan struktur proyek, dokumentasi, implementasi fitur, validasi, hingga penyimpanan data.

## Keterbatasan dan Rencana Pengembangan
Aplikasi masih berbasis console dan menggunakan berkas teks sebagai penyimpanan. Pengembangan berikutnya dapat berupa fitur hapus tugas, pengurutan tugas, dan tampilan antarmuka grafis.

## Repository GitHub
https://github.com/amuntodaangela-sketch/TP6_MiniProject_Angela