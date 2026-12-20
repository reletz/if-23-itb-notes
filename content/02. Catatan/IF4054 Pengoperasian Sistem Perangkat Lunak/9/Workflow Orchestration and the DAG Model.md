---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4054 Pengoperasian Sistem Perangkat Lunak]]

> [!cornell] Workflow Orchestration and the DAG Model
>
> > ## Questions/Cues
> >
> > - Mengapa skrip cron tidak cukup untuk menjalankan data pipeline?
> > - Kemampuan apa yang ditambahkan oleh sebuah orchestrator?
> > - Mengapa pipeline dimodelkan sebagai DAG?
> > - Apa akibatnya jika graf dependensi memiliki siklus?
> >
> > ## Reference Points
> >
> > - IF4054 Pipelines & Orchestration (Slides 3-8)

> > ### Masalah Cron: Gagal Diam-diam
> >
> > Banyak pipeline lahir sebagai kumpulan skrip yang dijadwalkan dengan **cron**, misalnya ekstrak jam 01:00 dan transformasi jam 02:00 dengan harapan langkah pertama sudah selesai. Cron hanya tahu **waktu**, tidak tahu **dependensi**, sehingga muncul empat gejala klasik:
> >
> > - Langkah 2 mulai sebelum langkah 1 selesai.
> > - Kegagalan pada 02:00 baru diketahui pukul 09:00 oleh pengguna.
> > - Tidak ada yang tahu data hari mana yang hilang.
> > - Menjalankan ulang berarti mengedit skrip secara manual.
> >
> > ### Apa yang Ditambahkan Orchestrator
> >
> > **Orchestrator** adalah lapisan koordinasi yang memahami hubungan antar pekerjaan:
> >
> > - **Dependencies** — B hanya dijalankan setelah A sukses.
> > - **Schedules** yang terikat pada **periode data**, bukan tebakan jam dinding.
> > - **Retries, timeouts, dan failure alerts**.
> > - **Riwayat** setiap run beserta state-nya.
> > - **Backfill** — menjalankan ulang periode lampau sesuai kebutuhan.
> >
> > ### Pipeline sebagai DAG
> >
> > Pipeline dimodelkan sebagai **DAG (Directed Acyclic Graph)**: simpul adalah task, sisi berarah adalah dependensi. Contoh dari slide, setelah PII di-mask alur bercabang ke transformasi dan audit log.
> >
> > ```mermaid
> > flowchart LR
> >     A["Ingest events"] --> B["Validate"] --> C["Mask PII"]
> >     C --> D["Transform"] --> E["Publish"]
> >     C --> F["Audit log"]
> > ```
> >
> > ### Mengapa Harus Asiklik
> >
> > Siklus berarti sebuah task **menunggu dirinya sendiri**. Tanpa siklus selalu ada urutan eksekusi valid (**topological order**), dan cabang yang saling independen dapat berjalan **paralel**. Pengulangan sepanjang waktu (setiap hari, setiap jam) ditangani oleh **schedule**, bukan dengan sisi balik di graf.
> >
> > Latihan dari slide: A butuh output B, B butuh output C, dan C butuh output A. Ini bukan DAG karena tidak ada task yang bisa mulai. Solusinya adalah memutus siklus, misalnya salah satu task membaca **hasil interval sebelumnya** (bukan hasil run yang sama), atau memecah task menjadi dua tahap sehingga bagian yang tidak bergantung bisa dijalankan lebih dulu.

> [!cornell] #### Summary
>
> Skrip cron hanya mengenal waktu sehingga kegagalan terjadi **diam-diam** dan sulit dipulihkan. **Orchestrator** menambahkan **dependensi**, jadwal berbasis periode data, **retry**, alert, riwayat state, dan **backfill**. Pipeline dimodelkan sebagai **DAG** agar selalu ada **urutan topologis** dan cabang independen bisa paralel; pengulangan berkala menjadi urusan **schedule**, bukan siklus di graf.

> [!ad-libitum]- Additional Information
>
> #### Topological Sort
>
> Algoritma **Kahn** memilih simpul dengan in-degree nol, menjalankannya, lalu mengurangi in-degree tetangganya. Jika masih ada simpul tersisa tetapi tidak ada yang in-degree-nya nol, graf mengandung siklus. Inilah yang diperiksa orchestrator saat mem-parse DAG.
>
> #### Proyek Eksplorasi Mandiri
> 1. Tulis pipeline tiga langkah dengan cron, matikan langkah pertama secara sengaja, lalu catat berapa lama sampai masalahnya terlihat.
> 2. Implementasikan topological sort kecil yang menolak DAG bersiklus.
>
> #### Bacaan Lanjutan
> - Reis & Housley — *Fundamentals of Data Engineering*, bab orchestration.
> - Dokumentasi Apache Airflow — *Core Concepts: DAGs*.
