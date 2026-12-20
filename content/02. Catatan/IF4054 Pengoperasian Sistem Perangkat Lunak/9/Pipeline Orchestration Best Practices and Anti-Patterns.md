---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4054 Pengoperasian Sistem Perangkat Lunak]]

> [!cornell] Pipeline Orchestration Best Practices and Anti-Patterns
>
> > ## Questions/Cues
> >
> > - Praktik apa yang membuat retry dan replay aman?
> > - Bagaimana seharusnya kegagalan dan alert ditangani?
> > - Mengapa orchestrator harus tetap "tipis"?
> > - Anti-pattern apa yang sering muncul pada DAG?
> >
> > ## Reference Points
> >
> > - IF4054 Pipelines & Orchestration (Slides 40-52)

> > ### Correctness and Replay
> >
> > Buat setiap task **idempotent**, turunkan input dari **data interval** (bukan "now"), overwrite atau merge partisi, kirim **path dan ID** antar task (bukan payload), dan biarkan raw data **immutable** supaya run mana pun bisa diputar ulang.
> >
> > | Anti-pattern | Mengapa merugikan | Perbaikan |
> > |---|---|---|
> > | Load append-only | Retry menduplikasi baris | Overwrite / merge partisi |
> > | Memakai "now" di task | Rerun memproses data hari ini | Pakai logical date |
> > | Membaca input "latest" | Run mencampur periode | Baca partisi berversi |
> > | Tanggal dan path hard-coded | Tidak bisa backfill atau promote | Parameterisasi |
> >
> > ### Failure Handling and Alerts
> >
> > | Anti-pattern | Mengapa merugikan | Perbaikan |
> > |---|---|---|
> > | Blind retry pada semua hal | Bug data di-retry selamanya | Retry hanya fault transient |
> > | Tanpa timeout | Task menggantung tidak pernah ter-alert | Timeout per task |
> > | Menelan error | Run hijau, data salah | Gagal dengan keras |
> > | Alert di setiap retry | **Alert fatigue** | Alert setelah retry habis |
> > | Sukses dianggap benar | Output kosong ikut dipublikasikan | Cek row count dan freshness |
> >
> > ### Design and Delivery
> >
> > Orchestrator hanya **mengoordinasi**; pekerjaan berat didelegasikan ke Spark, dbt, container, atau warehouse. DAG dijaga kecil, deterministik, dan cepat di-parse (tanpa import berat atau network call saat parse). DAG adalah **kode**: disimpan di Git, di-review lewat pull request, diuji di CI, di-deploy lewat **GitOps**, dengan versi image dan dependensi yang di-pin.
> >
> > | Anti-pattern | Mengapa merugikan | Perbaikan |
> > |---|---|---|
> > | Satu mega-task | Tidak bisa rerun satu langkah | Pecah per batas kegagalan |
> > | Proses berat di worker orchestrator | Orchestrator kelebihan beban | Delegasikan ke engine |
> > | Data di metadata task (XCom) | Metadata DB membengkak | Kirim path dan ID |
> > | Kerja berat saat parse | Scheduler melambat | Top-level code ringan |
> > | Menebak waktu | Celah diam-diam saat terlambat | Data-aware trigger |
> > | Dependensi lintas DAG tersembunyi | Race condition | Deklarasikan dependensi |
> >
> > ### Operate and Secure
> >
> > | Anti-pattern | Mengapa merugikan | Perbaikan |
> > |---|---|---|
> > | Catch-up tanpa batas | Membanjiri sistem sumber | Batas concurrency |
> > | Edit DAG langsung di server | Tanpa review dan rollback | Git, CI, GitOps |
> > | Secret di kode atau log | Kebocoran kredensial | Secrets backend, log masking |
> > | Admin bersama tanpa audit | Tidak ada akuntabilitas | RBAC dan audit log |
> > | Backfill tanpa uji | Data buruk berskala besar | Dry run, verifikasi, notifikasi |
> >
> > ### Temukan Anti-Pattern-nya
> >
> > ```python
> > @dag(schedule="@daily", start_date=datetime(2020, 1, 1), catchup=True)
> > def events():
> >     @task
> >     def load():
> >         day = datetime.now().date()
> >         rows = fetch(day, token="sk-123")
> >         db.insert("events", rows)
> >     load()
> > ```
> >
> > Masalahnya: `catchup=True` dari 2020 memicu **ribuan run**; `datetime.now()` membuat semua run itu mengambil **data hari ini**; `token` **hard-coded**; `insert` polos tidak idempotent; satu task mengerjakan fetch dan load sekaligus; serta tidak ada retry, timeout, maupun alert.

> [!cornell] #### Summary
>
> Pipeline yang sehat bersifat **idempotent** dan berbasis interval, mengklasifikasikan kegagalan, memberi **timeout** dan alert yang bermakna, menjaga orchestrator tetap **tipis**, memperlakukan DAG sebagai kode (Git, CI, **GitOps**), dan diamankan seperti produksi. Anti-pattern khasnya adalah append-only, pemakaian "now", blind retry, mega-task, secret di kode, dan catch-up tanpa batas.

> [!ad-libitum]- Additional Information
>
> #### DAG Integrity Test
> Tes CI paling murah adalah mengimpor semua DAG dan memastikan tidak ada error:
>
> ```python
> from airflow.models import DagBag
>
> def test_dags_import():
>     assert not DagBag(include_examples=False).import_errors
> ```
>
> #### Proyek Eksplorasi Mandiri
> 1. Tulis ulang DAG anti-pattern di atas menjadi versi yang benar dan tambahkan tes CI-nya.
>
> #### Bacaan Lanjutan
> - Dokumentasi Apache Airflow — *Best Practices*.
> - Reis & Housley — *Fundamentals of Data Engineering*, Bab 10.
