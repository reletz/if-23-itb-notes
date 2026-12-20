---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4054 Pengoperasian Sistem Perangkat Lunak]]

> [!cornell] Feature Store Concepts - Online and Offline Store
>
> > ## Questions/Cues
> >
> > - Apa beda data, event, feature, request, dan response?
> > - Apa yang dilakukan dan tidak dilakukan feature store?
> > - Mengapa ada dua store, online dan offline?
> > - Bagaimana point-in-time join bekerja?
> >
> > ## Reference Points
> >
> > - IF4054 Feature Stores & Data Versioning (Slides 20-28)

> > ### Lima Istilah
> >
> > | Konsep | Apa itu | Contoh StudentSafe |
> > |---|---|---|
> > | **Data** | Record atau nilai mentah, di data lake / DB | Baris log tap kartu di MinIO |
> > | **Event** | Kejadian ber-timestamp, di stream | `student_id=1042` tap gerbang B3 jam 08:14 |
> > | **Feature** | Sinyal turunan siap-ML, di feature store | `tap_count_7d = 3` |
> > | **Request** | Query nilai fitur dari kode model | `get_online_features(student_id=1042)` |
> > | **Response** | Nilai fitur yang dikembalikan | `{"tap_count_7d": 3, "wifi_hours_7d": 1.2}` |
> >
> > ### Feature Store
> >
> > **Feature store** adalah sistem data yang menyimpan **fitur hasil hitungan** (bukan event mentah), menyajikannya secara **konsisten** untuk training dan inference, mendaftarkan definisi serta metadata secara terpusat, dan menegakkan **point-in-time correctness**. Ia **bukan** pengganti data warehouse atau data lake, bukan model registry, dan bukan platform streaming.
> >
> > ```mermaid
> > flowchart TD
> >     subgraph D["DataOps (Week 6-9)"]
> >         K["Kafka"] --> A["Airflow"] --> P["Parquet di MinIO"]
> >     end
> >     R["Feature Registry"] --> FP["Feature Pipeline"]
> >     P --> FP
> >     FP --> OFF["Offline Store"] --> T["Model Training"]
> >     FP --> ON["Online Store"] --> S["Model Serving API"]
> > ```
> >
> > ### Online vs Offline Store
> >
> > | | Offline Store | Online Store |
> > |---|---|---|
> > | Isi | Riwayat fitur sepanjang waktu | Nilai **terbaru** per entity |
> > | Dipakai untuk | Membuat dataset training | Inference real-time |
> > | Profil | Latensi tinggi, throughput tinggi | Latensi rendah (<10 ms) |
> > | Backend | Parquet, S3, BigQuery, Hive | Redis, DynamoDB, SQLite |
> > | Operasi kunci | **Point-in-time join** | Lookup by entity key |
> >
> > Jalur offline: trainer memanggil `get_historical_features(entity_df, features)`, store memindai tabel fitur, melakukan join *as-of* pada tiap timestamp label, lalu mengembalikan DataFrame tanpa kebocoran. Jalur online: inference API memanggil `get_online_features(...)`, lalu meneruskan hasilnya ke `predict()`.
> >
> > ### Point-in-Time Correctness
> >
> > Untuk `student_id = 42`:
> >
> > | Tanggal | Kejadian |
> > |---|---|
> > | 1 Jan | `tap_count_7d = 12` |
> > | 8 Jan | `tap_count_7d = 7` |
> > | **15 Jan** | Label dicatat: `at_risk = True` |
> > | 22 Jan | `tap_count_7d = 2` |
> > | 29 Jan | `tap_count_7d = 0` |
> >
> > Baris training untuk label 15 Januari harus memakai nilai **terakhir yang diketahui pada atau sebelum** tanggal itu, yaitu **7**. Memakai 0 (nilai hari ini) berarti membocorkan masa depan: angka itu muncul justru karena mahasiswanya sudah menghilang.

> [!cornell] #### Summary
>
> **Feature store** menyimpan fitur jadi, mendaftarkan definisinya, dan menyajikannya konsisten lewat dua jalur: **offline store** (riwayat, untuk training, dengan **point-in-time join**) dan **online store** (nilai terbaru, latensi <10 ms, untuk inference). Point-in-time correctness berarti setiap label hanya boleh melihat nilai fitur yang sudah ada **pada saat itu**.

> [!ad-libitum]- Additional Information
>
> #### As-of Join di Pandas
> Ide point-in-time join dapat ditiru dengan `pd.merge_asof(labels, features, on="event_timestamp", by="student_id", direction="backward")`. Parameter `tolerance` berperan mirip **TTL**: nilai yang terlalu basi dianggap tidak ada.
>
> #### Proyek Eksplorasi Mandiri
> 1. Reproduksi tabel timeline di atas, lalu bandingkan hasil `merge` biasa dengan `merge_asof`.
>
> #### Bacaan Lanjutan
> - Dokumentasi Feast — *Point-in-time joins*.
> - Uber Engineering — tulisan tentang *Michelangelo* dan feature store.
