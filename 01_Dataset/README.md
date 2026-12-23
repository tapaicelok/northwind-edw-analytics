# Dataset — Northwind Traders

## 1. Deskripsi Dataset

Project ini menggunakan dataset Northwind Traders yang diperoleh dari Maven Analytics. Northwind Traders merupakan perusahaan fiktif yang bergerak dalam bidang distribusi makanan dan minuman kepada pelanggan bisnis di berbagai negara.

Dataset ini mencakup informasi transaksi penjualan, produk, kategori produk, pelanggan, karyawan, serta penyedia jasa pengiriman. Data tersebut digunakan sebagai sumber utama dalam perancangan Enterprise Data Warehouse (EDW) dan pengembangan Business Intelligence (BI).

## 2. Dataset Overview

| Informasi | Keterangan |
|---|---|
| Nama Dataset | Northwind Traders |
| Sumber | Maven Analytics |
| Industri | Food and Beverage Distribution |
| Format Data | CSV |
| Periode Data | 4 Juli 2013 – 6 Mei 2015 |
| Jumlah Tabel | 7 tabel |
| Jumlah Pesanan | 830 |
| Jumlah Detail Pesanan | 2.155 |
| Jumlah Produk | 77 |
| Jumlah Kategori Produk | 8 |
| Jumlah Pelanggan | 91 |
| Jumlah Karyawan | 9 |
| Jumlah Penyedia Pengiriman | 3 |

## 3. Struktur Dataset

| Nama File | Jumlah Record | Deskripsi |
|---|---:|---|
| categories.csv | 8 | Informasi kategori produk. |
| customers.csv | 91 | Informasi identitas dan lokasi pelanggan. |
| employees.csv | 9 | Informasi karyawan dan hubungan atasan. |
| orders.csv | 830 | Informasi transaksi pesanan dan pengiriman. |
| order_details.csv | 2.155 | Rincian produk dalam setiap pesanan. |
| products.csv | 77 | Informasi produk, harga, dan kategori. |
| shippers.csv | 3 | Informasi penyedia jasa pengiriman. |

## 4. Data Dictionary

### 4.1 Categories

Menyimpan informasi pengelompokan produk berdasarkan kategori.

| Attribute | Description |
|---|---|
| categoryID | Identitas unik kategori. |
| categoryName | Nama kategori produk. |
| description | Deskripsi kategori. |

### 4.2 Customers

Menyimpan informasi pelanggan Northwind Traders.

| Attribute | Description |
|---|---|
| customerID | Identitas unik pelanggan. |
| companyName | Nama perusahaan pelanggan. |
| contactName | Nama kontak pelanggan. |
| contactTitle | Jabatan kontak pelanggan. |
| city | Kota pelanggan. |
| country | Negara pelanggan. |

### 4.3 Employees

Menyimpan informasi karyawan yang menangani transaksi pesanan.

| Attribute | Description |
|---|---|
| employeeID | Identitas unik karyawan. |
| employeeName | Nama karyawan. |
| title | Jabatan karyawan. |
| city | Kota karyawan. |
| country | Negara karyawan. |
| reportsTo | Identitas atasan karyawan. |

### 4.4 Orders

Menyimpan informasi utama setiap transaksi pesanan, termasuk proses pengirimannya.

| Attribute | Description |
|---|---|
| orderID | Identitas unik pesanan. |
| customerID | Identitas pelanggan yang melakukan pemesanan. |
| employeeID | Identitas karyawan yang menangani pesanan. |
| orderDate | Tanggal pemesanan. |
| requiredDate | Tanggal barang dibutuhkan pelanggan. |
| shippedDate | Tanggal barang dikirim. |
| shipperID | Identitas penyedia jasa pengiriman. |
| freight | Biaya pengiriman pesanan. |

### 4.5 Order Details

Menyimpan rincian produk yang terdapat dalam setiap pesanan.

| Attribute | Description |
|---|---|
| orderID | Identitas pesanan. |
| productID | Identitas produk yang dipesan. |
| unitPrice | Harga satuan produk saat transaksi. |
| quantity | Jumlah unit produk yang dipesan. |
| discount | Proporsi diskon yang diberikan. |

### 4.6 Products

Menyimpan informasi produk yang dipasarkan oleh Northwind Traders.

| Attribute | Description |
|---|---|
| productID | Identitas unik produk. |
| productName | Nama produk. |
| quantityPerUnit | Informasi kuantitas atau kemasan produk. |
| unitPrice | Harga satuan produk dalam katalog. |
| discontinued | Status penghentian produk. |
| categoryID | Identitas kategori produk. |

### 4.7 Shippers

Menyimpan informasi perusahaan penyedia jasa pengiriman.

| Attribute | Description |
|---|---|
| shipperID | Identitas unik penyedia pengiriman. |
| companyName | Nama perusahaan pengiriman. |

## 5. Data Preparation

Sebelum digunakan dalam analisis, dataset dimuat ke dalam database operasional menggunakan Microsoft SQL Server. Data kemudian ditransformasikan menjadi model dimensional yang terdiri dari dua tabel fakta dan lima tabel dimensi.

Beberapa tahapan pengolahan data meliputi:

- Penyesuaian tipe data setiap atribut.
- Pemeriksaan primary key dan foreign key.
- Pemeriksaan duplikasi data.
- Penanganan nilai kosong pada tanggal pengiriman.
- Pembentukan surrogate key pada tabel dimensi.
- Perhitungan measure penjualan dan pengiriman.
- Pembentukan analytical dataset menggunakan SQL View.

## 6. Business Analytics Scope

Dataset digunakan untuk mendukung dua kebutuhan analisis bisnis.

### Sales Analytics

Analisis penjualan mencakup:

- Tren penjualan berdasarkan tahun dan kuartal.
- Kontribusi setiap kategori produk.
- Kinerja penjualan berdasarkan negara pelanggan.
- Kontribusi penjualan setiap karyawan.
- Pendapatan sebelum dan sesudah diskon.

### Shipping Analytics

Analisis pengiriman mencakup:

- Perbandingan kinerja penyedia jasa pengiriman.
- Evaluasi biaya pengiriman.
- Persentase pesanan yang sudah dikirim.
- Tingkat keterlambatan pengiriman.
- Rata-rata waktu pemrosesan pesanan.

## 7. Dataset Limitations

Dataset tidak menyediakan informasi mengenai biaya perolehan produk, aktivitas promosi, kapasitas operasional pengiriman, maupun tanggal barang diterima oleh pelanggan.

Sebanyak 21 dari 830 pesanan belum memiliki tanggal pengiriman. Oleh karena itu, perhitungan rata-rata lead time dan tingkat keterlambatan dispatch hanya menggunakan pesanan yang telah dikirim.

Selain itu, data tahun 2013 dan 2015 tidak mencakup satu tahun penuh sehingga perbandingan penjualan antarperiode perlu dilakukan secara hati-hati.

## 8. Data Source

**Maven Analytics — Northwind Traders Dataset**

Dataset digunakan untuk keperluan akademik dalam project akhir mata kuliah Enterprise Data Warehouse di BINUS University.
