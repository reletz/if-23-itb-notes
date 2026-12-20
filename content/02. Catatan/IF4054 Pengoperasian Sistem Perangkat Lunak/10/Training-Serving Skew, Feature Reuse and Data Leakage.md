---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4054 Pengoperasian Sistem Perangkat Lunak]]

> [!cornell] Training-Serving Skew, Feature Reuse and Data Leakage
>
> > ## Questions/Cues
> >
> > - Celah apa yang tersisa antara output DataOps dan kebutuhan input ML?
> > - Apa itu training–serving skew dan bagaimana bisa terjadi?
> > - Mengapa fitur yang sama bisa punya tiga definisi berbeda?
> > - Apa itu point-in-time leakage?
> >
> > ## Reference Points
> >
> > - IF4054 Feature Stores & Data Versioning (Slides 2-19)

> > ### Celah antara DataOps dan ML
> >
> > Sampai Week 9 pipeline sudah mengalir: **Kafka** (Week 6) → **dbt + Great Expectations** (Week 7) → **Airflow DAG** (Week 9) → `campus_activity.parquet` di MinIO. Pertanyaannya: bagaimana file itu disajikan **dengan aman** ke ML? ML membutuhkan tiga hal:
> >
> > - **Training** — data yang benar secara *point-in-time*.
> > - **Serving** — lookup fitur berlatensi rendah.
> > - **Reproducibility** — dataset yang berversi.
> >
> > Running example-nya **StudentSafe**: mengidentifikasi mahasiswa yang berisiko mengundurkan diri dalam 30 hari ke depan dari log tap kartu, asosiasi Wi-Fi, dan aktivitas LMS. Entity-nya `student_id`, labelnya `at_risk`.
> >
> > Model Week 5 hanyalah teaser: CSV statis buatan tangan, fitur dihitung ad-hoc di notebook (`rolling(30).sum()`), tanpa validasi schema dan tanpa penjadwalan. "It worked on my machine."
> >
> > ### Masalah 1: Training–Serving Skew
> >
> > **Training–serving skew** terjadi ketika fitur saat training berbeda dengan fitur saat inference. Contohnya notebook memakai `rolling(30, min_periods=1)` (window parsial ikut dihitung), sedangkan serving API memakai `rolling(30)` (wajib 30 hari penuh). Nama fiturnya sama, **semantiknya berbeda**, sehingga model bagus saat offline lalu turun diam-diam di produksi.
> >
> > ### Masalah 2: Kegagalan Reuse Fitur
> >
> > Tiga tim menghitung `tap_count_7d` dengan cara masing-masing:
> >
> > | Tim | Rumus | Window |
> > |---|---|---|
> > | Advising ML | SUM per minggu kalender | Senin–Minggu |
> > | Library ML | SUM rolling 7 hari | T-7 sampai T |
> > | Security ML | COUNT DISTINCT hari | T-7 sampai T |
> >
> > Hasilnya **tiga definisi yang berbeda, tiga pipeline terpisah, nol reuse**.
> >
> > ### Masalah 3: Point-in-Time Leakage
> >
> > ```python
> > # SALAH: join dengan fitur "hari ini"
> > df = pd.merge(labels, features, on="student_id")
> > ```
> >
> > Fitur yang dihitung per hari ini memuat event yang terjadi **setelah label diberikan**. Model seolah melihat masa depan: akurasi training menggelembung, performa nyata buruk.

> [!cornell] #### Summary
>
> Output DataOps belum siap dipakai ML tanpa data yang **point-in-time correct**, lookup cepat, dan versi dataset. Tiga masalah utamanya adalah **training–serving skew** (nama sama, hitungan beda), **kegagalan reuse fitur** (tiap tim punya definisi sendiri), dan **data leakage** akibat join naif dengan fitur hari ini.

> [!ad-libitum]- Additional Information
>
> #### Mendeteksi Skew
> Simpan (*log*) vektor fitur yang benar-benar dipakai saat serving, lalu hitung ulang fitur yang sama lewat jalur training untuk timestamp yang sama. Persentase baris yang berbeda adalah metrik skew yang bisa di-alert.
>
> #### Proyek Eksplorasi Mandiri
> 1. Buat data tap sintetis, hitung `tap_count_30d` dengan dan tanpa `min_periods=1`, lalu latih di satu versi dan uji di versi lain.
>
> #### Bacaan Lanjutan
> - Chip Huyen — *Designing Machine Learning Systems*, Bab 4 dan 5.
> - Sculley dkk. (2015) — *Hidden Technical Debt in Machine Learning Systems*.
