#  Dokumentasi Proyek Kolaboratif: SIP Surat SaaS
*(Aplikasi Persuratan & Tanda Tangan Elektronik / TTE Digital Sekolah)*

---

Kelas			: Informatika 5B
Kelompok 	: 2
Anggota 	: - Hasby Ash-Shiddiq (240160121042)
			      - Muhamad Abdul Rokib (240160121071)
			      - M. Inzaghi Dliyaul Awliya Romedona (240160121127)
		    	  - Oki Hoeruman (240160121045)
		    	  - Rama Widia Jaya Saputra (240160121100)


Berikut adalah dokumentasi detail dari tampilan antarmuka dan fungsi seluruh menu yang telah kami bangun pada proyek kolaboratif ini:

### 1. Menu Landing Page Awal (Hero Section)
*Tampilan utama saat pengguna pertama kali mengakses website.*

Bagian *Hero Section* dirancang sebagai wajah utama platform SaaS ini. Memiliki desain modern dengan perpaduan gradasi warna gelap yang elegan (*dark slate*). Dilengkapi dengan *Value Proposition* yang jelas untuk menarik minat instansi pendidikan, serta tombol *Call-to-Action* (CTA) ganda yang mengarahkan pengunjung untuk langsung mencoba demo atau melihat estimasi harga.
<img width="896" height="411" alt="landingpage" src="https://github.com/user-attachments/assets/57dffc1d-4084-4b1f-bd94-ea1512a19f76" />

### 2. Menu Keunggulan
*Bagian yang menjelaskan keunggulan sistem seperti TTE instan, template otomatis, dan arsip digital.*

Menu ini menjabarkan solusi dari permasalahan birokrasi sekolah. Disajikan dalam bentuk *feature cards* yang informatif, menjelaskan tiga pilar utama aplikasi: 
1. **TTE Anywhere & Anytime:** Memungkinkan Kepala Sekolah mengesahkan dokumen secara legal dari mana saja.
2. **Formulir Template Otomatis:** Mempercepat kerja staf TU tanpa harus menyusun format surat dari nol.
3. **Arsip Digital Terpusat:** Memastikan tidak ada lagi dokumen fisik yang hilang atau rusak.
<img width="950" height="421" alt="fitur-keunggulan" src="https://github.com/user-attachments/assets/cbb7d36d-e6d3-4ddc-9efd-1e1cccdf4e30" />

### 3. Menu Paket Harga
*Katalog pilihan berlangganan untuk instansi (Paket Basic, Pro Sekolah, dan Yayasan).*

Menampilkan transparansi biaya (*Pricing Plan*) yang dapat disesuaikan dengan skala instansi. Dibagi menjadi tiga tingkatan (Basic, Pro, dan Custom) yang dilengkapi dengan rincian limitasi akun dan fitur. Kartu paket "Pro Sekolah" diberi *highlight* khusus sebagai rekomendasi terbaik (*Best Value*) untuk memudahkan calon klien mengambil keputusan.
<img width="935" height="418" alt="paket-harga" src="https://github.com/user-attachments/assets/d0a0ea3a-63fe-489e-b3a7-f227bd37a68a" />

### 4. Menu Formulir Pesanan
*Formulir interaktif bagi sekolah yang ingin memesan atau mengajukan demo sistem.*

Formulir ini berfungsi sebagai *Lead Generation*. Dirancang agar ramah pengguna (*user-friendly*) dengan isian yang mencakup nama, jabatan, nama instansi, nomor WhatsApp, serta pilihan paket. Dilengkapi dengan validasi input untuk mencegah data kosong dan *flash message* notifikasi ketika pesan berhasil terkirim.
<img width="949" height="404" alt="form-pesan" src="https://github.com/user-attachments/assets/94f77c17-4366-4959-9b46-4faf2cff5803" />

### 5. Menu Login
*Halaman masuk sistem berdesain landscape modern dengan fitur keamanan dan Google SSO.*

Halaman autentikasi dibangun dengan struktur tata letak *landscape* (dua kolom) berbasis Flexbox murni sehingga sangat presisi dan responsif di berbagai perangkat. Selain fitur login standar dengan tingkat keamanan tinggi, halaman ini juga terintegrasi dengan **Google Single Sign-On (SSO)** menggunakan *Laravel Socialite* untuk mempercepat proses masuk pengguna tanpa perlu menghafal kata sandi.
<img width="947" height="421" alt="halaman-login" src="https://github.com/user-attachments/assets/121637a5-7b03-4dee-8c3e-6490a8e8be2d" />

### 6. Menu Register
*Halaman pendaftaran akun baru instansi pendidikan.*

Menggunakan bahasa desain visual yang senada dengan halaman Login. Sistem pendaftaran ini dilengkapi dengan **Custom Rule Password** (minimal 8 karakter, wajib mengandung kombinasi huruf besar, huruf kecil, angka, dan simbol) untuk memastikan bahwa akun instansi yang didaftarkan memiliki standar keamanan tingkat tinggi guna melindungi data sensitif sekolah.
<img width="949" height="404" alt="halaman-register" src="https://github.com/user-attachments/assets/0a2f8a10-647c-4917-8a69-8dc456ec3447" />

### 7. Menu Dashboard
*Panel utama setelah pengguna berhasil masuk, berisi ringkasan statistik surat dan tabel arsip.*

Merupakan pusat kendali (*Command Center*) bagi staf TU maupun Kepala Sekolah. Dashboard ini dirancang agar informatif dan *clean*, menampilkan widget statistik *real-time* (seperti total surat masuk dan surat menunggu TTE) serta tabel riwayat dokumen yang responsif, memudahkan pengguna untuk melacak, menyetujui, atau mengunduh arsip digital dengan satu klik.
<img width="949" height="413" alt="dashboard-admin" src="https://github.com/user-attachments/assets/4a817c6a-6a4c-4df6-8e00-f294a628b4aa" />

---

##  Penjelasan Lengkap Tema Kolaboratif

### **Latar Belakang & Tema**
Proyek ini mengusung tema **"Digitalisasi Tata Kelola Administrasi dan Pengesahan Dokumen Sekolah Berbasis SaaS (Software as a Service)"**. Tema ini dilatarbelakangi oleh banyaknya institusi pendidikan yang masih terjebak pada birokrasi persuratan manual—mengakibatkan penumpukan kertas, lambatnya pengesahan saat pimpinan tidak di tempat, dan tingginya risiko dokumen hilang/rusak.

### **Bentuk Kolaborasi dalam Proyek**
Untuk mewujudkan solusi tersebut, proyek ini dikembangkan dengan memadukan berbagai disiplin ilmu rekayasa perangkat lunak dalam tim yang kolaboratif:
1. **Frontend & UI/UX Design:** Mengubah ide menjadi antarmuka visual yang nyata. Bertanggung jawab penuh atas struktur *Landing Page*, *responsiveness*, desain kartu interaktif, serta perancangan layout *Login & Register* berstandar premium dengan CSS Flexbox & Bootstrap.
2. **Backend & Database Engineering:** Merancang logika sistem agar aplikasi berfungsi dengan baik. Bertanggung jawab atas pengelolaan basis data (MySQL), implementasi MVC (Model-View-Controller) menggunakan *Laravel*, pengelolaan sesi pengguna, serta integrasi API Google SSO.
3. **Keamanan Sistem (Security):** Memastikan sistem tangguh terhadap celah keamanan dengan mengaplikasikan aturan kata sandi khusus, validasi *input/request*, perlindungan CSRF, dan lokalisasi email untuk pemulihan akun.

Melalui sinergi pengembangan ini, aplikasi **SIP Surat SaaS** dapat beroperasi sebagai platform terintegrasi yang siap pakai, aman, dan revolusioner untuk memajukan sistem informasi sekolah di era digital.
