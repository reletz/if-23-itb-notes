---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5101 Manajemen Data]]

> [!cornell] Kapan Memakai Column Family dan Studi Kasus Analisis Pelanggan
>
> > ## Questions/Cues
> >
> > - Kapan column family database **tepat** dipakai?
> > - Kapan sebaiknya memilih jenis database lain?
> > - Bagaimana kebutuhan analis diterjemahkan menjadi tabel?
> > - Tabel indeks apa yang dibutuhkan?
> >
> > ## Reference Points
> >
> > - IF5101 — Column Family Databases (Pages 67-74)
> > - Sullivan, D. — *NoSQL for Mere Mortals*, 2015, Chapter 9-10
>
> > ### Kapan Dipakai
> >
> > Cocok untuk deployment berskala besar yang membutuhkan **kinerja tulis tinggi**, **banyak server**, atau **ketersediaan multi-data center**.
> >
> > - **Operasi tulis intensif**, misalnya media sosial. Arsitektur peer-to-peer Cassandra dengan **hinted handoff** membuat database selalu dapat menerima tulis selama minimal satu node berfungsi dan terjangkau.
> > - Bila aplikasi tulis intensif juga butuh **transaksi**, column family mungkin bukan pilihan terbaik. Pertimbangkan pendekatan **hybrid** dengan database ber-ACID (relasional, atau key-value seperti FoundationDB).
> > - Butuh **banyak server** untuk beban yang diperkirakan. Bila satu atau beberapa server cukup, key-value, document, atau relasional bisa lebih baik.
> > - Butuh **ketersediaan berkelanjutan** meski satu data center padam: pertimbangkan Cassandra yang mendukung replikasi multi-data center.
> > - Bila alasannya hanya **fleksibilitas model data**, evaluasi juga key-value dan document database.
> >
> > ```mermaid
> > flowchart TD
> >     A{"Tulis intensif, banyak server,<br/>atau multi-DC?"} -- "tidak" --> B["Key-value / document / relasional"]
> >     A -- "ya" --> C{"Butuh transaksi?"}
> >     C -- "tidak" --> D["Column family"]
> >     C -- "ya" --> E["Hybrid dengan database ACID"]
> > ```
> >
> > ### Studi Kasus: Kebutuhan
> >
> > Analis perusahaan ekspedisi **TGTS** ingin memahami perubahan pola pengiriman pelanggan. Data yang diminta: seluruh order pengiriman sejak perusahaan berdiri, seluruh detail pelanggan, artikel berita dan newsletter industri pelanggan, serta data historis industri pelayaran termasuk database finansial.
> >
> > Fase pertama memakai statistik dan machine learning (apakah ada **klaster** pelanggan atau order serupa? bagaimana nilai rata-rata order bervariasi menurut pelanggan dan waktu?), ditambah laporan:
> >
> > - Order apa saja milik pelanggan tertentu?
> > - Item apa saja dikirim pada order tertentu?
> > - Berapa kapal memakai rute tertentu pada periode tertentu?
> > - Berapa pengiriman pelanggan di industri tertentu pada periode tertentu?
> >
> > ### Studi Kasus: Rancangan
> >
> > Karena **volume dan variasi** data masuk kategori Big Data, tim memilih column family database.
> >
> > | Tabel | Isi |
> > | --- | --- |
> > | **Customers** | Satu column family: nama perusahaan, alamat, kontak, industri, kategori pasar |
> > | **Orders** | Detail item: nama, deskripsi, berat |
> > | **Ships** | Kapasitas, usia, riwayat pemeliharaan kapal |
> > | **Routes** | Deskripsi dan detail geografis rute |
> >
> > **Tabel sebagai indeks**: *orders by customer*, *shipped items by order*, dan *ships by route*. Karena sebagian query menyebut rentang waktu, dibuat juga **indeks yang dikelola database** pada kolom tanggal.

> [!cornell] #### Summary
>
> Pilih column family untuk **tulis intensif**, **skala banyak server**, dan **multi-data center**; hindari bila beban kecil atau butuh **transaksi** tanpa pendekatan hybrid. Pada studi kasus TGTS, data besar dan beragam dipetakan ke tabel **Customers, Orders, Ships, Routes**, ditambah tabel indeks sesuai query dan indeks terkelola untuk kolom tanggal.

> [!ad-libitum]- Additional Information
>
> #### Analitik di Atas Column Family
>
> Column family database unggul untuk akses berbasis key, bukan agregasi bebas. Untuk clustering dan statistik, data biasanya diproses dengan **Apache Spark** melalui konektor Cassandra atau HBase, atau diekspor ke data lakehouse.
>
> #### Proyek Eksplorasi Mandiri
>
> 1. Rancang row key untuk *ships by route* yang mendukung filter periode waktu.
> 2. Tentukan data mana pada kasus TGTS yang lebih cocok di document store atau object storage.
>
> #### Bacaan Lanjutan
>
> - Kaitan: [[Kriteria Memilih Jenis Database NoSQL]].
