---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5101 Manajemen Data]]

> [!cornell] Komponen Dasar dan Arsitektur Column Family Database
>
> > ## Questions/Cues
> >
> > - Apa itu **keyspace, row key, column, column family**?
> > - Apa tiga bagian sebuah **column**?
> > - Apa beda column family dengan tabel relasional?
> > - Bagaimana arsitektur **HBase** dan **Cassandra** berbeda?
> >
> > ## Reference Points
> >
> > - IF5101 — Column Family Databases (Pages 22-34)
> > - Sullivan, D. — *NoSQL for Mere Mortals*, 2015, Chapter 9-10
>
> > ### Empat Komponen Dasar
> >
> > ```mermaid
> > flowchart TD
> >     K["Keyspace"] --> CF1["Column family"]
> >     K --> CF2["Column family"]
> >     CF1 --> RK["Row (row key)"]
> >     RK --> C["Column: name + timestamp + value"]
> > ```
> >
> > - **Keyspace**: struktur tingkat teratas yang menampung column family, row key, dan struktur terkait. Analog dengan **schema** relasional, biasanya satu keyspace per aplikasi.
> > - **Row key**: pengidentifikasi unik baris, serupa primary key. Nilai sepenuhnya ditentukan oleh row key, nama column family, nama kolom, dan versi (timestamp). Row key juga dipakai untuk **partisi dan pengurutan**: HBase menyimpan baris dalam urutan leksikografis row key, sedangkan Cassandra mengikuti objek **partitioner** (default acak, dapat juga order-preserving).
> > - **Column**: struktur untuk menyimpan satu nilai, terdiri atas **nama kolom**, **timestamp/versi**, dan **nilai**. Nama berfungsi seperti key pada pasangan key-value. Pembaruan menyisipkan nilai baru dengan timestamp baru.
> > - **Column family**: kumpulan kolom berkaitan yang sering dipakai bersama, misalnya street, city, state, dan zip code.
> >
> > HBase merepresentasikan nilai sebagai **string byte** (hemat overhead validasi), sedangkan Cassandra menetapkan **tipe data** mulai integer, string, list, hingga map. Nilai dapat berupa integer tunggal sampai dokumen XML kompleks. Column family didefinisikan saat database dibuat, tetapi kolomnya dapat ditambah kapan saja.
> >
> > ### Column Family vs Tabel Relasional
> >
> > Keduanya menyimpan banyak baris dan kolom, tetapi:
> >
> > - Data tabel relasional tidak harus terurut, data column family **terurut**.
> > - Baris relasional tidak berversi, baris column family **berversi**.
> > - Kolom relasional tidak sedinamis kolom column family, yang boleh **berbeda tiap baris**.
> >
> > ### Komponen Pendukung
> >
> > Di bawah struktur tersebut terdapat komponen internal dan parameter konfigurasi yang penting dipahami (tidak dibahas lebih lanjut di kuliah): **cluster, partition, commit log, bloom filter, replication count, consistency level**.
> >
> > ### Arsitektur
> >
> > Database terdistribusi umumnya memakai arsitektur **multiple node type** atau **peer-to-peer**.
> >
> > **HBase (beragam jenis node)** berjalan di atas **HDFS** yang berarsitektur master-slave (*name node* dan *data node*):
> >
> > - **Zookeeper**: mengoordinasi antar-node; slide menandainya sebagai potensi *single point of failure*.
> > - **RegionServer**: mengelola **Region**, unit penyimpanan data tabel HBase.
> > - **Master Server**: mengawasi RegionServer.
> >
> > **Cassandra (peer-to-peer)**: semua node menjalankan perangkat lunak yang sama walau fungsinya dapat berbeda, sehingga **tidak ada node yang menjadi single point of failure**. Semua server bertanggung jawab berbagi informasi status server, memastikan node memiliki versi data terbaru, dan memastikan data tulis tetap disimpan ketika server tujuan tidak tersedia.
> >
> > ```mermaid
> > flowchart LR
> >     subgraph H["HBase"]
> >         M["Master"] --> RS["RegionServers"]
> >         Z["Zookeeper"] --- RS
> >         RS --> D["HDFS: Name + Data Nodes"]
> >     end
> >     subgraph C["Cassandra ring"]
> >         N1["Node 1"] <--> N2["Node 2"]
> >         N2 <--> N3["Node 3"]
> >         N3 <--> N1
> >     end
> > ```

> [!cornell] #### Summary
>
> Komponen dasarnya adalah **keyspace** (setara schema), **row key** (identitas, partisi, dan urutan), **column** (nama, timestamp, nilai), dan **column family** (kelompok kolom terkait). **HBase** memakai banyak jenis node (Master, RegionServer, Zookeeper di atas HDFS), sedangkan **Cassandra** memakai model **peer-to-peer** tanpa single point of failure.

> [!ad-libitum]- Additional Information
>
> #### Istilah Internal
>
> - **Commit log**: catatan tulis sekuensial untuk pemulihan.
> - **Bloom filter**: struktur probabilistik yang menjawab "pasti tidak ada" atau "mungkin ada" sehingga pembacaan disk tak perlu berkurang.
> - **Hinted handoff**: node lain menyimpan sementara tulisan untuk node yang mati.
> - **Gossip protocol**: cara node Cassandra bertukar status.
>
> #### Catatan Akurasi
>
> Dalam produksi, ZooKeeper dijalankan sebagai **ensemble** (3 atau 5 node) agar bukan titik gagal tunggal. Default partitioner Cassandra saat ini adalah **Murmur3Partitioner**.
>
> #### Proyek Eksplorasi Mandiri
>
> 1. Jalankan 3 node Cassandra dengan Docker, matikan satu, lalu amati `nodetool status`.
> 2. Implementasikan bloom filter sederhana dan ukur false positive rate.
>
> #### Bacaan Lanjutan
>
> - Apache Cassandra: Architecture Overview.
> - Apache HBase Reference Guide: Architecture.
