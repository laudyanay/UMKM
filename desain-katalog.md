# Rancangan Tampilan Katalog — Usaha Aneka Mochi & Donut

Rancangan ini dibuat khusus untuk katalog usaha **berbagai macam rasa mochi dan donut** yang mayoritas dibuka pelanggan Gen Z dari layar HP, dengan prinsip teks mudah dibaca dan tombol nyaman ditekan.

---

## 1. Urutan Informasi di Kartu Produk

Berdasarkan data per produk (`thumbnail`, `title`, `category`, `price`, `stock`) serta tombol pesan ke WhatsApp, urutan informasi dari atas ke bawah pada setiap kartu adalah:

1. **Foto Produk (`thumbnail`)** di bagian paling atas kartu.
   - *Alasan:* Untuk mochi dan donut, tampilan warna kue, isian krim atau buah, dan topping glaze adalah daya tarik utama yang membuat pelanggan langsung tergoda.
2. **Label Ketersediaan (`stock`)** di sudut atas foto (penanda "Tersedia" atau "Habis").
   - *Alasan:* Varian mochi dan donut tertentu sering habis lebih cepat; label ini membuat pelanggan langsung tahu mana yang siap dipesan hari ini.
3. **Nama Varian (`title`)** dengan huruf tebal dan ukuran jelas (maksimal dua baris).
   - *Alasan:* Setelah tertarik melihat foto, pelanggan segera memastikan rasa dan jenis menunya (misalnya *Mochi Daifuku Strawberry* atau *Donut Bomboloni Vanilla*).
4. **Kategori & Keterangan Rasa (`category`)** sebagai label kecil tepat di bawah nama menu (misalnya *Mochi Krim*, *Mochi Buah*, *Donut Klasik*, *Donut Spesial*, *Paket Box*).
   - *Alasan:* Memudahkan pelanggan membedakan varian mochi dan donut secara sekilas saat membandingkan beberapa kartu.
5. **Harga (`price`)** dengan ukuran huruf lebih besar, tebal, dan warna menonjol.
   - *Alasan:* Pelanggan Gen Z sangat peka terhadap harga; menonjolkan harga membantu mereka langsung mencocokkan menu dengan budget.
6. **Tombol "Pesan lewat WhatsApp"** selebar penuh kartu di bagian paling bawah, dengan tinggi tombol yang cukup tebal agar nyaman disentuh jari.
   - *Alasan:* Tombol aksi berada di posisi paling akhir setelah pelanggan yakin dengan foto, rasa, dan harga, serta ukurannya cukup besar agar tidak salah tekan di layar HP.

---

## 2. Letak Pencarian dan Filter

- **Kotak Pencarian** diletakkan di bagian paling atas halaman, tepat di bawah nama/judul toko, dengan lebar penuh mengikuti layar.
- **Filter Kategori dan Filter Harga** diletakkan tepat di bawah kotak pencarian dalam bentuk deretan tombol pilihan mendatar (bisa digeser ke kanan-kiri di layar HP).
- **Alasan:** Begitu membuka link katalog dari HP, pelanggan langsung melihat kotak pencarian dan pilihan kategori mochi/donut serta rentang harga tanpa harus menggulir halaman ke bawah. Susunan tombol mendatar juga menghemat ruang layar HP.

---

## 3. Jumlah Kolom di HP dan Desktop

- **Di HP:** **1 kolom** (satu kartu penuh per baris).
  - *Alasan:* Layar HP sempit; tampilan 1 kolom membuat foto mochi dan donut tampak besar dan menggugah selera, nama varian dan harga tidak terpotong, serta tombol WhatsApp selebar layar sangat mudah ditekan ibu jari.
- **Di Desktop (Laptop/Komputer):** **3 kolom** per baris.
  - *Alasan:* Layar desktop jauh lebih lebar; membagi menjadi 3 kolom membuat pelanggan bisa melihat berbagai varian mochi dan donut sekaligus dengan rapi.

---

## 4. Warna (Kode Hex) dan Font

> **Catatan:** File `index.html` belum ditemukan di folder workspace saat rancangan ini dibuat, sehingga pilihan warna dan font di bawah ini disiapkan agar senada dengan suasana manis dan lembut untuk usaha mochi dan donut.

### Palet Warna
- **Stroberi Manis (`#D94862`)** — Warna utama untuk penekanan harga, tombol kategori aktif, dan identitas toko dessert.
  - *Alasan:* Memberi kesan manis, segar, dan modern yang disukai pelanggan Gen Z.
- **Persik Hangat (`#F28482`) & Pink Pastel (`#FDE8EC`)** — Warna pendukung untuk sorotan ringan, label kategori, dan tombol filter harga aktif.
  - *Alasan:* Melengkapi warna utama agar tampilan terasa lembut, estetik, dan cocok untuk produk kue/dessert.
- **Krem Susu (`#FFF9F5`)** — Warna latar belakang halaman.
  - *Alasan:* Terasa hangat seperti warna adonan mochi/krim dan lebih nyaman di mata dibanding putih polos.
- **Putih Bersih (`#FFFFFF`) dengan Garis Tepi (`#F3E5E0`)** — Warna latar dan batas kartu produk.
  - *Alasan:* Memisahkan setiap varian dengan rapi sehingga foto mochi dan donut tetap menonjol.
- **Hitam Lembut (`#1F1F1F`)** untuk teks utama dan **Abu-abu Gelap (`#5C5C5C`)** untuk teks keterangan.
  - *Alasan:* Memberi kontras tinggi di atas kartu putih sehingga nama varian dan harga tetap mudah dibaca.
- **Hijau WhatsApp (`#1B8A4B`) dengan teks Putih (`#FFFFFF`)** — Warna tombol pesan.
  - *Alasan:* Langsung dikenali pelanggan sebagai tombol untuk memesan lewat WhatsApp dan jelas dibedakan dari elemen lain.
- **Abu-abu Netral (`#E5E7EB` dengan teks `#4B5563`)** — Warna penanda saat stok habis.
  - *Alasan:* Memberi tanda visual cepat bahwa varian tersebut sedang kosong.

### Pilihan Font
- **Plus Jakarta Sans** (atau font bawaan HP yang bersih jika tanpa koneksi).
  - *Alasan:* Huruf bergaya modern tanpa kait (*sans-serif*) dengan sudut lembut sehingga terasa cocok dengan tema mochi dan donut, sekaligus membuat angka harga mudah dibaca sekilas di layar HP.

---

## 5. Tampilan dan Kalimat untuk 5 Kondisi Khusus

Semua kalimat dan petunjuk di bawah ini menggunakan bahasa sehari-hari pelanggan agar langsung dipahami tanpa istilah teknis.

### 1. Produk Sedang Dimuat
- **Yang dilihat pelanggan:**
  - Daftar menu belum muncul; sebagai gantinya tampil beberapa kotak kartu bayangan berwarna lembut (atau tanda lingkaran berputar sederhana) di area daftar menu.
  - Kalimat di atasnya: *"Sebentar ya, pilihan mochi dan donut manis sedang disiapkan..."*
- **Yang bisa dilakukan pelanggan berikutnya:**
  - Cukup menunggu beberapa detik sampai foto dan daftar varian muncul di layar.

### 2. Gagal Memuat Produk
- **Yang dilihat pelanggan:**
  - Kotak pesan yang tenang di tengah halaman dengan ikon peringatan sederhana.
  - Kalimat: *"Maaf, daftar menu gagal dibuka. Pastikan internet di HP Anda aktif, lalu coba buka lagi."*
  - Di bawah kalimat terdapat dua tombol yang jelas: tombol utama **"Coba Buka Lagi"** dan tombol tambahan **"Chat WhatsApp Penjual"**.
- **Yang bisa dilakukan pelanggan berikutnya:**
  - Memeriksa koneksi internet HP lalu menekan tombol **"Coba Buka Lagi"**, atau langsung menekan **"Chat WhatsApp Penjual"** agar tetap bisa bertanya rasa yang tersedia dan memesan lewat chat.

### 3. Hasil Pencarian Kosong
- **Yang dilihat pelanggan:**
  - Area daftar menu kosong dan menampilkan kalimat ramah di tengah layar: *"Varian yang Anda cari belum ketemu. Coba ketik rasa lain seperti 'matcha', 'strawberry', 'cokelat', atau 'donut', atau tampilkan semua menu."*
  - Di bawah kalimat terdapat satu tombol besar: **"Lihat Semua Menu"**.
- **Yang bisa dilakukan pelanggan berikutnya:**
  - Mengubah atau menghapus kata di kotak pencarian, menghapus pilihan kategori atau harga yang sedang dipilih, atau menekan tombol **"Lihat Semua Menu"** untuk kembali melihat seluruh pilihan mochi dan donut.

### 4. Stok Habis
- **Yang dilihat pelanggan:**
  - Kartu varian tersebut tampak lebih redup dibanding varian lainnya.
  - Di sudut foto muncul penanda jelas bertuliskan **"Habis"**.
  - Di dekat harga terdapat keterangan singkat: *"Maaf, varian ini sedang habis."*
  - Tombol di bagian bawah kartu berwarna abu-abu, tidak bisa ditekan, dan bertuliskan **"Stok Habis"**.
- **Yang bisa dilakukan pelanggan berikutnya:**
  - Memilih rasa mochi atau varian donut lain yang masih tersedia di daftar, atau menghubungi WhatsApp penjual jika ingin menanyakan kapan varian tersebut dibuat lagi.

### 5. Foto Produk Tidak Muncul
- **Yang dilihat pelanggan:**
  - Kotak foto di bagian atas kartu tidak dibiarkan kosong atau rusak, melainkan menampilkan gambar pengganti sederhana (misalnya ilustrasi mochi/donut atau logo toko) dengan tulisan singkat di tengahnya: *"Foto belum tersedia"*.
  - Nama varian, kategori, harga, dan tombol **"Pesan lewat WhatsApp"** di bawahnya tetap tampil normal.
- **Yang bisa dilakukan pelanggan berikutnya:**
  - Tetap membaca nama varian, kategori, dan harga seperti biasa, lalu menekan **"Pesan lewat WhatsApp"** untuk langsung memesan atau meminta foto asli varian tersebut lewat chat WhatsApp.
