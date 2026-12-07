---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5101 Manajemen Data]]

> [!cornell] Column Family dibandingkan Key-Value, Document, dan Relasional
>
> > ## Questions/Cues
> >
> > - Apa kesamaan column family dengan **namespace** key-value?
> > - Bagaimana kemiripannya dengan **document database**?
> > - Apa yang dimaksud tidak ada **typed column**?
> > - Mengapa **multirow transaction** dan **join** dihindari?
> >
> > ## Reference Points
> >
> > - IF5101 — Column Family Databases (Pages 14-21)
> > - Sullivan, D. — *NoSQL for Mere Mortals*, 2015, Chapter 9
>
> > ### vs Key-Value Database
> >
> > **Column family** analog dengan **namespace** pada key-value database: developer bebas menambahkan kolom dan nilai, sama seperti bebas menambahkan key dan value. Bedanya, nilai pada column family diindeks oleh **row identifier sekaligus column name** (dan time stamp), bukan oleh satu key saja.
> >
> > ### vs Document Database
> >
> > Document database memungkinkan query dan filter berdasarkan elemen dokumen, misalnya mengambil alamat pelanggan dengan sintaks MongoDB:
> >
> > ```javascript
> > db.customers.find({ "customer_id": 187693 }, { "address": 1 })
> > ```
> >
> > Column family database juga mendukung pemilihan **subset data dalam satu baris**. Cassandra memakai **CQL (Cassandra Query Language)** yang mirip SQL dengan pernyataan `SELECT`. Keduanya juga sama-sama **tidak mewajibkan semua kolom ada di semua baris**.
> >
> > ### vs Relational Database: Kesamaan
> >
> > - Sama-sama memakai **pengidentifikasi unik** baris (row key vs primary key) yang diindeks untuk pencarian cepat.
> > - Pada tingkat abstraksi tertentu sama-sama dapat dipandang menyimpan **data tabular**.
> >
> > Di balik itu, column family database memakai konsep **map** (dictionary/associative array). Column key memetakan nama kolom ke nilainya, dan column family adalah map yang menunjuk ke map kolom.
> >
> > ### vs Relational Database: Perbedaan
> >
> > | Aspek | Relational | Column family |
> > | --- | --- | --- |
> > | **Tipe kolom** | Bertipe, divalidasi database | Tidak ada *typed column* (menurut model BigTable/HBase): nilai adalah deretan byte yang ditafsirkan aplikasi |
> > | **Transaksi** | Multi-baris | Atomik hanya pada **satu baris**; tidak mendukung multirow transaction |
> > | **Join dan subquery** | Lazim dipakai | Diminimalkan lewat **denormalisasi** dan row identifier bersama |
> >
> > Tanpa tipe kolom, developer mendapat **fleksibilitas** menafsirkan byte dengan berbagai cara, tetapi sekaligus memikul **tanggung jawab validasi** data. Bila dua operasi atau lebih harus menjadi satu transaksi, usahakan mewujudkannya dalam **satu baris data**, walaupun model data harus diubah. Pertimbangan ini perlu masuk sejak merancang column family.

> [!cornell] #### Summary
>
> Column family mirip **namespace** key-value tetapi diindeks oleh row dan column name; mirip **document database** karena kolom boleh berbeda antarbaris dan dapat dipilih sebagian; serta mirip **relasional** pada row key dan tampilan tabular. Perbedaan utamanya dengan relasional: tidak ada **typed column** (model dasar), tidak ada **multirow transaction**, dan **join** digantikan **denormalisasi**.

> [!ad-libitum]- Additional Information
>
> #### Catatan tentang Cassandra Modern
>
> Slide menyebut tidak adanya typed column sebagai ciri umum, tetapi **Cassandra** modern memakai tipe data eksplisit di CQL (int, text, list, map, UDT). HBase tetap menyimpan byte mentah. Cassandra juga menyediakan *lightweight transaction* (`IF NOT EXISTS`) berbasis Paxos dan *logged batch* untuk atomisitas terbatas, bukan transaksi relasional penuh.
>
> #### Proyek Eksplorasi Mandiri
>
> 1. Modelkan data pelanggan yang sama pada key-value, document, column family, dan relasional.
> 2. Cari satu operasi yang butuh transaksi multi-baris lalu rancang ulang agar cukup satu baris.
>
> #### Bacaan Lanjutan
>
> - Apache Cassandra: CQL Data Types.
> - Kaitan: [[Istilah Pemodelan dan Arsitektur Key-Value Database]] dan [[Konsep Document, JSON, XML, dan Perbedaannya dengan Key-Value]].
