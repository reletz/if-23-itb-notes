---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4054 Pengoperasian Sistem Perangkat Lunak]]

> [!cornell] Data Provenance, Lineage and the Static CSV Case
>
> > ## Questions/Cues
> >
> > - Apa itu data provenance?
> > - Apa beda lineage level dataset dan level kolom?
> > - Bagaimana menelusuri fitur yang salah sampai ke sumbernya?
> > - Masalah Week 5 apa yang diselesaikan arsitektur baru?
> >
> > ## Reference Points
> >
> > - IF4054 Feature Stores & Data Versioning (Slides 60-76)

> > ### Data Provenance
> >
> > **Provenance** adalah asal-usul dan riwayat data yang terdokumentasi: dari mana dataset training datang, transformasi apa yang diterapkan, siapa menyetujuinya, dan kapan tiap versi dibuat. Dengan provenance ada jejak audit penuh: **raw event → feature → training data → model**.
> >
> > | Dataset-level lineage | Column-level lineage |
> > |---|---|
> > | Dataset mana menghasilkan output mana | Kolom sumber mana menghasilkan kolom turunan mana |
> > | `card_taps.parquet` → `campus_activity.parquet` | `card_taps.card_type` → `cafeteria_visits_7d` |
> > | DVC lewat `deps`/`outs` di `dvc.yaml` | dbt lewat `ref()` dan dokumentasi kolom |
> >
> > Lineage bisa diperiksa lewat **Feast registry** (`store.get_feature_view(...)` menampilkan source, TTL, dan fitur) dan **`dvc dag`** (menampilkan graf dari raw data sampai `models/v1/`).
> >
> > ### Menelusuri Fitur yang Salah
> >
> > ```mermaid
> > flowchart TD
> >     A["Model: at_risk = False untuk student 42<br/>(seharusnya True)"] --> B["cafeteria_visits_7d = 8<br/>(seharusnya 1)"]
> >     B --> C["Feast registry: source campus_activity.parquet"]
> >     C --> D["DVC pointer: versi data v2"]
> >     D --> E["DVC pipeline: agregasi dari card_taps.parquet v3"]
> >     E --> F["Bug: filter tap menyertakan 'gate' DAN 'cafeteria'"]
> > ```
> >
> > ### Sebelum dan Sesudah
> >
> > **Week 5**: query manual → `labels_with_features.csv` statis → training sklearn lokal → `model.pkl` disalin manual → Flask API.
> >
> > **Week 10**: Airflow DAG → `campus_activity.parquet` (dilacak DVC di MinIO) → Feast FileSource → offline store (training) dan online store (inference).
> >
> > | Masalah Week 5 | Solusi | Tool |
> > |---|---|---|
> > | Training–serving skew | Definisi feature view bersama | Feast |
> > | Tanpa point-in-time correctness | Historical join ber-timestamp | Feast |
> > | Reuse fitur gagal | Registry + view bersama | Feast |
> > | Dataset tanpa versi | Tracking content-addressed | DVC |
> > | Tanpa provenance | DAG pipeline + registry | DVC + Feast |
> > | CSV statis | Materialization terjadwal | Airflow + Feast |
> >
> > ### Kunci Production ML
> >
> > Production ML bukan soal algoritma yang lebih canggih, melainkan **reliability** (fitur tiba tepat waktu), **reproducibility**, **consistency** (komputasi training dan serving sama), dan **auditability** (tiap prediksi bisa ditelusuri ke datanya).

> [!cornell] #### Summary
>
> **Provenance** memberi jejak audit dari raw event sampai model, pada level **dataset** (DVC) maupun **kolom** (dbt). Penelusuran prediksi yang salah berjalan mundur lewat **Feast registry**, pointer **DVC**, dan DAG pipeline. Gabungan **Feast + DVC + Airflow** menggantikan CSV statis Week 5 dan memberi reliability, reproducibility, consistency, dan auditability.

> [!ad-libitum]- Additional Information
>
> #### Milestone dan Tantangan
> Milestone pekan ini: minimal tiga feature view, `feast apply` dan `get_historical_features`, Parquet fitur dilacak DVC ke MinIO, serta `dvc.yaml` untuk agregasi. Tantangannya: mendeteksi **leakage** pada 500 record berlabel yang dibangun dengan `pd.merge` naif, lalu membandingkan akurasinya dengan versi point-in-time.
>
> #### Proyek Eksplorasi Mandiri
> 1. Kerjakan tantangan leakage dan laporkan selisih akurasinya.
>
> #### Bacaan Lanjutan
> - *Reliable Machine Learning* (O'Reilly), bab data management.
> - Sculley dkk. (2015) — *Hidden Technical Debt in Machine Learning Systems*.
