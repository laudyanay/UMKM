# Rencana Katalog Digital — Usaha Aneka Mochi & Donut

## 1. Masalah Pelanggan

Pelanggan Gen Z kesulitan menemukan varian rasa mochi dan donut yang sesuai dengan selera maupun budget mereka secara cepat karena harus menunggu dan menggulir foto produk yang dikirim satu per satu lewat chat WhatsApp.

---

## 2. Fitur dan Alasan Tiap Fitur

Sesuai batasan sistem (1 file HTML untuk pemula, tanpa login, tanpa keranjang, dan tanpa pembayaran), katalog hanya memuat fitur inti berikut:

1. **Daftar Produk**
   - **Alasan:** Menggantikan kebiasaan mengirim foto satu per satu di WhatsApp. Seluruh varian rasa mochi dan donut tampil sekaligus dalam satu halaman rapi (foto, nama varian, kategori, dan harga) sehingga pelanggan bisa langsung melihat semua pilihan saat membuka link katalog.

2. **Pencarian (Berdasarkan Nama)**
   - **Alasan:** Pelanggan Gen Z terbiasa mencari rasa spesifik secara instan. Kolom pencarian memungkinkan mereka langsung mengetik nama varian atau rasa yang diinginkan (misalnya "matcha", "strawberry", "cokelat", atau "bomboloni") tanpa harus menggulir seluruh daftar.

3. **Filter (Berdasarkan Kategori dan Harga)**
   - **Alasan:** Membantu pelanggan menyaring menu sesuai jenis produk (misalnya Mochi Krim, Mochi Buah, Donut Klasik, Donut Spesial, Paket Box) dan sesuai uang saku mereka, sehingga keputusan memilih menu menjadi jauh lebih cepat.

4. **Tombol Pesan WhatsApp**
   - **Alasan:** Menjembatani katalog dengan alur jualan UMKM yang sudah berjalan. Saat pelanggan klik tombol pesan pada satu produk, WhatsApp langsung terbuka dengan isi pesan otomatis berisi nama produk yang dipilih—praktis tanpa perlu fitur keranjang atau checkout.

5. **Satu Keputusan Bisnis**
   - **Alasan:** Memberikan satu aturan atau penanda bisnis yang konsisten di dalam katalog agar pelanggan lebih yakin saat memilih varian dan chat WhatsApp yang masuk lebih siap transaksi, tanpa menambah kerumitan teknis.

---

## 3. Urutan Pengerjaan (Satu Fitur per Langkah)

Pengerjaan dilakukan bertahap di dalam satu file `katalog.html` (mengganti data demo menjadi daftar varian mochi dan donut usaha Anda):

1. **Langkah 1 — Daftar Produk**
   Masukkan daftar varian mochi dan donut asli usaha (nama rasa/varian, kategori, harga, dan foto produk) ke dalam `katalog.html`, lalu pastikan seluruh kartu produk tampil rapi dan mudah dibaca di layar HP.

2. **Langkah 2 — Pencarian**
   Tambahkan kotak pencarian di bagian atas katalog agar ketika pelanggan mengetik nama rasa atau menu, daftar produk langsung menyusut sesuai kata kunci yang dicari.

3. **Langkah 3 — Filter Kategori dan Harga**
   Tambahkan pilihan filter kategori menu serta filter rentang harga, lalu pastikan filter ini bekerja berdampingan dengan kotak pencarian.

4. **Langkah 4 — Tombol Pesan WhatsApp**
   Pasang tombol "Pesan lewat WhatsApp" di setiap kartu produk yang mengarah ke nomor WhatsApp usaha dengan draf pesan otomatis berisi nama varian yang diklik.

5. **Langkah 5 — Penerapan Satu Keputusan Bisnis**
   Terapkan satu keputusan bisnis yang Anda pilih (dari Bagian 4 di bawah) ke dalam data produk, tampilan kartu menu, atau format pesan WhatsApp, lalu uji langsung dari HP sebelum link dibagikan ke pelanggan.

---

## 4. Tiga Pilihan Keputusan Bisnis

Silakan pilih **satu** keputusan bisnis di bawah ini yang paling sesuai dengan cara operasional usaha mochi dan donut Anda saat ini:

### Pilihan A: Sistem Menu Satuan & Paket Box Jadi (Harga Pasti, Tanpa Custom Mix di Katalog)
Seluruh produk yang ditampilkan di katalog berupa varian satuan atau paket box yang sudah ditentukan isinya dengan harga tetap (misalnya Mochi Matcha satuan atau Box Mix isi 6).

- **Kelebihan:**
  - Harga langsung jelas dari awal untuk pelanggan Gen Z yang sensitif terhadap total biaya.
  - Mencegah kerumitan keranjang belanja atau kalkulator custom isi box di katalog.
  - Sangat mudah dikelola pemula di 1 file HTML karena setiap produk punya satu harga pasti.
- **Kekurangan:**
  - Kurang fleksibel bagi pelanggan yang ingin memilih kombinasi rasa sendiri dalam satu box, sehingga permintaan mix custom tetap perlu dibahas manual di chat WhatsApp.

### Pilihan B: Penanda Status Ketersediaan Menu ("Ready Hari Ini" vs "Habis")
Setiap varian mochi dan donut diberi status ketersediaan yang diperbarui pemilik usaha agar pelanggan tahu rasa mana yang masih tersedia hari itu.

- **Kelebihan:**
  - Sangat cocok untuk produk fresh harian seperti mochi buah dan donut yang stoknya bisa habis di tengah hari.
  - Mengurangi kekecewaan pelanggan yang sudah niat memesan lewat WhatsApp tetapi ternyata rasa incarannya sudah habis.
  - Menghemat waktu admin karena tidak perlu berulang kali membalas pesan untuk mengabari stok kosong.
- **Kekurangan:**
  - Pemilik usaha harus disiplin mengubah status stok di file HTML setiap kali ada varian yang habis atau baru matang.

### Pilihan C: Penanda Menu "Best Seller" dan Keterangan Isi/Rasa Utama per Produk
Setiap produk diberi label khusus untuk varian terlaris ("Best Seller / Favorit") serta keterangan singkat isi atau tekstur rasa (misalnya "Isi Stroberi Utuh & Krim" atau "Lumer Cokelat Belgia").

- **Kelebihan:**
  - Membantu pelanggan baru memilih rasa unggulan tanpa perlu bertanya "yang paling laku rasa apa?".
  - Mengurangi pertanyaan berulang tentang isi mochi atau topping donut sebelum memesan.
  - Tidak perlu diubah setiap hari seperti status stok harian, sehingga lebih ringan dikelola pemula.
- **Kekurangan:**
  - Tidak mencegah chat untuk varian yang sedang habis jika stok sedang kosong.
  - Jika terlalu banyak menu diberi label favorit, pelanggan tetap bisa bingung menentukan pilihan.

---

**Langkah Selanjutnya:** Silakan tentukan pilihan keputusan bisnis Anda (**Pilihan A**, **Pilihan B**, atau **Pilihan C**) jika ingin memfokuskan katalog hanya pada aturan tersebut.
