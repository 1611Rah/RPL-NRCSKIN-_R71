# ✦ NRCSKIN

Sistem Informasi Penjualan Skincare Berbasis Website Mobile yang dirancang untuk memudahkan pelanggan menelusuri katalog produk, melihat detail produk, mengelola keranjang belanja, dan melakukan *checkout* pesanan, sekaligus menyediakan panel administrasi untuk mengelola kategori, produk, dan transaksi.

---

## 🔗 Tautan Proyek

* **Live Hosting / Aplikasi:** [https://nrcskin.43-130-228-96.sslip.io/](https://nrcskin.43-130-228-96.sslip.io/)
* **Desain UI/UX (Figma):** [https://www.figma.com/design/TbpK6WMaiQTdoofx7WCa83/NRCSKIN?node-id=0-1&t=oW7oq5swPDZApqFK-1](https://www.figma.com/design/TbpK6WMaiQTdoofx7WCa83/NRCSKIN?node-id=0-1&t=oW7oq5swPDZApqFK-1)

---

## 📱 Isi & Tampilan Aplikasi NRCSKIN

Aplikasi web ini mengusung tata letak *mobile container* (`mobile-container`) dengan navigasi yang ringkas sesuai peran pengguna (**Pelanggan** dan **Admin**). Berikut rincian isi dan fitur yang ada pada tiap tampilan:

### 1. Autentikasi (`login.php`, `register.php`, `logout.php`)
* **Login:** Form masuk menggunakan kredensial akun pengguna untuk memulai sesi (`user_id`, `username`, dan `role`), mengarahkan pelanggan ke halaman utama (`index.php`) dan admin ke halaman admin (`admin/index.php`).
* **Registrasi:** Form pendaftaran akun pelanggan baru untuk menyimpan data pengguna ke sistem.
* **Logout:** Mengakhiri sesi aktif dan mengembalikan pengguna ke halaman `login.php`.

### 2. Homepage & Katalog Produk (`index.php`)
* **Header & Navigasi:** Menampilkan identitas merek **✦ NRCSKIN** dan akses cepat ke fitur utama/keranjang/akun.
* **Pencarian Produk:** Kolom pencarian untuk menyaring produk berdasarkan kata kunci nama produk.
* **Daftar Katalog Produk:** Menampilkan kartu produk dari database (nama produk, harga, label *Produk Diskon* serta harga coret bila tersedia, dan akses menuju detail produk).

### 3. Detail Produk (`detail.php`)
* **Informasi Produk:** Menampilkan rincian produk terpilih (nama, harga, stok, deskripsi, dan informasi terkait).
* **Aksi Keranjang:** Tombol/aksi untuk menambahkan produk ke keranjang belanja atau menambah kuantitas jika produk sudah ada di keranjang.

### 4. Keranjang Belanja (`keranjang.php`)
* **Daftar Item Keranjang:** Menampilkan produk yang ditambahkan beserta kuantitas (`qty`) dan perhitungan harga item.
* **Pengaturan Kuantitas:**
  * Tombol **plus (`+`)** untuk menambah jumlah item.
  * Tombol **minus (`-`)** untuk mengurangi jumlah item saat kuantitas lebih dari satu, atau menghapus item dari keranjang jika kuantitas bernilai satu.
* **Aksi Lanjut:** Navigasi kembali ke katalog/halaman sebelumnya atau menuju halaman *checkout*.

### 5. Halaman Checkout & Konfirmasi (`checkout.php` & `sukses.php`)
* **Daftar Ringkasan Item:** Menampilkan produk yang akan dibeli beserta harga satuan dan jumlah (`qty`).
* **Alamat Pengiriman:** Menampilkan informasi pelanggan (`username`, `no_hp`) dan kolom `alamat` yang dapat diisi/disesuaikan.
* **Metode Pembayaran:** Pilihan metode pembayaran **QRIS** dan **COD**.
* **Catatan Pesanan:** Kolom input opsional untuk catatan tambahan pesanan.
* **Rincian Pembayaran & Tombol Pesan:** Menampilkan *Subtotal Pesanan*, *Subtotal Pengiriman* (ongkir tetap Rp6.000), *Total Pembayaran*, serta tombol **Buat Pesanan** yang menyimpan pesanan & rinciannya, mengurangi stok produk, mengosongkan keranjang, lalu mengarahkan ke `sukses.php`.

### 6. Panel Admin (`admin/index.php`, `admin/kategori.php`, `admin/produk.php`, `admin/transaksi.php`)
* **Kontrol Akses Admin:** Memastikan hanya sesi dengan *role* admin yang dapat mengakses halaman administrasi.
* **Manajemen Kategori:** Form tambah kategori dan daftar kategori yang tersedia.
* **Manajemen Produk:** Form tambah produk (nama, harga, stok, deskripsi, status) dan pengelolaan daftar produk.
* **Manajemen Transaksi:** Melihat daftar pesanan masuk dari pelanggan dan mengubah status pesanan menjadi **Selesai**.

---

## 🗄️ Struktur Data Utama (`nrcskin_db`)

Aplikasi ini menggunakan database relasional dengan tabel-tabel utama berikut:
* `users` — data akun pengguna dan *role* (`user` / `admin`)
* `kategori` — kategori produk skincare
* `produk` — data katalog produk, harga, dan stok
* `keranjang` — item belanja aktif per pengguna
* `pesanan` — data header pesanan pelanggan
* `pesanan_detail` — rincian item produk per pesanan

---

## 🛠️ Teknologi & Lingkungan

* **Backend & Frontend:** PHP, HTML5, CSS3 (`assets/style.css`), Font Awesome
* **Database:** MySQL / MariaDB (`nrcskin_db`)
* **Server Lokal / Deployment:** XAMPP / Apache & Live Hosting (`nrcskin.43-130-228-96.sslip.io`)

## AUTHOR
* SITI RAHMAWATI
* CHRISTINA MAYMIPAWATI
* NAFA NUR AMELIA
