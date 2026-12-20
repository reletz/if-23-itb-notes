---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4054 Pengoperasian Sistem Perangkat Lunak]]

> [!cornell] Idempotency, Retries and Alerting in Pipelines
>
> > ## Questions/Cues
> >
> > - Apa arti task yang idempotent?
> > - Bagaimana pola idempotent load dibuat?
> > - Jenis kegagalan apa saja yang ada, dan bagaimana respons untuk masing-masing?
> > - Mengapa timeout dan SLA alert diperlukan selain retry?
> >
> > ## Reference Points
> >
> > - IF4054 Pipelines & Orchestration (Slides 19-25)

> > ### Idempotency: Input Sama, Hasil Sama
> >
> > Task **idempotent** memberi hasil akhir yang sama walau dijalankan berkali-kali. Ini syarat agar retry dan backfill aman.
> >
> > | Tidak idempotent | Idempotent |
> > |---|---|
> > | Append baris pada setiap run | **Overwrite partisi** untuk interval tersebut |
> > | Memakai waktu saat ini untuk memilih data | Menurunkan semuanya dari **interval** |
> > | Membuat ID acak per run | Memakai **key deterministik** |
> >
> > ### Pola Idempotent Load
> >
> > ```sql
> > BEGIN;
> > DELETE FROM curated.events WHERE event_date = '{{ ds }}';
> > INSERT INTO curated.events
> > SELECT * FROM staging.events WHERE event_date = '{{ ds }}';
> > COMMIT;
> > ```
> >
> > Delete dan insert berada dalam **satu transaksi**, sehingga pembaca tidak pernah melihat partisi setengah jadi.
> >
> > Kasus dari slide: task membaca offset Kafka lalu append ke tabel, dan gagal setelah separuh baris tertulis. Retry akan **menduplikasi** baris. Perbaikannya: baca rentang offset atau interval yang tetap, lalu gunakan overwrite partisi atau upsert dengan key deterministik (mis. `topic-partition-offset`), dan commit offset hanya setelah penulisan berhasil.
> >
> > ### Kegagalan Itu Normal
> >
> > | Jenis | Contoh | Respons |
> > |---|---|---|
> > | **Transient** | Gangguan jaringan, broker restart | Retry dengan jeda |
> > | **Resource** | Out of memory, disk penuh | Alert, perbaiki kapasitas |
> > | **Data** | Perubahan schema, batch rusak | Stop dan **quarantine** |
> > | **Logic** | Bug pada transformasi | Perbaiki, lalu **backfill** |
> >
> > ### Retries, Timeouts, dan SLA
> >
> > - **Retry dengan jeda yang membesar** menyerap gangguan sementara.
> > - **Timeout** menghentikan task yang menggantung selamanya.
> > - **Concurrency limits** melindungi sistem hilir.
> > - **SLA / deadline alerts** menangkap run yang lambat, bukan hanya yang gagal.
> >
> > ### Alert Saat Penting
> >
> > ```python
> > def notify_failure(context):
> >     ti = context["task_instance"]
> >     send_alert(f"{ti.dag_id}.{ti.task_id} failed for {context['ds']}")
> >
> > default_args = {"on_failure_callback": notify_failure}
> > ```
> >
> > Pesan alert memuat **pipeline, task, dan periode data** sehingga penerima langsung tahu apa yang terdampak.

> [!cornell] #### Summary
>
> **Idempotency** (input sama, hasil sama) dicapai dengan overwrite partisi interval, turunan dari interval dan bukan "now", serta key deterministik. Kegagalan diklasifikasikan menjadi **transient, resource, data, dan logic**, masing-masing dengan respons berbeda: retry, tambah kapasitas, quarantine, atau perbaiki lalu backfill. **Timeout**, concurrency limit, dan **SLA alert** melengkapi retry, dan alert harus menyebut pipeline, task, serta periode datanya.

> [!ad-libitum]- Additional Information
>
> #### Exponential Backoff dan Jitter
> Jeda retry biasanya digandakan (1, 2, 4, 8 menit) dan diberi **jitter** acak supaya banyak task yang gagal bersamaan tidak menyerbu sumber pada detik yang sama. Di Airflow tersedia parameter `retry_exponential_backoff`.
>
> #### Proyek Eksplorasi Mandiri
> 1. Buat task yang gagal di tengah penulisan, jalankan versi append dan versi overwrite, lalu bandingkan jumlah barisnya setelah retry.
>
> #### Bacaan Lanjutan
> - Maxime Beauchemin — *Functional Data Engineering*.
> - AWS Builders' Library — *Timeouts, retries, and backoff with jitter*.
