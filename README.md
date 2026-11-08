<img width="896" height="411" alt="landingpage" src="https://github.com/user-attachments/assets/784b0aa7-d93f-427b-9ce7-37c35b5f590c" />
# Proyek Kolaboratif: SIP Surat SaaS (Aplikasi Persuratan & TTE Digital Sekolah)

## 1. Tangkapan Layar (Screenshot) Landing Page
*(Catatan: Anda dapat mengunggah tangkapan layar tampilan Landing Page aplikasi SIP Surat ke dalam folder repository, lalu tampilkan gambarnya di sini)*

> **Tampilan Antarmuka Landing Page SIP Surat SaaS:**
> ![Screenshot Landing Page](screenshot-landing-page.png)

---

## 2. Penjelasan Tema Proyek Kolaboratif

### **A. Tema Proyek**
Proyek ini mengusung tema **"Digitalisasi Tata Kelola Administrasi dan Pengesahan Dokumen Sekolah Berbasis SaaS (Software as a Service)"**. Tema ini dipilih untuk menyelesaikan permasalahan nyata di instansi pendidikan (seperti sekolah/madrasah) yang sering mengalami kendala birokrasi surat-menyurat manual, lambatnya proses pengesahan akibat pimpinan dinas atau Kepala Sekolah sedang bertugas di luar, serta risiko hilangnya arsip fisik.

### **B. Deskripsi Singkat & Kolaborasi**
**SIP Surat SaaS** adalah platform berbasis web yang dirancang untuk mempercepat proses pembuatan surat resmi sekolah (seperti SPPD, Undangan, Surat Keterangan, dan Dispensasi), pengelolaan arsip digital terpusat, serta pembubuhan **Tanda Tangan Elektronik (TTE)** oleh Kepala Sekolah secara instan dan sah secara hukum.

Proyek ini dikembangkan secara kolaboratif dengan membagi peran fungsional dalam pengembangan perangkat lunak modern:
* **Frontend & UI/UX Design:** Mengembangkan antarmuka berbasis *Bootstrap 5* dan *Tailwind CSS* dengan konsep *modern slate dark mode*, navigasi responsif, serta desain halaman autentikasi (*Login & Register*) bertema landscape dua kolom yang elegan.
* **Backend & Database Engineering:** Membangun inti sistem menggunakan framework **Laravel**, mengintegrasikan pangkalan data **MySQL** (`db_praktikum_auth`), serta menerapkan sistem autentikasi aman menggunakan **Laravel Breeze** dan **Google Single Sign-On (SSO)** melalui *Laravel Socialite*.
* **Keamanan & Validasi Sistem:** Menerapkan *Custom Rule Password* dengan kompleksitas tinggi (minimal 8 karakter, kombinasi huruf besar-kecil, angka, dan simbol) serta lokalisasi pesan sistem dan pemulihan sandi (*Password Reset*) menggunakan Bahasa Indonesia baku.

### **C. Fitur Utama Sistem**
1. **Landing Page Profesional & Responsif:** Menampilkan informasi keunggulan platform, tabel paket berlangganan sekolah (Basic, Pro, Yayasan), serta formulir pemesanan/demo interaktif.
2. **Autentikasi Aman & Google SSO:** Menyediakan sistem registrasi dan login berlapis dengan validasi sandi ketat serta kemudahan akses cepat menggunakan akun Google.
3. **Panel Dashboard Operasional:** Halaman khusus pengguna terautentikasi yang menampilkan ringkasan statistik surat masuk, dokumen yang menunggu TTE, riwayat arsip digital, dan tombol aksi cepat.
4. **Keamanan Dokumen & TTE:** Sistem enkripsi verifikasi berbasis *passphrase* untuk memastikan keabsahan tanda tangan elektronik Kepala Sekolah pada setiap dokumen yang diterbitkan.
