---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5101 Manajemen Data]]

> [!cornell] Perbandingan RDBMS dan NoSQL DBMS
>
> > ## Questions/Cues
> >
> > - Apa saja **pilihan utama DBMS**?
> > - Apa beda RDBMS dan NoSQL pada **skema, relasi, transaksi**?
> > - Bagaimana keduanya **berskala** dan mempartisi data?
> > - Apa yang dikorbankan demi **kinerja**?
> >
> > ## Reference Points
> >
> > - IF5101 — Choosing A Database For Your Application (Pages 1-8)
> > - Sullivan, D. — *NoSQL for Mere Mortals*, 2015, Chapter 15
>
> > ### Pilihan Utama
> >
> > - **Relasional**: PostgreSQL, MySQL, Microsoft SQL Server.
> > - **Key-value**: Redis, Riak, Oracle BerkeleyDB.
> > - **Document**: MongoDB, CouchDB, Couchbase.
> > - **Column family**: Cassandra, HBase.
> > - **Graph**: Neo4j.
> >
> > ### Perbandingan
> >
> > | Aspek | NoSQL | RDBMS |
> > | --- | --- | --- |
> > | **Pemodelan data** | Beragam sesuai jenis; cocok semi-terstruktur dan tak terstruktur | Tabel baris-kolom; cocok data terstruktur |
> > | **Skema** | Fleksibel, mudah diubah | Tetap; sulit diubah setelah data tersimpan |
> > | **Bahasa query** | Beragam (MQL, Cypher) | SQL |
> > | **Relasi** | Nested, eksplisit, atau implisit | Foreign key dan join |
> > | **Transaksi** | ACID atau BASE | ACID |
> > | **Konsistensi** | Umumnya eventual | Tinggi |
> > | **Kinerja** | Real-time, big data analytics, lingkungan terdistribusi | Beban baca berat dan transaksi |
> > | **Skalabilitas** | Vertikal dan horizontal | Terutama vertikal; horizontal terbatas |
> > | **Komputasi terdistribusi** | Salah satu alasan lahirnya: sharding, replikasi, clustering | Bisa lewat clustering dan replikasi, kurang fleksibel |
> > | **Fault tolerance** | Bawaan lewat replikasi data | Replikasi, backup, recovery; DR mungkin perlu upaya tambahan |
> > | **Partisi** | Sharding dan replikasi | Table partitioning dan partition pruning |
> > | **Pemetaan objek** | JSON, wide-column, key-value; abstraksi lewat **ODM** | Mengandalkan pemetaan data-ke-objek agar kolom selaras dengan kode OOP |
> >
> > ### Mempertimbangkan Relasional
> >
> > Desain relasional digerakkan oleh **struktur dan relasi entitas**. Model relasional lahir karena alasan pragmatis: **anomali data** dan sulitnya memakai ulang database untuk aplikasi baru. Fitur pentingnya **immediate consistency** dan **transaksi ACID**.
> >
> > ### Mempertimbangkan NoSQL
> >
> > Entitas dan relasi tetap dimodelkan, tetapi **kinerja lebih diutamakan**. NoSQL juga lahir karena alasan pragmatis: ketidakmampuan berskala menghadapi volume baca-tulis yang membesar. Sebagai ganti kinerja, Anda **mungkin** kehilangan immediate consistency dan ACID, meski tidak selalu.
> >
> > ```mermaid
> > flowchart LR
> >     R["Relasional<br/>struktur entitas dulu"] --> RF["Konsistensi segera, ACID"]
> >     N["NoSQL<br/>kinerja dulu"] --> NF["Skala baca-tulis"]
> > ```

> [!cornell] #### Summary
>
> **RDBMS** menawarkan skema tetap, SQL, join, **ACID**, dan konsistensi kuat dengan skala terutama vertikal. **NoSQL** menawarkan skema fleksibel, relasi nested atau implisit, **sharding dan replikasi** untuk skala horizontal, dengan konsistensi yang umumnya **eventual**. Keduanya lahir dari kebutuhan pragmatis yang berbeda.

> [!ad-libitum]- Additional Information
>
> #### Garis yang Mengabur
>
> PostgreSQL mendukung **JSONB**, MongoDB mendukung **transaksi multi-dokumen** sejak versi 4.0, dan RDBMS dapat di-shard lewat ekstensi seperti **Citus** atau **Vitess**. Bandingkan fitur produk, bukan hanya kategorinya.
>
> #### Proyek Eksplorasi Mandiri
>
> 1. Pilih satu aplikasi (e-commerce) dan nilai tiap aspek tabel di atas untuk modul katalog dan pembayaran.
>
> #### Bacaan Lanjutan
>
> - Kleppmann, M. *Designing Data-Intensive Applications*, Chapter 2.
> - Kaitan: [[Keterbatasan Database Relasional dan Lahirnya NoSQL]].
