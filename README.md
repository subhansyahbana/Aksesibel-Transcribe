# Aksesibel Transcribe

**Aplikasi Asistif Multimodal Inklusif: Transkripsi Suara, Analisis Dokumen, dan Ekstraksi Poin Penting Berbasis Kecerdasan Buatan untuk Semua Orang.**

---

## Latar Belakang & Filosofi

Di era digital yang serba cepat, hampir setiap hari kita merekam berbagai aktivitas—mulai dari percakapan penting, rapat kerja, diskusi organisasi, wawancara, hingga perkuliahan yang berdurasi panjang. Namun, muncul satu kendala umum yang dirasakan oleh banyak orang:

> *"Sangat sedikit orang yang punya waktu dan energi untuk mendengarkan kembali rekaman berjam-jam, atau membaca ribuan kata teks transkrip mentah yang mengalir tanpa henti. Kebanyakan orang ingin langsung tahu: Apa intinya? Apa poin pentingnya? Dan apa kesimpulannya?"*

Berangkat dari fenomena tersebut, tim **Astra Tek** merancang dan mengembangkan **Aksesibel Transcribe** sebagai solusi praktis bagi siapa saja yang **tidak ingin repot**. Cukup pilih berkas rekaman suara atau dokumen, dan AI cerdas akan langsung menyaring intisarinya dalam hitungan detik.

Lebih dari sekadar alat ringkasan biasa, **Aksesibel Transcribe** dibangun dengan fondasi **Aksesibilitas Universal**. Aplikasi ini dirancang dari awal agar 100% ramah dan nyaman digunakan oleh teman-teman penyandang disabilitas netra (pengguna pembaca layar/TalkBack) maupun pengguna *low vision*. Inklusi teknologi bukan sekadar fitur tambahan, melainkan jiwa utama dari aplikasi ini.

---

## ✨ Fitur Unggulan

### 1. Transkripsi Rekaman Suara Cepat & Akurat
* Mampu memproses audio rekaman wawancara, rapat, seminar, dan kuliah berdurasi singkat hingga durasi panjang.
* Dilengkapi fitur **Peningkat Audio Rekaman Lemah** untuk memperkuat vokal yang terekam dari jarak jauh atau bervolume rendah.

### 2. Dukungan Dokumen Multimodal Lengkap
Tidak hanya suara, aplikasi ini juga mengenali dan mengekstrak berbagai format berkas:
* **PDF** (baik dokumen berbasis teks digital maupun pindaian/scan dokumen).
* **Microsoft Office**: Dokumen Word (`.docx`), Spreadsheet Excel (`.xlsx`), dan Presentasi PowerPoint (`.pptx`).
* **Teks Terstruktur**: Dokumen teks biasa (`.txt`) dan data tabular (`.csv`).
* **Gambar Dokumen**: Foto lembar dokumen, struk, atau catatan fisik (`.jpg`, `.jpeg`, `.png`, `.webp`).

### 3. Ekstraksi Inti & Poin-poin Penting
* Langsung menyajikan **Ringkasan Eksekutif**, **Poin Kunci**, dan **Rangkuman Alur Pembahasan**.
* Pengguna tidak perlu pusing menelusuri ratusan baris transkrip mentah untuk menemukan topik inti.

### 4. Fitur Interaktif "Tanya AI"
* Memungkinkan pengguna berdiskusi dan menggali informasi lebih lanjut dari rekaman atau dokumen yang baru diproses.
* Dilengkapi **Chip Rekomendasi Pertanyaan Cerdas** yang secara dinamis menyesuaikan dengan konteks isi materi yang dibahas.

### 5. Pilihan Model AI Fleksibel (*Live Fetch*)
* **Siap Pakai:** Langsung berfungsi secara default menggunakan Google Gemini tanpa perlu pengaturan rumit.
* **Deteksi Model Langsung (*Live Dynamic Fetch*):** Mengambil daftar model AI resmi terkini secara langsung dari server Google Generative Language API dan OpenAI API.
* **Dukungan Kunci Pribadi (*Bring Your Own Key / BYOK*):** Pengguna dapat memasukkan kunci API Google Gemini atau OpenAI pribadi jika ingin menggunakan kuota sendiri.
* **Mode ID Model Kustom:** Fleksibilitas untuk mencoba model-model pratinjau (*preview/experimental*) terbaru.

### 6. Desain Aksesibilitas Penuh
* **Screen reader First:** Struktur semantik rapi, navigasi heading berurutan, dan deskripsi aksesibilitas tombol yang ringkas dan bebas repetisi.
* **Mode Kontras Tinggi (*High Contrast*):** Menegaskan kontras visual latar belakang dan teks demi kenyamanan pengguna *low vision*.
* **Pengatur Ukuran Huruf Dinamis (*Font Scaler*):** Pilihan ukuran teks mulai dari Normal hingga Ekstra Besar (150%).
* **Target Sentuh Ergonomis:** Seluruh tombol memenuhi standar minimum 48dp WCAG.

### 7. Riwayat Lokal & Ekspor Dokumen
* Seluruh hasil transkripsi dan analisis dokumen tersimpan secara permanen di database lokal ponsel (aman dan terjaga privasinya).
* Fitur ekspor 1-ketukan ke format **PDF** dan **TXT** langsung ke folder *Downloads* perangkat.

---

## 👥 Tim Pengembang — Astra Tek

Aplikasi ini dikembangkan dengan kolaborasi dan dedikasi penuh oleh tim **Astra Tek**:

| Anggota Tim | Peran | Kontribusi Utama |
|---|---|---|
| **Subhan Syahbana** | **Ketua Tim & Eksekutor / Programmer** | Memimpin arsitektur sistem, orkestrasi teknis, logika aplikasi Android, dan rekayasa prompt (*Prompt Engineering*). |
| **Afrida Widya Astuti** | **Inisiator Ide & Konseptor Utama (*The Brain*)** | Penggagas ide orisinal aplikasi, perancang konsep solusi, dan penyusun visi pengalaman pengguna yang inklusif. |
| **Noor Fajar Hidayat** | **Penguji Aksesibilitas & Jaminan Kualitas (*QA*)** | Melakukan pengujian mendalam fungsi TalkBack, kenyamanan navigasi suara, validasi kontras, dan pengujian lapangan bersama tim. |
| **Antigravity (Google DeepMind)** | **Mitra AI Rekayasa Perangkat Lunak (*AI Co-Developer*)** | Akselerasi penulisan kode, perancangan algoritma pemrosesan dokumen, dan integrasi cerdas API Gemini 3.8 Flash. |

---

## 📱 Panduan Pemasangan (*Installation*)

1. Unduh berkas installer APK terbaru:
2. Buka berkas APK di ponsel Android Anda.
3. Jika muncul dialog keamanan, izinkan *"Pasang dari sumber tidak dikenal" (Install from unknown sources)*.
4. Buka aplikasi **Aksesibel Transcribe**, dan aplikasi langsung siap digunakan!

> **Spesifikasi Perangkat:**
> * Sistem Operasi: Android 8.0 (Oreo / API Level 26) ke atas (Direkomendasikan Android 10+).
> * Arsitektur: Kompatibel dengan perangkat ARM64, ARMv7, x86, dan x86_64.
> * Layanan Aksesibilitas: Mendukung penuh Android Accessibility Suite / TalkBack versi terbaru.

---

## 🛠️ Tumpukan Teknologi (*Tech Stack*)

* **Bahasa Pemrograman:** Kotlin 2.0+
* **Antarmuka (UI):** Jetpack Compose dengan Material Design 3
* **Arsitektur:** MVVM (Model-View-ViewModel) dengan StateFlow & Coroutines
* **Mesin AI:** Google Gemini Interactions API (`gemini-3.8-flash`) & OpenAI API
* **Jaringan & Parsing:** OkHttp 4, Kotlinx Serialization
* **Penyimpanan Aman:** AndroidX EncryptedSharedPreferences (AES-256 GCM)
* **Aksesibilitas:** Android Accessibility Semantics API & TalkBack Integration

---

## 📄 Lisensi

Hak Cipta © 2026 **Astra Tek**. Seluruh hak cipta dilindungi undang-undang.
Dikembangkan khusus untuk inovasi aksesibilitas dan inklusi teknologi digital.
