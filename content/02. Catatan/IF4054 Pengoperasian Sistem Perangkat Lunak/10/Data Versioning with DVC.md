---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4054 Pengoperasian Sistem Perangkat Lunak]]

> [!cornell] Data Versioning with DVC
>
> > ## Questions/Cues
> >
> > - Mengapa data perlu diberi versi?
> > - Bagaimana DVC bekerja bersama Git?
> > - Apa beda data versioning dan model versioning?
> > - Bagaimana mereproduksi dataset dari eksperimen lama?
> >
> > ## Reference Points
> >
> > - IF4054 Feature Stores & Data Versioning (Slides 48-59)

> > ### Mengapa Data Perlu Versi
> >
> > Akurasi turun dari 0.87 ke 0.71 setelah satu pipeline run. Kode sama, parameter sama, **datanya berbeda**. Tanpa versioning tidak ada jawaban untuk "versi `campus_activity.parquet` mana yang melatih model 0.87?".
> >
> > ### DVC: Git untuk Data
> >
> > **DVC (Data Version Control)** melacak file besar tanpa menyimpannya di Git. Data asli berada di **remote** (MinIO, S3, GCS, lokal), sedangkan Git hanya menyimpan **pointer file `.dvc`** berukuran kecil. Satu commit Git = versi kode + penunjuk versi data.
> >
> > ```mermaid
> > flowchart LR
> >     G["Git repo<br/>kode + .dvc pointer"] --> W["Local workspace<br/>campus_activity.parquet"]
> >     W -->|"dvc push"| R["DVC remote (MinIO)"]
> >     R -->|"dvc pull"| W
> > ```
> >
> > ```yaml
> > # campus_activity.parquet.dvc  (masuk Git)
> > outs:
> >   - md5: 8f23b4e7a19c2d6f0b3ea5c1d92f7841
> >     size: 51380224
> >     path: campus_activity.parquet
> > ```
> >
> > File 51 MB-nya disimpan secara **content-addressed** di `.dvc/cache/8f/23b4e7...`.
> >
> > ### Data vs Model Versioning
> >
> > | Data versioning (DVC) | Model versioning (MLflow) |
> > |---|---|
> > | Melacak file dataset dan evolusinya | Melacak artefak model dan metrik |
> > | "Data apa yang menghasilkan model ini?" | "Berapa metrik versi model ini?" |
> > | Reproduksi, diff, rollback dataset | Perbandingan, staging, promotion |
> >
> > ### Setup dan Tracking
> >
> > ```bash
> > dvc init
> > dvc remote add -d minio s3://mldata/studentsafe
> > dvc remote modify minio endpointurl http://minio:9000
> >
> > dvc add data/features/campus_activity.parquet   # buat pointer, update .gitignore
> > dvc push
> > git add data/features/campus_activity.parquet.dvc data/features/.gitignore
> > git commit -m "feat: track campus_activity feature dataset v1"
> > ```
> >
> > ### Pipeline as Code
> >
> > `dvc.yaml` mendefinisikan stage beserta `cmd`, `deps`, `outs`, dan `params`. `dvc repro` hanya menjalankan ulang stage yang dependensinya berubah, dan hasilnya dikunci di `dvc.lock` (ikut di-commit).
> >
> > ### Mereproduksi Eksperimen Lama
> >
> > ```bash
> > git checkout c7b9f3e -- data/features/campus_activity.parquet.dvc
> > dvc pull data/features/campus_activity.parquet
> > python train.py   # mereproduksi hasil 0.87
> > ```

> [!cornell] #### Summary
>
> **DVC** menyimpan data besar di remote seperti **MinIO** dan hanya menaruh **pointer `.dvc`** berbasis hash di Git, sehingga setiap commit mengikat versi kode dan data. `dvc.yaml` + `dvc repro` menjadikan transformasi data reproducible. Dataset lama dipulihkan dengan checkout pointer lalu `dvc pull`. DVC menjawab "data apa", sedangkan MLflow menjawab "model dan metrik apa".

> [!ad-libitum]- Additional Information
>
> #### `dvc add` vs Output Pipeline
> Sebuah file hanya boleh dilacak satu cara. Jika `campus_activity.parquet` sudah menjadi `outs` di `dvc.yaml`, ia dicatat di `dvc.lock` dan tidak perlu (tidak bisa) di-`dvc add` lagi. Kredensial remote sebaiknya disimpan dengan `dvc remote modify --local` agar tidak ikut masuk Git.
>
> #### Proyek Eksplorasi Mandiri
> 1. Buat dua versi dataset, latih model di masing-masing, lalu kembali ke versi pertama dan buktikan metriknya sama.
>
> #### Bacaan Lanjutan
> - dvc.org/doc — *Data Versioning* dan *Data Pipelines*.
> - lakeFS dan Delta Lake *time travel* sebagai alternatif.
