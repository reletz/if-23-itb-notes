---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4054 Pengoperasian Sistem Perangkat Lunak]]

> [!cornell] Anatomy of a Workflow and Orchestrator Components
>
> > ## Questions/Cues
> >
> > - Apa beda antara definisi workflow dan eksekusinya?
> > - State apa saja yang dilalui sebuah task instance?
> > - Komponen apa yang menyusun orchestrator, dan di mana state disimpan?
> > - Apa arti bahwa sebuah run mencakup data interval?
> > - Kapan memakai cron, timetable, data-aware, atau manual trigger?
> >
> > ## Reference Points
> >
> > - IF4054 Pipelines & Orchestration (Slides 9-18)

> > ### Definisi vs Eksekusi
> >
> > | Definisi | Eksekusi |
> > |---|---|
> > | **DAG** — graf beserta jadwalnya | **DAG run** — satu eksekusi graf |
> > | **Task** — satu unit kerja | **Task instance** — satu task pada satu run |
> > | **Operator** — template task yang dapat dipakai ulang | **Retry** — percobaan baru dari task instance |
> > | **Dependency** — sisi antar task | **State** — hasil sejauh ini |
> >
> > ### State sebuah Task Instance
> >
> > ```mermaid
> > stateDiagram-v2
> >     [*] --> scheduled
> >     scheduled --> queued
> >     queued --> running
> >     running --> success
> >     running --> up_for_retry
> >     running --> failed
> >     up_for_retry --> queued
> > ```
> >
> > ### Komponen Orchestrator
> >
> > DAG file disimpan di **Git** dan dibaca **scheduler**, yang menyerahkan task ke **executor** untuk dijalankan **worker** (mis. pod). **Web UI**, scheduler, dan worker semuanya berpusat pada **metadata database**.
> >
> > ```mermaid
> > flowchart LR
> >     G["DAG files in Git"] --> S["Scheduler"] --> E["Executor"] --> W["Workers (pods)"]
> >     S <--> M[("Metadata DB")]
> >     W --> M
> >     U["Web UI"] --> M
> > ```
> >
> > **State hidup di metadata DB.** Task tetap **stateless** dan dapat diganti, setiap run dan state tercatat, dan scheduler yang crash bisa melanjutkan dari state terakhir. Karena itu metadata DB harus **di-backup dan dilindungi** seperti data produksi.
> >
> > ### Data Interval dan Logical Date
> >
> > Run harian untuk 2026-10-01 baru dimulai **setelah hari itu berakhir**. Run mengetahui awal dan akhir intervalnya, dan task membaca serta menulis berdasarkan interval, bukan berdasarkan "sekarang". **Logical date** adalah label periode yang diproses, bukan waktu eksekusi.
> >
> > ### Memilih Jadwal
> >
> > | Trigger | Berjalan saat | Cocok untuk |
> > |---|---|---|
> > | Cron / preset | Waktu tetap | Batch malam |
> > | Timetable | Kalender khusus | Hari kerja |
> > | Data-aware | Dataset upstream diperbarui | Pipeline berantai |
> > | Manual | Orang atau API call | Backfill dan pengujian |
> >
> > ### Airflow atau Prefect
> >
> > **Airflow** mendefinisikan DAG dalam Python, memakai scheduler sentral, backfill bawaan, dan merupakan standar industri. **Prefect** memakai *flows* dan *tasks* Python biasa dengan server atau cloud, backfill lewat parameter, dan lebih ringan untuk memulai.
> >
> > ### Contoh DAG Pertama
> >
> > ```python
> > @dag(schedule="@daily", start_date=datetime(2026, 10, 1), catchup=False,
> >      default_args={"retries": 3, "retry_delay": timedelta(minutes=5)})
> > def events_daily():
> >     @task
> >     def extract(ds=None) -> str:
> >         return f"s3://raw/events/dt={ds}/"
> >
> >     @task
> >     def validate_and_mask(path: str) -> str:
> >         ...  # aturan Week 7; kembalikan path curated
> >
> >     @task
> >     def publish(path: str): ...
> >
> >     publish(validate_and_mask(extract()))
> >
> > events_daily()
> > ```
> >
> > Perhatikan bahwa antar task hanya dikirim **path**, bukan datanya.

> [!cornell] #### Summary
>
> Workflow punya sisi **definisi** (DAG, task, operator, dependency) dan **eksekusi** (DAG run, task instance, retry, state). Task bergerak dari **scheduled → queued → running → success / up_for_retry / failed**. Orchestrator terdiri dari scheduler, executor, worker, web UI, dan **metadata DB** yang menyimpan seluruh state. Setiap run mewakili **data interval** dengan **logical date**, dan jadwal bisa berbasis cron, timetable, **data-aware**, atau manual.

> [!ad-libitum]- Additional Information
>
> #### Pilihan Executor di Airflow
> *LocalExecutor* menjalankan task sebagai proses di satu mesin, *CeleryExecutor* menyebarkannya ke kumpulan worker lewat antrean, dan *KubernetesExecutor* membuat satu pod per task sehingga isolasi dependensinya paling bersih.
>
> #### Proyek Eksplorasi Mandiri
> 1. Jalankan Airflow dengan Docker Compose, deploy DAG di atas, lalu amati perpindahan state di Web UI.
> 2. Tulis ulang DAG yang sama sebagai flow Prefect dan bandingkan.
>
> #### Bacaan Lanjutan
> - Dokumentasi Apache Airflow — *Scheduling* dan *Data Intervals*.
> - Dokumentasi Prefect — *Flows* dan *Deployments*.
