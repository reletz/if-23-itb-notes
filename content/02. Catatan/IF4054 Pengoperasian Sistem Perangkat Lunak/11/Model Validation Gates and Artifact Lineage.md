---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4054 Pengoperasian Sistem Perangkat Lunak]]

> [!cornell] Model Validation Gates and Artifact Lineage
>
> > ## Questions/Cues
> >
> > - Mengapa akurasi offline tidak cukup?
> > - Jenis validasi apa saja dan kapan dijalankan?
> > - Bagaimana champion-challenger dan shadow evaluation bekerja?
> > - Apa fungsi model signature dan lineage?
> >
> > ## Reference Points
> >
> > - IF4054 MLOps Core (Slides 34-43)

> > ### Mengapa Model Gagal di Produksi
> >
> > Tiga mode gagal yang lolos dari akurasi offline: **distribution shift**, **training–serving skew**, dan **cascading dependency failure** (mis. Feast mengembalikan fitur basi atau tidak lengkap). Model 0.95 offline yang menjadi 0.60 di produksi adalah masalah **engineering**, bukan masalah ML.
> >
> > | Validasi | Kapan | Yang diperiksa |
> > |---|---|---|
> > | Unit test | Sebelum training selesai | Kebenaran kode, edge case |
> > | Regression test | Setelah training, sebelum registry | Mengalahkan model produksi |
> > | Shadow evaluation | Trafik live, sebelum go-live | Kesepakatan dengan champion, latensi |
> > | Online A/B test | Rollout bertahap | Dampak metrik bisnis |
> > | Production monitor | Terus-menerus | Drift, latensi, error rate |
> >
> > ### Validation Gate
> >
> > ```mermaid
> > flowchart TD
> >     C["Candidate model"] --> U{"Unit test lulus?"}
> >     U -->|"Tidak"| X["Reject + log + notify"]
> >     U -->|"Ya"| R{"F1 naik ≥ 0.02 dari champion?"}
> >     R -->|"Tidak"| X
> >     R -->|"Ya"| S["Shadow eval (1 jam trafik live)"]
> >     S --> L{"p99 < 50 ms dan F1 ≥ 0.80?"}
> >     L -->|"Tidak"| X
> >     L -->|"Ya"| P["Promote ke MLflow Registry"]
> > ```
> >
> > ### Behavioural Test dan Champion
> >
> > Unit test model memeriksa perilaku: bentuk output benar, input semua nol (service diam) **tidak** memicu alert, dan tidak ada output NaN. Regression test membandingkan **challenger** dengan **champion** pada holdout yang tidak pernah disentuh HPO:
> >
> > ```python
> > assert f1_chal >= f1_champ + 0.02
> > ```
> >
> > ### Shadow Evaluation
> >
> > Challenger menerima **vektor fitur yang sama** dengan champion. Hanya prediksi champion yang dikirim ke user, sedangkan prediksi challenger disimpan diam-diam di MinIO untuk dibandingkan (kesepakatan dan selisih latensi). Setelah 1 jam: promote atau discard.
> >
> > Contoh gate SentinelML v2.1: unit 10/10 lulus, F1 +0.038, kesepakatan shadow 97%, p99 23 ms. Total ~65 menit, sebagian besar menunggu shadow.
> >
> > ### Packaging dan Lineage
> >
> > MLflow menyimpan model dengan **flavor** portabel (`python_function`, `xgboost`) dan **signature** (nama dan tipe input/output) sehingga input yang salah bentuk ditolak.
> >
> > ```mermaid
> > flowchart LR
> >     D["Dataset v2.3<br/>DVC sha"] --> T["Training run<br/>MLflow run_id"] --> M["Model v2.1<br/>Registry"] --> S["Staging"] --> P["Production"] --> A["ArgoCD deployment"]
> > ```

> [!cornell] #### Summary
>
> Model harus melewati gate berlapis: **unit test** perilaku, **regression** terhadap champion pada holdout beku, dan **shadow evaluation** pada trafik nyata dengan batas latensi. **Signature** MLflow menjaga kontrak input/output, dan **lineage** menghubungkan versi data, run, model, stage, hingga deployment.

> [!ad-libitum]- Additional Information
>
> #### Keterbatasan Shadow
> Shadow mengukur **kesepakatan**, bukan kebenaran, karena label belum ada. Kesepakatan 97% bisa berarti challenger mengulang kesalahan yang sama. Periksa secara manual sampel kasus yang tidak sepakat.
>
> #### Proyek Eksplorasi Mandiri
> 1. Tulis tiga behavioural test untuk model klasifikasi Anda, termasuk satu uji invariansi.
>
> #### Bacaan Lanjutan
> - Ribeiro dkk. (2020) — *Beyond Accuracy: Behavioral Testing of NLP Models with CheckList*.
> - Breck dkk. (2017) — *The ML Test Score*.
