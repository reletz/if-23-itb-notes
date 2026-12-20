---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4054 Pengoperasian Sistem Perangkat Lunak]]

> [!cornell] Feature Registry and Feature Pipelines
>
> > ## Questions/Cues
> >
> > - Fitur apa saja yang dimiliki StudentSafe?
> > - Pertanyaan apa yang dijawab feature registry?
> > - Bagaimana raw event berubah menjadi fitur yang disajikan?
> > - Mengapa DAG DataOps dan DAG feature store dipisah?
> >
> > ## Reference Points
> >
> > - IF4054 Feature Stores & Data Versioning (Slides 29-35)

> > ### Fitur StudentSafe
> >
> > | Fitur | Sumber | Window | Tipe |
> > |---|---|---|---|
> > | `tap_count_7d` | card_tap_events | 7 hari | INT64 |
> > | `avg_campus_hours_14d` | wifi_sessions | 14 hari | FLOAT |
> > | `days_since_lms_login` | lms_activity | — | FLOAT |
> > | `cafeteria_visits_7d` | card_tap_events | 7 hari | INT64 |
> > | `lms_submit_count_14d` | lms_activity | 14 hari | INT64 |
> >
> > ### Feature Registry
> >
> > **Registry** menjawab: fitur apa saja yang ada, bagaimana didefinisikan (source, window, entity), siapa pemiliknya, dan model mana yang memakainya. Di Feast registry berupa database SQLite (lokal) atau SQL (produksi) berisi metadata feature view. Registry adalah **single source of truth** untuk kontrak fitur.
> >
> > ### Dari Raw Event ke Fitur
> >
> > ```mermaid
> > flowchart LR
> >     R["Raw Parquet"] --> A["Airflow DAG"] --> G["Aggregated Parquet"] --> F["Feast FileSource"] --> V["Feature View"]
> >     V --> OFF["Offline Store"]
> >     V -->|"materialization"| ON["Online Store"]
> > ```
> >
> > Di hilirnya ada dua konsumen: **training job** (MLflow, Week 11) mengambil fitur historis, dan **inference API** (BentoML, Week 12) mengambil fitur real-time.
> >
> > ### Dua DAG, Satu Pipeline
> >
> > | | DataOps DAG (Week 9) | Feature Store DAG (Week 10) |
> > |---|---|---|
> > | Tujuan | Membersihkan dan mentransformasi raw event | Menghitung dan me-*materialize* fitur |
> > | Output | Parquet bersih di MinIO | Nilai di offline + online store |
> > | Tools | dbt, Great Expectations | `feast materialize-incremental` |
> > | Frekuensi | Harian, 02:00 UTC | Per jam (kebutuhan freshness) |
> > | Fokus | Validitas schema, masking PII | Point-in-time correctness |
> >
> > Airflow dan cluster-nya sama, tetapi pekerjaannya berbeda. Keduanya dirantai: DAG feature store memakai **sensor** untuk menunggu Parquet baru dari DAG DataOps, menghitung agregasi rolling window, lalu menjalankan materialization dari offline ke online store.

> [!cornell] #### Summary
>
> **Feature registry** mencatat definisi, pemilik, dan pemakai setiap fitur sehingga menjadi sumber kebenaran tunggal. Alurnya: raw Parquet → Airflow → Parquet teragregasi → **FileSource** → **FeatureView** → offline store, lalu **materialization** ke online store. DAG **DataOps** (harian, bersih dan mask) dipisah dari DAG **feature store** (per jam, hitung dan materialize) dan dirantai lewat sensor.

> [!ad-libitum]- Additional Information
>
> #### Freshness Fitur
> Materialization per jam berarti fitur online bisa tertinggal hingga sejam. Untuk fitur yang harus segar dalam hitungan detik, dipakai **streaming feature pipeline** (mis. Flink atau Kafka Streams) yang menulis langsung ke online store.
>
> #### Proyek Eksplorasi Mandiri
> 1. Buat DAG kedua di Airflow yang menunggu file dengan `FileSensor` atau Airflow Datasets, lalu menjalankan materialization.
>
> #### Bacaan Lanjutan
> - featurestore.org — perbandingan berbagai feature store.
