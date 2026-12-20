---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4054 Pengoperasian Sistem Perangkat Lunak]]

> [!cornell] SLI, SLO and SLA - Reliability as a Number
>
> > ## Questions/Cues
> >
> > - Mengapa dashboard serba hijau belum berarti sistem sehat?
> > - Apa beda SLI, SLO, SLA, dan error budget?
> > - Mengapa target 100% keliru?
> > - SLI apa yang cocok untuk API, data pipeline, dan model ML?
> > - Properti apa yang tidak boleh diberi budget?
> >
> > ## Reference Points
> >
> > - IF4054 SRE Foundations (Slides 5-15)

> > ### Semua Hijau, tetapi Sehatkah?
> >
> > Di SCAP semua lampu status hijau, padahal file data terbaru sudah **enam jam** umurnya. Status "hidup" bukan status "baik bagi user". Keandalan harus dijadikan **angka**.
> >
> > | Istilah | Arti | Contoh SCAP |
> > |---|---|---|
> > | **SLI** | Rasio terukur dari kejadian baik | Request dilayani di bawah 200 ms |
> > | **SLO** | Target SLI dalam suatu window | 99% selama 28 hari |
> > | **SLA** | Kontrak dengan konsekuensi | Tidak ada (platform internal) |
> > | **Error budget** | 1 − SLO | 1% request boleh lambat |
> >
> > ### 100% Target yang Salah
> >
> > Tiap tambahan angka 9 makin mahal dan memperlambat perubahan, user tidak bisa membedakan 99.99% dari 99.9%, dan keandalan yang tak terpakai berarti **velocity fitur yang hilang**. SLO adalah **keputusan produk**, bukan kebanggaan engineering.
> >
> > ### SLI yang Baik adalah Rasio
> >
> > ```text
> > SLI = good events / valid events x 100%
> > ```
> >
> > Definisikan **valid** dulu (buang kesalahan client dan health check), lalu definisikan **good** dari sudut pandang user. Bentuk rasio bisa dibandingkan antar service dan antar waktu.
> >
> > | Jenis sistem | SLI khas | Komponen SCAP |
> > |---|---|---|
> > | Request-driven | Availability, latency | campus-monitor, BentoML |
> > | Data pipeline | Freshness, correctness | Kafka → Parquet → dbt |
> > | Model ML | Quality, drift | Anomaly detector |
> >
> > ### SLI 1: Latensi API
> >
> > ```promql
> > sum(rate(http_request_duration_seconds_bucket{le="0.2"}[5m]))
> > /
> > sum(rate(http_request_duration_seconds_count[5m]))
> > ```
> >
> > Histogram harus punya batas bucket **tepat di 0.2 s**. SLI availability: request non-5xx dibagi semua request valid.
> >
> > ### SLI 2: Data Freshness
> >
> > ```promql
> > (time() - max(minio_object_last_modified_seconds{bucket="raw"})) / 60
> > ```
> >
> > Good event: window 5 menit dengan data terbaru berumur kurang dari 60 menit. **Consumer lag adalah penyebab, freshness adalah gejala**, dan user merasakan freshness, bukan lag.
> >
> > ### SLI 3: Kualitas Model
> >
> > Ground truth datang terlambat (precision, recall, ROC-AUC tertunda berhari-hari), sehingga dipakai **proxy** yang murah, segera, tetapi tidak sempurna.
> >
> > | SLI | Good event | SLO usulan |
> > |---|---|---|
> > | Drift share | Laporan harian dengan < 30% fitur drift | 90% hari |
> > | Flag rate | Laju anomali per jam di 2–10% | 95% jam |
> > | Canary probe | Anomali yang sudah diketahui terdeteksi ≥ 80% | 95% batch |
> >
> > ### Invarian Keamanan Tidak Diberi Budget
> >
> > SLO 99.9% berarti 0.1% boleh gagal. Sebagian properti **tidak boleh gagal sama sekali**, misalnya hanya menyajikan artefak model terverifikasi. Perlakukan sebagai **hard gate** (Kyverno, cek hash) dan alert pada setiap pelanggaran. Sinyal keamanan seperti laju 429 dan penolakan validasi tetap dihitung sebagai SLI.

> [!cornell] #### Summary
>
> **SLI** adalah rasio good/valid, **SLO** targetnya, **SLA** kontraknya, dan **error budget** = 1 − SLO. Target 100% keliru karena mahal dan mengorbankan kecepatan. SCAP memakai SLI **latensi/availability**, **freshness**, dan **proxy kualitas model**, sedangkan invarian keamanan menjadi **hard gate** tanpa budget.

> [!ad-libitum]- Additional Information
>
> #### Menulis SLI yang Bisa Diuji
> Pola yang berguna: "Proporsi [event valid] yang [memenuhi kriteria baik]". Contoh: "proporsi request `/predict` valid yang dijawab non-5xx dalam 200 ms".
>
> #### Proyek Eksplorasi Mandiri
> 1. Pilih satu layanan milik sendiri, tulis satu SLI availability dan satu SLI latensi, lalu ukur seminggu sebelum menetapkan SLO.
>
> #### Bacaan Lanjutan
> - Google — *Site Reliability Engineering*, bab *Service Level Objectives*.
> - Google — *The SRE Workbook*, bab *Implementing SLOs*.
