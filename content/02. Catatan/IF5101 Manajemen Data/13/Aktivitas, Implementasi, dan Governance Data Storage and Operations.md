---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5101 Manajemen Data]]

> [!cornell] Aktivitas, Implementasi, dan Governance Data Storage and Operations
>
> > ## Questions/Cues
> >
> > - Apa dua kelompok **aktivitas** utama?
> > - Apa **tools dan techniques**-nya?
> > - Risiko apa yang dinilai sebelum implementasi?
> > - **Metrics** apa yang dipakai untuk governance?
> >
> > ## Reference Points
> >
> > - IF5101 — Data Storage and Operations (Pages 38-47)
> > - DAMA-DMBOK 2nd Edition, 2017, Chapter 6
>
> > ### Aktivitas
> >
> > ```mermaid
> > flowchart TD
> >     A["Data Storage &amp; Operations"] --> T["Manage database technology"]
> >     A --> D["Manage databases"]
> >     T --> T1["Understand, evaluate,<br/>manage &amp; monitor"]
> >     D --> D1["Requirements, continuity,<br/>instances, performance,<br/>test data, migration"]
> > ```
> >
> > | Aktivitas | Rincian |
> > | --- | --- |
> > | **Understand requirements** | Kebutuhan storage, pola penggunaan, kebutuhan akses |
> > | **Plan for business continuity** | Membuat backup, memulihkan data |
> > | **Develop database instances** | Kelola lingkungan fisik dan kontrol akses, buat storage container, implementasi physical data model, muat data, kelola replikasi |
> > | **Manage performance** | Tetapkan service level, kelola ketersediaan dan eksekusi, pertahankan service level, pelihara environment alternatif |
> > | **Manage test data sets** | Pengujian efisien butuh data uji berkualitas yang dikelola |
> > | **Manage data migration** | Memindahkan data antar jenis storage, format, atau sistem dengan **perubahan sesedikit mungkin** |
> >
> > ### Tools dan Techniques
> >
> > - **Tools**: data modeling, database monitoring, database management, dan developer support tools.
> > - **Techniques**: **uji di environment lebih rendah** dulu, standar **penamaan fisik**, dan **gunakan script untuk semua perubahan**.
> >
> > ### Pedoman Implementasi
> >
> > **Readiness / risk assessment** berpusat pada:
> >
> > - **Data loss**: akibat kesalahan teknis, prosedural, atau niat jahat; perlu strategi mitigasi.
> > - **Technology readiness**: NoSQL, Big Data, triple store, dan FDMS butuh keterampilan yang belum dimiliki banyak organisasi.
> >
> > DBA perlu memahami kekhawatiran data owner dan consumer: **komunikasi proaktif**, bicara sesuai level dan istilah lawan bicara, **fokus pada bisnis**, **membantu** (selalu berkata "tidak" mendorong orang mengabaikan standar), dan **terus belajar** dari hambatan proyek.
> >
> > ### Governance: Metrics
> >
> > | Kategori | Contoh |
> > | --- | --- |
> > | **Data storage** | Jumlah database per tipe, statistik transaksi, storage terpakai, jumlah container, objek dalam blok/page committed dan uncommitted, data dalam antrean, pemakaian layanan storage, request, peningkatan kinerja aplikasi |
> > | **Performance** | Frekuensi dan jumlah transaksi, kinerja query, kinerja layanan API |
> > | **Operational** | Statistik waktu pengambilan data, ukuran backup, kualitas data, availability |
> > | **Service** | Jumlah isu diajukan, diselesaikan, dan dieskalasi per tipe; waktu penyelesaian |
> >
> > ### Asset Tracking dan Audit
> >
> > **Information asset tracking** memastikan kepatuhan lisensi dan regulasi, termasuk audit tahunan lisensi software, biaya dukungan, sewa server, dan biaya tetap lain. **Data audit** mengevaluasi dataset terhadap kriteria untuk menyelidiki kekhawatiran spesifik (apakah disimpan sesuai kontrak dan metodologi). **Data validation** menilai data tersimpan terhadap kriteria penerimaan untuk menentukan kualitas dan kelayakannya.

> [!cornell] #### Summary
>
> Aktivitasnya terbagi atas pengelolaan **teknologi database** dan **database** itu sendiri (requirements, continuity, instance, performance, test data, migration). Implementasi menimbang risiko **data loss** dan **kesiapan teknologi**, sementara governance memakai **metrics** storage, performance, operational, service, serta **asset tracking, audit, dan validasi**.

> [!ad-libitum]- Additional Information
>
> #### Script untuk Semua Perubahan
>
> Praktik modern: **database migration as code** dengan Flyway, Liquibase, atau Alembic, dijalankan lewat CI/CD sehingga setiap perubahan dapat ditinjau dan diulang.
>
> #### Observability
>
> Pantau *golden signals* database: latensi query, throughput, error, dan saturasi (koneksi, IOPS, disk), misalnya dengan `pg_stat_statements`, Prometheus, dan Grafana.
>
> #### Proyek Eksplorasi Mandiri
>
> 1. Buat dashboard berisi satu metric dari tiap kategori di atas.
>
> #### Bacaan Lanjutan
>
> - DAMA-DMBOK2, Chapter 6: Implementation Guidelines.
