---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5101 Manajemen Data]]

> [!cornell] Google BigTable dan Fitur Inti Column Family Database
>
> > ## Questions/Cues
> >
> > - Dari mana model **column family** berasal?
> > - Apa saja **fitur inti** Google BigTable?
> > - Bagaimana sebuah nilai data **diindeks**?
> > - Mengapa lokasi penyimpanan data perlu dikendalikan?
> > - Apa manfaat baris yang disimpan **terurut**?
> >
> > ## Reference Points
> >
> > - IF5101 — Column Family Databases (Pages 1-13)
> > - Sullivan, D. — *NoSQL for Mere Mortals*, 2015, Chapter 9
>
> > ### Lahirnya BigTable
> >
> > Pada tahun 2006 Google menerbitkan paper *BigTable: A Distributed Storage System for Structured Data* (Fay Chang dkk., OSDI'06). Paper ini memperkenalkan jenis database baru, yaitu **column family database**, yang dirancang untuk layanan berskala sangat besar seperti web indexing, Google Earth, dan Google Finance. BigTable kemudian menjadi model bagi database NoSQL berskala besar lain, misalnya **Cassandra**, **HBase**, dan **Accumulo**.
> >
> > ### Lima Fitur Inti
> >
> > 1. Developer memiliki **kendali dinamis atas kolom**.
> > 2. Nilai data diindeks oleh **row identifier, nama kolom, dan time stamp**.
> > 3. Pemodel data dan developer dapat **mengendalikan lokasi data**.
> > 4. Pembacaan dan penulisan sebuah **baris bersifat atomik**.
> > 5. Baris dipelihara dalam **urutan terurut**.
> >
> > ### Struktur Baris dan Kendali Dinamis
> >
> > Satu baris tersusun dari sekumpulan **column family**, dan tiap column family berisi kolom yang saling berkaitan. Contoh: column family `address` berisi street, city, state/province, postal code, dan country.
> >
> > BigTable mengambil jalan tengah: pemodel data **mendefinisikan column family di awal**, tetapi developer boleh **menambah kolom kapan saja** tanpa memperbarui definisi skema. Misalnya, perusahaan mula-mula menyimpan kolom `State` untuk pelanggan Amerika Serikat. Saat berekspansi ke Kanada yang mengenal *province*, developer cukup menambahkan kolom `Province` pada column family yang sama. Dari sudut pandang developer, column family mirip **tabel relasional** dan kolomnya berperilaku seperti **pasangan key-value**.
> >
> > ### Pengindeksan: Row, Column Name, Time Stamp
> >
> > - **Row identifier** serupa primary key, mengidentifikasi satu baris secara unik.
> > - **Column name** mengidentifikasi satu kolom.
> > - **Time stamp** mengurutkan **versi** nilai kolom.
> >
> > Penulisan nilai baru **tidak menimpa** nilai lama. Database menambahkan nilai baru beserta time stamp, sehingga aplikasi dapat menentukan versi terbaru.
> >
> > ```mermaid
> > flowchart LR
> >     R["Row key"] --> CF["Column family"]
> >     CF --> C["Column name"]
> >     C --> V1["Nilai @ t1"]
> >     C --> V2["Nilai @ t2 (terbaru)"]
> > ```
> >
> > ### Kendali Lokasi Data
> >
> > Data yang sering dipakai bersama sebaiknya disimpan berdekatan agar tidak perlu membaca banyak blok disk. Alamat jalan, kota, dan negara bagian tampak selalu berpasangan, tetapi tidak selalu: manajer penjualan yang menghitung jumlah tablet terjual bulan lalu di Colorado tidak membutuhkan nama jalan maupun kota toko. Karena itu column family database tidak menyimpan seluruh baris bersama seperti **row-oriented database**, melainkan **kelompok kolom yang berkaitan**. Kolom dalam satu column family disimpan berdekatan, sedangkan antar-column family belum tentu. Pilih model penyimpanan sesuai kebutuhan query.
> >
> > ### Atomik dan Terurut
> >
> > Operasi atas satu baris bersifat **atomik**: seluruh kolom yang diminta terbaca atau tidak sama sekali, tanpa hasil parsial.
> >
> > Baris yang **terurut** membuat **range query** mudah. Contoh: transaksi penjualan diurutkan menurut tanggal sehingga transaksi seminggu terakhir dapat diambil tanpa mengurutkan tabel besar atau memakai secondary index. Namun satu tabel hanya dapat diurutkan **dengan satu cara**, sehingga urutan harus dipilih hati-hati.

> [!cornell] #### Summary
>
> **Column family database** berakar dari paper **Google BigTable** (2006) dan menjadi dasar Cassandra, HBase, serta Accumulo. Fitur intinya adalah **kolom dinamis** di dalam column family yang didefinisikan di awal, nilai berversi yang diindeks oleh **row key, column name, dan time stamp**, **kendali lokasi** data, operasi **atomik per baris**, dan baris **terurut** yang memudahkan range query.

> [!ad-libitum]- Additional Information
>
> #### Model Mental: Map Bersarang
>
> BigTable sering dideskripsikan sebagai *sparse, distributed, persistent multidimensional sorted map*: `(row, column, timestamp) → bytes`. Kata *sparse* berarti sel kosong tidak memakan ruang.
>
> #### Column Family vs Columnar Warehouse
>
> Jangan samakan **column family database** (HBase, Cassandra) dengan **columnar storage** analitik (Parquet, ClickHouse). Yang pertama mengelompokkan kolom per family dan dioptimalkan untuk akses berbasis row key. Yang kedua menyimpan tiap kolom terpisah untuk agregasi.
>
> #### Proyek Eksplorasi Mandiri
>
> 1. Simulasikan struktur `(row, family:column, timestamp)` dengan dictionary bersarang di Python.
> 2. Tambahkan fungsi baca versi terbaru dan baca versi pada waktu tertentu.
>
> #### Bacaan Lanjutan
>
> - Chang, F. et al. *BigTable*, OSDI 2006.
> - Dokumentasi Apache HBase: Data Model.
