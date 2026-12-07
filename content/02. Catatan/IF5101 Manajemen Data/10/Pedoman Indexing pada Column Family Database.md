---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5101 Manajemen Data]]

> [!cornell] Pedoman Indexing pada Column Family Database
>
> > ## Questions/Cues
> >
> > - Apa beda **primary** dan **secondary index**?
> > - Kapan memakai secondary index **otomatis**?
> > - Kolom seperti apa yang buruk untuk diindeks?
> > - Bagaimana membuat **tabel sebagai indeks**?
> > - Kapan indeks sebaiknya diperbarui?
> >
> > ## Reference Points
> >
> > - IF5101 — Column Family Databases (Pages 47-56)
> > - Sullivan, D. — *NoSQL for Mere Mortals*, 2015, Chapter 10
>
> > ### Dua Jenis Indeks
> >
> > Indeks mempercepat pencarian, termasuk mencari baris yang memuat nilai kolom tertentu.
> >
> > - **Primary index**: pada **row key**, dipelihara otomatis oleh sistem.
> > - **Secondary index**: pada satu atau lebih **nilai kolom**.
> >
> > ### Secondary Index yang Dikelola Sistem
> >
> > Bila sistem menyediakannya, gunakan, karena **lebih sedikit kode** untuk dipelihara dan kode aplikasi tidak perlu diubah agar memanfaatkannya.
> >
> > ```sql
> > CREATE INDEX state ON customers(state);
> > ```
> >
> > Cassandra membuat dan mengelola seluruh struktur data indeks serta menentukan pemakaiannya.
> >
> > **Hindari** indeks otomatis bila:
> >
> > - Nilai unik kolom **sangat sedikit** (misal status ya/tidak).
> > - Nilai unik kolom **sangat banyak** (misal email).
> > - Kolom **jarang terisi** (*sparse*).
> >
> > ### Mengelola Indeks Sendiri dengan Tabel
> >
> > Gunakan bila sistem tidak mendukung secondary index otomatis atau kolom yang ingin diindeks punya sangat banyak nilai berbeda. Indeks buatan aplikasi memakai struktur tabel, column family, dan kolom yang sama dengan data biasa: buat **tabel khusus** untuk jalur akses yang diinginkan.
> >
> > Contoh: untuk mencari semua pelanggan yang membeli suatu produk, buat tabel `Cust_by_Prod` dengan **ID produk sebagai row key** dan **ID pelanggan sebagai nama kolom**; nilai kolom menyimpan info tambahan seperti nama. Arah sebaliknya memakai `Prod_by_Cust`.
> >
> > | Cust_by_Prod (row key) | 123 | 287 | 1987 |
> > | --- | --- | --- | --- |
> > | 38383 | Smith | | Badal |
> > | 48282 | Smith | Jones | |
> >
> > ### Waktu Pembaruan Indeks
> >
> > Tabel indeks membutuhkan storage tambahan (sama halnya dengan indeks yang dikelola sistem) dan **aplikasi bertanggung jawab memeliharanya**.
> >
> > | Strategi | Kelebihan | Kekurangan |
> > | --- | --- | --- |
> > | **Update saat tabel dasar berubah** | Indeks selalu sinkron | Waktu tulis lebih lama |
> > | **Batch job berkala** | Tulis tetap cepat | Ada periode tidak sinkron, yang kadang dapat diterima |
> >
> > ```mermaid
> > flowchart LR
> >     W["Write"] --> T["Tabel dasar"]
> >     W -- "sinkron" --> I["Tabel indeks"]
> >     T -. "batch berkala" .-> I
> > ```

> [!cornell] #### Summary
>
> **Primary index** pada row key otomatis; **secondary index** pada nilai kolom sebaiknya diserahkan ke sistem, kecuali nilai unik terlalu sedikit, terlalu banyak, atau kolom **sparse**. Alternatifnya, aplikasi membuat **tabel sebagai indeks**, dengan pilihan pembaruan **sinkron** (konsisten, tulis lambat) atau **batch** (cepat, sementara tidak sinkron).

> [!ad-libitum]- Additional Information
>
> #### Mengapa Kardinalitas Ekstrem Buruk
>
> Secondary index Cassandra bersifat **lokal per node**. Query tanpa partition key harus bertanya ke banyak node. Kardinalitas rendah menghasilkan daftar entri raksasa, sedangkan kardinalitas tinggi membuat banyak node diperiksa demi sedikit baris. Cassandra 5.0 memperkenalkan **Storage-Attached Index (SAI)** yang memperbaiki sebagian keterbatasan ini.
>
> #### Proyek Eksplorasi Mandiri
>
> 1. Buat tabel `orders_by_customer` dan jaga konsistensinya dengan `BEGIN BATCH`.
> 2. Bandingkan latensi tulis dengan dan tanpa tabel indeks.
>
> #### Bacaan Lanjutan
>
> - Apache Cassandra: Indexing Concepts dan Materialized Views.
