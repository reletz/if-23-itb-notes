---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4054 Pengoperasian Sistem Perangkat Lunak]]

> [!cornell] Reproducible Training Pipelines and Data Contracts
>
> > ## Questions/Cues
> >
> > - Apa itu training pipeline?
> > - Apa input, output, dan aksi gagal tiap komponennya?
> > - Bagaimana environment dikunci?
> > - Mengapa perlu data contract di batas tiap langkah?
> >
> > ## Reference Points
> >
> > - IF4054 MLOps Core (Slides 17-24)

> > ### Training Pipeline
> >
> > **Training pipeline** adalah DAG yang **versioned, otomatis, dan executable**: menerima data dan konfigurasi sebagai input bertipe, menghasilkan model dan laporan evaluasi, **deterministik** untuk input yang sama, dan bisa dipicu manusia maupun event. Tiap step berjalan di **container** (environment terkunci) dan mendeklarasikan input/output (artefak tertelusur).
> >
> > ```mermaid
> > flowchart LR
> >     FS["Feature Store (Feast)"] --> L["Data Loader"] --> V["Data Validator"]
> >     V -->|"Fail"| AB["Alert + Abort"]
> >     V -->|"Pass"| P["Preprocessor"] --> T["Trainer"] --> E["Evaluator"] --> G{"SLO terpenuhi?"}
> >     G -->|"Ya"| R["Register ke MLflow"]
> >     G -->|"Tidak"| D["Log + Discard"]
> > ```
> >
> > ### Anatomi Komponen
> >
> > | Komponen | Input | Output | Jika gagal |
> > |---|---|---|---|
> > | Data Loader | Query feature store | Dataset berversi | Abort + alert |
> > | Data Validator | Dataset | Laporan validasi | Abort + alert |
> > | Preprocessor | Raw dataset | Tensor ter-scale/encode | Abort |
> > | Trainer | Tensor + config | Model | Retry sekali |
> > | Evaluator | Model + test set | Metrik (JSON) | Log + discard |
> > | Gate | Metrik | Sinyal go/no-go | Discard + notify |
> >
> > Desain SentinelML: Feast (30 hari terakhir) → Great Expectations → StandardScaler → HPO Optuna TPE → final trainer XGBoost → evaluator (F1, precision, recall, AUC) → gate **F1 ≥ 0.80**.
> >
> > ### Environment Pinning
> >
> > - Kunci versi persis dengan `==`, jangan `>=` (mis. `scikit-learn==1.4.2`, `mlflow==2.14.1`).
> > - Regenerasi lock file (`pip-compile`) tiap ada kenaikan dependensi.
> > - Bangun Docker image dari lock file untuk tiap versi pipeline.
> > - Simpan **digest image (SHA256)** di metadata run MLflow.
> >
> > ### Data Contract
> >
> > Pipeline rusak diam-diam saat bentuk data upstream berubah, misalnya bug menghapus `status_5xx_ratio` sehingga preprocessor mendapat NaN. Tegakkan kontrak schema di **setiap batas step**:
> >
> > ```python
> > from pydantic import BaseModel
> >
> > class SentinelFeatures(BaseModel):
> >     request_rate_1m: float
> >     error_rate_1m: float
> >     avg_payload_bytes: int
> >     unique_endpoints_1m: int
> >     status_5xx_ratio: float
> > ```
> >
> > ### Definisi dengan Kubeflow
> >
> > ```python
> > @dsl.component(base_image="sentinelml:1.2.0")
> > def load_features(query_days: int, output: dsl.Output[dsl.Dataset]):
> >     df = load_sentinelml_features(lookback_days=query_days)
> >     df.to_parquet(output.path)
> >
> > @dsl.pipeline(name="sentinelml-training")
> > def sentinelml_pipeline(query_days: int = 30):
> >     load_step = load_features(query_days=query_days)
> >     # validate_step, preprocess_step, train_step ...
> > ```

> [!cornell] #### Summary
>
> Training pipeline adalah **DAG berkontainer** dengan input/output bertipe, sehingga deterministik dan tertelusur. Tiap komponen punya aksi gagal yang jelas, dan **gate** menentukan apakah model didaftarkan. Environment dikunci lewat **lock file, image, dan digest**, sedangkan **data contract** di tiap batas step mencegah degradasi diam-diam akibat perubahan schema.

> [!ad-libitum]- Additional Information
>
> #### Sumber Non-determinisme Lain
> Selain versi library, hasil training bisa berbeda karena seed acak, urutan data dari query tanpa `ORDER BY`, operasi GPU, dan paralelisme thread. Untuk audit, simpan juga hash dataset.
>
> #### Proyek Eksplorasi Mandiri
> 1. Ubah satu notebook training menjadi tiga komponen KFP atau tiga task Airflow, masing-masing dengan image yang di-pin.
>
> #### Bacaan Lanjutan
> - Dokumentasi Kubeflow Pipelines SDK v2.
> - Dokumentasi Pydantic — *Strict Mode*.
