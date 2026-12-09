# 🏊‍♂️ Swim and Solve — Arena Lomba Renang Matematika

**Swim and Solve** adalah media evaluasi pembelajaran berbasis web (*multiplayer real-time*) dengan konsep gamifikasi lomba renang. Produk ini dikembangkan melalui kolaborasi bersama AI sebagai Tugas Akhir Mata Kuliah **Aplikasi Komputer** untuk menghadirkan suasana kuis kelas yang interaktif, kompetitif, dan menyenangkan tanpa memerlukan instalasi aplikasi tambahan.

---

## ✨ Fitur Utama

### 👨‍🏫 Mode Guru (Berproteksi PIN Mandiri)
* **Pembuatan Room & PIN Fleksibel:** Setiap guru dapat membuat Kode Room dan PIN aksesnya sendiri untuk menjaga keamanan bank soal tiap kelas.
* **Manajemen Soal Lengkap:** Mendukung pembuatan, penyuntingan, dan penghapusan soal pilihan ganda (A–D) secara langsung melalui dasbor web.
* **Unggah Gambar Soal Otomatis:** Dilengkapi fitur unggah foto/ilustrasi bangun geometri atau grafik dengan kompresi otomatis agar ringan dimuat di ponsel siswa.
* **Live Arena Proyektor:** Memantau pergerakan karakter seluruh peserta didik secara *real-time* dari garis *Start* menuju garis *Finish*.

### 🎓 Mode Peserta Didik
* **Akses Tanpa Login:** Siswa cukup memasukkan Nama dan Kode Room dari guru melalui browser ponsel maupun laptop.
* **Kustomisasi Karakter (4 Hewan × 4 Warna):** Tersedia pilihan karakter **Bebek, Katak, Kura-kura, dan Angsa** dalam warna **Kuning Cerah, Biru Laut, Hijau Mint, dan Merah Muda** berbasis vektor SVG.
* **Animasi Interaktif:**
  * Jawaban **benar** mendorong karakter berenang melaju menuju garis finis.
  * Jawaban **salah** memicu animasi karakter oleng dan hampir tenggelam disertai efek cipratan air.
* **Podium Juara Otomatis:** Menampilkan Podium Juara 1, 2, dan 3 beserta tabel peringkat seluruh kelas berdasarkan ketepatan jawaban dan kecepatan waktu penyelesaian.

---

## 🛠️ Teknologi yang Digunakan

* **Frontend:** HTML5, CSS3, Vanilla JavaScript, dan Inline SVG (arsitektur *single-file web app*).
* **Backend & Sinkronisasi Real-Time:** Firebase Realtime Database.
* **Hosting:** GitHub Pages.

---

## 🚀 Cara Menggunakan Aplikasi

1. **Guru:** Klik tombol **Mode Guru** → pilih **Buat Room Baru** → tentukan Judul Kuis, Kode Room, dan PIN Rahasia → masukkan butir soal (beserta gambar jika diperlukan) → buka **Live Arena**.
2. **Peserta Didik:** Buka tautan web aplikasi → masukkan Nama dan Kode Room → pilih karakter dan warna favorit → klik **Masuk Lomba Renang**.
3. **Mulai Lomba:** Guru menekan tombol **Mulai Lomba** pada layar Live Arena hingga seluruh siswa menyelesaikan soal dan Podium Juara ditampilkan.

---

## 👩‍💻 Pengembang

* **Nama:** Kurnia Ningsih
* **Program Studi:** Pendidikan Matematika — UIN Sunan Gunung Djati Bandung
* **Mata Kuliah:** Aplikasi Komputer (Semester 7)
