---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4054 Pengoperasian Sistem Perangkat Lunak]]

> [!cornell] MLOps Best Practices and Anti-Patterns
>
> > ## Questions/Cues
> >
> > - Praktik apa yang menjamin reproducibility dan jejak eksperimen?
> > - Bagaimana validation gate dan CT dijaga tetap sehat?
> > - Enam anti-pattern MLOps itu apa saja?
> > - Bagaimana SentinelML memperbaikinya?
> >
> > ## Reference Points
> >
> > - IF4054 MLOps Core (Slides 57-76)

> > ### Tujuan Best Practice
> >
> > Deploy software yang buruk bisa diperbaiki dalam hitungan menit, sedangkan model yang turun diam-diam bisa tidak terlihat berminggu-minggu. Tujuannya: tangkap dini, buat kegagalan **terlihat**, jaga perubahan **reversible**, dan **simpan bukti**.
> >
> > ### Dua Belas Praktik
> >
> > | Area | Praktik |
> > |---|---|
> > | Reproducibility | **BR-1** kunci tiga hal tiap run: commit Git, versi data DVC, digest image; **BR-2** seed semua yang acak; **BR-3** simpan lock file, bukan hanya `requirements.txt` |
> > | Tracking | **BR-4** log sebelum training; **BR-5** nested run untuk HPO; **BR-6** tag sumber trigger |
> > | Gate | **BR-7** jangan promote hanya dari akurasi validasi; **BR-8** holdout beku dan berversi; **BR-9** model yang ditolak gate bukan insiden |
> > | CT | **BR-10** interval retraining minimum (mis. cooldown 4 jam); **BR-11** siapkan rollback, arsipkan versi lama; **BR-12** monitor pipeline CT sendiri |
> >
> > Untuk BR-12, alert pada lebih dari 2 kegagalan gate berturut-turut atau runtime lebih dari 2x baseline.
> >
> > ### Enam Anti-Pattern
> >
> > | # | Anti-pattern | Gejala | Perbaikan |
> > |---|---|---|---|
> > | AP-1 | **Notebook in production** | `.pkl` dari Jupyter, tanpa lineage dan CI | Step berkontainer + run MLflow |
> > | AP-2 | **Monolith pipeline** | Skrip raksasa; crash di HPO membuang semua kerja | Komponen terpisah dengan retry per step |
> > | AP-3 | **Leaky holdout** | Test set yang sama untuk HPO dan evaluasi akhir | Split tiga arah dengan holdout beku |
> > | AP-4 | **Shadow never ships** | Challenger bagus 6 minggu tapi tak dipromosikan | Aturan keputusan eksplisit sejak awal |
> > | AP-5 | **Drift ignored** | Degradasi ketahuan dari user atau on-call | Monitoring PSI + trigger CT |
> > | AP-6 | **Delete old versions** | Rantai audit putus | **Archive, never delete** + retention policy |
> >
> > ### Audit SentinelML
> >
> > KFP dengan image `sentinelml:1.2.0` (AP-1); DAG 6 step (AP-2); `holdout.parquet` di DVC yang tak pernah dipakai Optuna (AP-3); shadow ≥ 1 jam dan kesepakatan ≥ 95% lalu auto-page, harus direspons dalam 2 jam (AP-4); Evidently PSI > 0.20 memicu CT (AP-5); versi Archived disimpan, retention 36 bulan (AP-6).
> >
> > ### Week 5 vs Week 11
> >
> > | Aspek | Week 5 | Week 11 |
> > |---|---|---|
> > | Data | CSV statis | Feast feature store |
> > | Trigger | Manual | Drift / performa / jadwal |
> > | F1 | 0.62 | **0.84** |
> > | Validasi | Tidak ada | Gate 3 tahap |
> > | Lineage | Tidak ada | Data → run → model → deployment |
> > | Waktu retrain | Berhari-hari | ~2 jam |

> [!cornell] #### Summary
>
> Praktik MLOps berkisar pada **kunci tiga arah** (kode, data, environment), pencatatan run yang disiplin, **gate** dengan holdout beku, serta CT yang punya cooldown, rollback, dan monitoring. Anti-patternnya: **notebook di produksi, monolith pipeline, leaky holdout, shadow yang tak pernah dirilis, drift diabaikan, dan versi lama dihapus**. Pekerjaan belum selesai saat model selesai dilatih, melainkan saat model dipensiunkan.

> [!ad-libitum]- Additional Information
>
> #### Cara Menghafal
> Kelompokkan anti-pattern menurut akibatnya: **tidak bisa diulang** (AP-1, AP-2), **skor menipu** (AP-3), **tidak bergerak** (AP-4, AP-5), dan **bukti hilang** (AP-6).
>
> #### Proyek Eksplorasi Mandiri
> 1. Audit proyek ML kelompok Anda dengan tabel AP-1 sampai AP-6 dan tulis satu tindakan per temuan.
>
> #### Bacaan Lanjutan
> - Chip Huyen — *Designing Machine Learning Systems*, Bab 9 (continual learning) dan 10 (infrastruktur).
> - Sculley dkk. (2015) — *Hidden Technical Debt in Machine Learning Systems*.
