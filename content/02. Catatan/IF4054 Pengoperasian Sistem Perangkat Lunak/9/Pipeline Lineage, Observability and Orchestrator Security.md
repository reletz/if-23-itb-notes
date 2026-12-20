---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4054 Pengoperasian Sistem Perangkat Lunak]]

> [!cornell] Pipeline Lineage, Observability and Orchestrator Security
>
> > ## Questions/Cues
> >
> > - Pertanyaan apa yang dijawab oleh data lineage?
> > - Metadata operasional apa yang perlu dicatat setiap run?
> > - Sinyal apa yang menandakan pipeline sehat, selain server yang hidup?
> > - Mengapa orchestrator adalah target keamanan yang penting?
> >
> > ## Reference Points
> >
> > - IF4054 Pipelines & Orchestration (Slides 31-39)

> > ### Lineage: Dari Mana Ini Berasal?
> >
> > **Lineage** adalah jejak asal-usul data melewati setiap tahap. Ketika angka di dashboard salah, lineage memungkinkan kita berjalan mundur ke sumbernya, atau maju untuk mencari semua tabel terdampak.
> >
> > ```mermaid
> > flowchart LR
> >     K["Kafka topic"] --> R["Raw lake"] --> M["Masked events"] --> C["Curated table"] --> D["Dashboard"]
> > ```
> >
> > ### Metadata Operasional
> >
> > - **Run ID, logical date, dan versi kode**.
> > - Lokasi **input dan output** tiap task.
> > - **Row count** dan hasil validasi.
> > - Waktu mulai, durasi, dan state akhir.
> >
> > ### Amati Pipeline, Bukan Hanya Server
> >
> > | Sinyal | Pertanyaan yang dijawab |
> > |---|---|
> > | **Freshness** | Apakah data mutakhir? |
> > | **Volume** | Apakah jumlah baris tiba-tiba turun? |
> > | **Duration** | Apakah run makin lambat? |
> > | **Failure rate** | Apakah makin tidak andal? |
> >
> > ### Pola Pemulihan Otomatis
> >
> > Retry kegagalan transient tanpa campur tangan manusia, **karantina** data buruk dan lanjutkan data baik, jalankan ulang **hanya task yang gagal**, dan **eskalasi** ke manusia setelah batas tercapai.
> >
> > ### Amankan Orchestrator
> >
> > Orchestrator memegang kunci ke semua sistem yang disentuhnya.
> >
> > - Secret di **secrets backend**, bukan di kode DAG.
> > - **RBAC**: siapa boleh memicu, mengedit, dan melihat.
> > - Worker berjalan **non-root** dengan least privilege.
> > - **Audit trail** untuk manual run dan backfill.
> >
> > ### Studi Kasus: Kegagalan 02:00
> >
> > ```mermaid
> > flowchart LR
> >     A["01:00 Ingest"] --> B["02:00 Mask fails"] --> C["02:15 Alert sent"] --> D["08:30 Gap reported"] --> E["10:00 Backfill"]
> > ```
> >
> > Bahan diskusinya: siapa yang harus di-page dan kapan; mengapa retry tidak menolong (kemungkinan kegagalannya **data atau logic**, bukan transient); apakah backfill aman dan apa buktinya; dan tampilan lineage mana yang paling cepat menemukan tabel terdampak. Jeda dari alert 02:15 sampai laporan 08:30 menunjukkan bahwa alert **terkirim** belum berarti **ditindaklanjuti**.

> [!cornell] #### Summary
>
> **Lineage** menelusuri data dari Kafka hingga dashboard dan bergantung pada metadata operasional seperti run ID, versi kode, lokasi input/output, dan row count. Kesehatan pipeline diukur lewat **freshness, volume, duration, dan failure rate**, bukan sekadar server hidup. Orchestrator wajib diamankan dengan **secrets backend, RBAC, non-root worker, dan audit trail**.

> [!ad-libitum]- Additional Information
>
> #### OpenLineage
> **OpenLineage** adalah standar terbuka untuk memancarkan event lineage (job, run, dataset) dari Airflow, Spark, atau dbt. **Marquez** adalah implementasi referensi untuk menyimpan dan memvisualisasikannya.
>
> #### Proyek Eksplorasi Mandiri
> 1. Aktifkan integrasi OpenLineage pada Airflow lokal dan lihat grafnya di Marquez.
> 2. Tambahkan alert volume: gagal jika row count hari ini turun lebih dari 50% dari rata-rata seminggu.
>
> #### Bacaan Lanjutan
> - Dokumentasi proyek OpenLineage.
> - Barr Moses dkk. — *Data Quality Fundamentals*.
