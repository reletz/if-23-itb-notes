---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4054 Pengoperasian Sistem Perangkat Lunak]]

> [!cornell] Backfill Strategies and Pitfalls
>
> > ## Questions/Cues
> >
> > - Apa itu backfill dan kapan dibutuhkan?
> > - Strategi backfill apa saja beserta risikonya?
> > - Bagaimana menjalankan backfill di Airflow?
> > - Apa yang harus diperiksa sebelum dan sesudah backfill?
> >
> > ## Reference Points
> >
> > - IF4054 Pipelines & Orchestration (Slides 26-30)

> > ### Menghitung Ulang Masa Lalu
> >
> > **Backfill** adalah menjalankan pipeline untuk interval yang sudah lewat, misalnya setelah memperbaiki bug transformasi, menambah kolom baru, atau mengisi hari yang gagal. Backfill hanya mungkin jika task diturunkan dari **data interval**.
> >
> > ### Strategi
> >
> > | Strategi | Cocok untuk | Risiko |
> > |---|---|---|
> > | **Sequential by date** | Logika bergantung urutan | Lambat |
> > | **Parallel by date** | Hari yang independen | Beban pada sumber data |
> > | **Rate-limited chunks** | Rentang besar | Setup lebih banyak |
> > | **Dry run first** | Dampak belum diketahui | Langkah tambahan |
> >
> > ### Menjalankan Backfill
> >
> > ```bash
> > # Airflow 2.x
> > airflow dags backfill -s 2026-10-01 -e 2026-10-07 events_daily
> > # Airflow 3
> > airflow backfill create --dag-id events_daily \
> >   --from-date 2026-10-01 --to-date 2026-10-07
> > ```
> >
> > ### Jebakan
> >
> > - Task yang tidak idempotent **menduplikasi data**.
> > - Task yang membaca data "latest" **mencampur periode waktu**.
> > - Konsumen hilir melihat data **berubah di bawah kaki mereka**.
> > - Sistem sumber mungkin **sudah tidak menyimpan** data lama.
> >
> > ### Latihan: Bug Perhitungan Revenue
> >
> > Bug fix mengubah cara revenue dihitung dan 60 hari harus dihitung ulang. Pemeriksaan yang masuk akal:
> >
> > - **Sebelum**: pastikan task idempotent; pastikan raw data 60 hari masih tersedia; lakukan **dry run** satu interval dan bandingkan selisihnya; beri tahu pemilik konsumen hilir.
> > - **Sesudah**: cocokkan **row count** per partisi (tidak ada duplikat); rekonsiliasi total revenue dengan sumber; catat siapa menjalankan, rentang, dan alasannya.

> [!cornell] #### Summary
>
> **Backfill** menghitung ulang interval lampau, bisa berurutan, paralel, per chunk dengan rate limit, atau diawali **dry run**. Jebakan utamanya adalah task **non-idempotent**, pembacaan "latest", perubahan yang mengejutkan konsumen hilir, dan data sumber yang sudah hilang. Backfill besar harus diperiksa sebelum dan sesudahnya, serta diberitahukan kepada pemilik data hilir.

> [!ad-libitum]- Additional Information
>
> #### Menulis ke Tabel Bayangan
> Untuk backfill berisiko, tulis hasil ke tabel paralel, bandingkan dengan tabel produksi, lalu lakukan **swap atomik**. Pola ini sejenis blue-green untuk data dan memberi jalan rollback.
>
> #### Proyek Eksplorasi Mandiri
> 1. Buat DAG harian, sisipkan bug, biarkan berjalan beberapa interval, perbaiki, lalu backfill dan buktikan tidak ada duplikat.
>
> #### Bacaan Lanjutan
> - Dokumentasi Apache Airflow — *Backfill* dan *Catchup*.
