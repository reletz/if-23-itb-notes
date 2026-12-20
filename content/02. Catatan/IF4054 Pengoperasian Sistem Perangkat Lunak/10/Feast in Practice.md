---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4054 Pengoperasian Sistem Perangkat Lunak]]

> [!cornell] Feast in Practice
>
> > ## Questions/Cues
> >
> > - Apa itu Entity, Data Source, Feature View, dan Feature Service?
> > - Bagaimana struktur project dan konfigurasi Feast?
> > - Apa beda `get_historical_features` dan `get_online_features`?
> > - Jalur mana yang dipakai untuk training, real-time, backfill, dan batch?
> >
> > ## Reference Points
> >
> > - IF4054 Feature Stores & Data Versioning (Slides 36-46)

> > ### Feast
> >
> > **Feast** adalah feature store open-source, dibuat di Gojek (2019) dan kini proyek Linux Foundation, dengan filosofi dependensi minimal dan *bring your own storage*. **Local provider** memakai Parquet (offline) dan SQLite (online), sedangkan provider produksi (GCP, AWS, Azure) cukup diganti lewat konfigurasi.
> >
> > ### Konsep Inti
> >
> > - **Entity** — primary key fitur, mis. `student_id`.
> > - **Data Source** — tempat data mentah atau pra-agregasi, mis. `FileSource` ke Parquet di MinIO.
> > - **Feature View** — kelompok fitur bernama untuk satu entity: source, **TTL**, dan definisi fitur.
> > - **Feature Service** — bundel feature view untuk satu use case ML, mis. `at_risk_model_features`.
> >
> > ### Project dan Konfigurasi
> >
> > File utamanya `feature_store.yaml`, `entities.py`, `data_sources.py`, `feature_views.py`, dan `feature_services.py`.
> >
> > ```yaml
> > project: studentsafe
> > registry: data/registry.db
> > provider: local
> > online_store:
> >   type: sqlite
> >   path: data/online_store.db
> > offline_store:
> >   type: file
> > entity_key_serialization_version: 2
> > ```
> >
> > ```python
> > campus_activity = FeatureView(
> >     name="campus_activity",
> >     entities=["student_id"],
> >     ttl=timedelta(days=14),
> >     features=[
> >         Feature(name="tap_count_7d", dtype=ValueType.INT64),
> >         Feature(name="days_since_lms_login", dtype=ValueType.FLOAT),
> >         # ... fitur lain
> >     ],
> >     source=campus_source,
> > )
> > ```
> >
> > `feast apply` mendaftarkan entity, feature view, dan feature service ke registry.
> >
> > ### Training: Fitur Historis
> >
> > ```python
> > training_df = store.get_historical_features(
> >     entity_df=entity_df,   # student_id, event_timestamp, at_risk
> >     features=store.get_feature_service("at_risk_model_features"),
> > ).to_df()
> > ```
> >
> > `event_timestamp` di `entity_df` adalah acuan point-in-time join.
> >
> > ### Materialization dan Serving
> >
> > ```bash
> > feast materialize-incremental $(date -u +"%Y-%m-%dT%H:%M:%S")
> > ```
> >
> > ```python
> > store.get_online_features(
> >     features=["campus_activity:tap_count_7d",
> >               "campus_activity:days_since_lms_login"],
> >     entity_rows=[{"student_id": 42}],
> > ).to_dict()
> > ```
> >
> > ### Offline atau Online?
> >
> > | Skenario | Jalur |
> > |---|---|
> > | Melatih model baru dengan data 12 bulan | **Offline** |
> > | Mahasiswa tap gerbang, prediksi real-time | **Online** |
> > | Backfill fitur kohort Q3 2023 | **Offline** |
> > | Prediksi batch tiap Minggu malam | **Offline** (tidak butuh latensi rendah) |

> [!cornell] #### Summary
>
> **Feast** memodelkan fitur sebagai **Entity, Data Source, Feature View, dan Feature Service**, didaftarkan lewat `feast apply`. `get_historical_features` melayani training dan backfill dari offline store dengan point-in-time join, `materialize-incremental` mengisi online store, dan `get_online_features` melayani inference berlatensi rendah.

> [!ad-libitum]- Additional Information
>
> #### API Feast Versi Baru
> Contoh slide memakai gaya lama. Pada rilis Feast yang lebih baru, `Feature`/`ValueType` di feature view diganti `schema=[Field(name=..., dtype=Int64)]`, dan `entities` menerima objek `Entity` (dengan `join_keys`), bukan string. Cek versi yang terpasang sebelum menyalin kode.
>
> #### Proyek Eksplorasi Mandiri
> 1. Jalankan `feast init`, definisikan tiga feature view, lalu bandingkan hasil jalur historis dan online untuk entity yang sama.
>
> #### Bacaan Lanjutan
> - docs.feast.dev — *Quickstart* dan *Concepts*.
