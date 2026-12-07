---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5101 Manajemen Data]]

> [!cornell] Polyglot Persistence dan NewSQL Databases
>
> > ## Questions/Cues
> >
> > - Mengapa relasional dan NoSQL **saling melengkapi**?
> > - Adakah database terbaik?
> > - Apa itu **NewSQL**?
> > - Apa tiga **kategori** NewSQL?
> >
> > ## Reference Points
> >
> > - IF5101 — Choosing A Database For Your Application (Pages 16-22)
> > - Pavlo, A. & Aslett, M. — *What's Really New with NewSQL?*, SIGMOD Record 45(2), 2016
>
> > ### Dipakai Bersama
> >
> > Relasional dan NoSQL **komplementer**. Relasional punya banyak fitur pelindung integritas yang mengurangi anomali, dengan **overhead operasional**. Bila kinerja lebih penting daripada konsistensi segera atau ACID, NoSQL bisa lebih baik. Memilih database berarti **memilih alat yang tepat**: makin beragam pekerjaan, makin beragam perkakas.
> >
> > Infrastruktur data modern menangani lebih banyak jenis aplikasi dan data: data bisnis seperti era 1970-an dan data baru seperti media sosial serta preferensi pelanggan. Relasional tetap menopang transaction processing dan business intelligence, sementara organisasi beradaptasi dengan teknologi baru. Seperti halnya bahasa pemrograman, **tidak ada DBMS terbaik**.
> >
> > ```mermaid
> > flowchart LR
> >     APP["Aplikasi"] --> R["RDBMS: transaksi"]
> >     APP --> K["Key-value: cache &amp; sesi"]
> >     APP --> D["Document: katalog"]
> >     APP --> G["Graph: rekomendasi"]
> > ```
> >
> > ### NewSQL
> >
> > **NewSQL** berupaya menggabungkan skalabilitas gaya NoSQL dengan model relasional dan ACID. Kategorisasi menurut Pavlo dan Aslett:
> >
> > | Kategori | Ciri | Contoh |
> > | --- | --- | --- |
> > | **Arsitektur baru** | Dibangun dari nol, terdistribusi, *shared-nothing*, dengan concurrency control multi-node, fault tolerance lewat replikasi, flow control, dan distributed query processing | Clustrix, CockroachDB, Google Spanner, H-Store, HyPer, MemSQL, NuoDB, SAP HANA, VoltDB |
> > | **Middleware** | Menerapkan ulang infrastruktur sharding buatan perusahaan era 2000-an: database dipecah ke shard pada klaster DBMS single-node | AgilData Scalable Cluster, MariaDB MaxScale, ScaleArc, ScaleBase |
> > | **Database-as-a-Service** | Dari penyedia cloud dengan arsitektur baru; penyedia mengurus konfigurasi fisik, tuning, replikasi, backup | Amazon Aurora, ClearDB |
> >
> > ### Penutup
> >
> > Slide menutup dengan bagan keputusan jenaka (HBase bila Anda Google, Neo4j bila punya social graph, RDBMS bila tidak butuh webscale), ilustrasi "evolusi" model data dari key-value, ordered key-value, BigTable, document, graph, hingga SQL, serta kartun *How to write a CV* dari Geek & Poke. Pesannya: **jangan memilih database hanya karena tren**.

> [!cornell] #### Summary
>
> Tidak ada satu database terbaik: relasional dan NoSQL **saling melengkapi** (**polyglot persistence**). **NewSQL** mengejar skala horizontal dengan tetap relasional dan ACID, terbagi atas **arsitektur baru**, **middleware sharding**, dan **DBaaS**.

> [!ad-libitum]- Additional Information
>
> #### Biaya Polyglot
>
> Setiap database tambahan berarti pipeline sinkronisasi, keahlian operasional, backup, dan keamanan tambahan. Mulailah dari satu database serbaguna dan tambah hanya bila ada kebutuhan terukur. Sinkronisasi antar-store lazim memakai **CDC** atau **transactional outbox**.
>
> #### Perkembangan
>
> Istilah yang kini lebih sering dipakai adalah **Distributed SQL** (CockroachDB, YugabyteDB, TiDB, Spanner).
>
> #### Proyek Eksplorasi Mandiri
>
> 1. Jalankan CockroachDB 3 node, matikan satu node saat transaksi berjalan, dan amati perilakunya.
>
> #### Bacaan Lanjutan
>
> - Fowler, M. *PolyglotPersistence*.
> - Pavlo & Aslett (2016): https://db.cs.cmu.edu/papers/2016/pavlo-newsql-sigmodrec2016.pdf
