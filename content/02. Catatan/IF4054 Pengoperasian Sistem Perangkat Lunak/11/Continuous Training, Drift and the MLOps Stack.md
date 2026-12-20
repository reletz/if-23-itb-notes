---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4054 Pengoperasian Sistem Perangkat Lunak]]

> [!cornell] Continuous Training, Drift and the MLOps Stack
>
> > ## Questions/Cues
> >
> > - Drift apa saja yang membuat model basi dan bagaimana meresponsnya?
> > - Trigger apa yang memulai Continuous Training?
> > - Bagaimana model dipromosikan secara bertahap?
> > - Kapan retrain dan kapan rollback?
> > - Apa peran MLflow, Kubeflow, dan ZenML?
> >
> > ## Reference Points
> >
> > - IF4054 MLOps Core (Slides 44-56)

> > ### Tiga Jenis Drift
> >
> > | Drift | Yang berubah | Respons |
> > |---|---|---|
> > | **Covariate** | Distribusi fitur (mis. pola `request_rate_1m` dari client mobile baru) | Retrain dengan data baru |
> > | **Concept** | Arti "anomali" itu sendiri (vektor serangan baru) | Perlu **relabelling** |
> > | **Data quality** | Schema atau frekuensi upstream (bug producer) | **Perbaiki pipeline dulu** |
> >
> > ### Trigger CT
> >
> > | Trigger | Kondisi | Latensi respons |
> > |---|---|---|
> > | Scheduled | Harian 02:00 | Tinggi (hingga 24 jam) |
> > | Performance | F1 produksi < 0.75 | Sedang (jam) |
> > | Data drift | **PSI > 0.2** pada fitur kunci | Rendah (menit) |
> >
> > SentinelML memakai ketiganya dengan prioritas **drift > performance > schedule**. **PSI (Population Stability Index)** mengukur pergeseran distribusi.
> >
> > ```mermaid
> > flowchart LR
> >     D["Evidently: PSI > 0.2"] --> E["Kafka topic ml-triggers"]
> >     P["Prometheus: F1 < 0.75"] --> E
> >     A["Airflow: harian 02:00"] --> E
> >     E --> K["Kubeflow training"] --> G{"Validation gate"}
> >     G -->|"Fail"| H["Alert + pertahankan model lama"]
> >     G -->|"Pass"| S["Staging"] --> M{"Perlu approval manual?"}
> >     M -->|"Ya"| R["Engineer review"]
> >     M -->|"Auto"| PR["Production"]
> > ```
> >
> > ### Promosi Bertahap
> >
> > Staging → canary 10% → (sehat 30 menit) 50% → (sehat 1 jam) 100%, dengan **rollback** ke versi sebelumnya bila ada insiden. Contoh linimasa: PSI 0.31 terdeteksi 09:12, HPO selesai 09:48, shadow lulus 10:50, approval dan canary 11:05, 100% pada 11:35. Total ~2 jam 23 menit.
> >
> > ### Retrain atau Rollback?
> >
> > Jika F1 turun 0.84 → 0.63 dan model hasil retrain masih 0.65, **rollback** dulu untuk memulihkan layanan, baru diagnosis. Retrain yang tidak menolong menandakan masalahnya kemungkinan **data quality** atau **concept drift**, yang tidak bisa diselesaikan dengan melatih ulang pada data yang sama.
> >
> > ### Stack Teknologi
> >
> > **MLflow** terdiri dari Tracking Server (run, artefak di MinIO), Model Registry, Projects, dan Models. Tahap registry: **None → Staging** (otomatis, lulus gate offline) **→ Production** (manual, setelah shadow) **→ Archived** (otomatis saat diganti).
> >
> > | Kemampuan | MLflow | Kubeflow Pipelines | ZenML |
> > |---|---|---|---|
> > | Experiment tracking | Native | Via MLflow | Via MLflow |
> > | Model registry | Native | Via MLflow | Via MLflow |
> > | Orkestrasi pipeline | Tidak | Native | Diabstraksikan |
> > | Kubernetes-native | Tidak | Ya | Opsional |
> > | Developer experience | Sedang | Kompleks | Sederhana |
> >
> > Di kuliah ini MLflow untuk tracking, **Kubeflow** untuk orkestrasi di cluster, dan ZenML sebagai alternatif.

> [!cornell] #### Summary
>
> Model basi karena **covariate, concept, atau data quality drift**, dan tiap jenis butuh respons berbeda. **Continuous Training** dipicu oleh jadwal, performa, atau **PSI > 0.2**, melewati validation gate, lalu dipromosikan bertahap dengan jalur **rollback**. Jika retrain tidak memperbaiki, rollback dan cari akar masalahnya. **MLflow** menangani tracking dan registry, **Kubeflow** orkestrasi.

> [!ad-libitum]- Additional Information
>
> #### Stage vs Alias di MLflow
> *Model stages* (`Staging`, `Production`) sudah **deprecated** sejak MLflow 2.9. Penggantinya adalah **alias** dan tag, mis. `client.set_registered_model_alias("sentinelml", "champion", "21")` dan memuat `models:/sentinelml@champion`.
>
> #### Proyek Eksplorasi Mandiri
> 1. Implementasikan perhitungan PSI dengan 10 bin, lalu uji pada data yang digeser rata-ratanya.
>
> #### Bacaan Lanjutan
> - Gama dkk. (2014) — *A Survey on Concept Drift Adaptation*.
> - Dokumentasi MLflow Model Registry.
