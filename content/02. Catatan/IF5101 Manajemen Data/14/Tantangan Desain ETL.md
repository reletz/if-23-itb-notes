---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5101 Manajemen Data]]

> [!cornell] Tantangan Desain ETL
>
> > ## Questions/Cues
> >
> > - Apa dampak **variasi data**?
> > - Mengapa **keunikan key** menjadi masalah?
> > - Bagaimana meningkatkan **kinerja load**?
> > - Apa tiga jenis **paralelisme**?
> > - Bagaimana menangani **failure recovery**?
> >
> > ## Reference Points
> >
> > - IF5101 — Data Integration and Interoperability (Pages 15-20)
> > - DAMA-DMBOK 2nd Edition, 2017, Chapter 8
>
> > ### Variasi Data
> >
> > Rentang nilai atau kualitas data operasional bisa **melampaui perkiraan** perancang, apalagi warehouse dirakit dari beragam sumber. Analisis desain harus memastikan **skalabilitas** sepanjang masa pakai, termasuk volume yang harus diproses sesuai SLA. **Data profiling** pada sumber mengungkap kondisi yang harus ditangani aturan transformasi.
> >
> > ### Keunikan Key
> >
> > Key mengikat seluruh database relasional. Dengan banyak sumber, pelanggan yang sama bisa diidentifikasi dengan **nomor jaminan sosial** di satu sumber, **nomor telepon** di sumber lain, dan **surrogate key** di sumber ketiga, padahal target mungkin menuntut **satu dimensi** pelanggan terkonsolidasi.
> >
> > ### Kinerja
> >
> > Bagian paling lambat biasanya **load**, karena database mengurus concurrency, integritas, dan indeks. Cara mempercepat:
> >
> > - Matikan **integrity checking** dan **trigger** selama load.
> > - **Drop indeks** sebelum load, buat ulang sesudahnya.
> > - Bangkitkan **ID di layer ETL**, bukan di database.
> > - Tentukan di layer ETL operasi insert/update/delete, dan mana yang lewat API.
> > - Jaga **ukuran partisi seimbang**.
> > - Gunakan **bulk load**, paralel bila bisa.
> >
> > Tantangan lain: sebagian operasi mengandung trade-off, banyaknya **dependensi antar job** (B menunggu A), dan data tersebar di beberapa database yang diproses **sekuensial**.
> >
> > ### Paralelisme
> >
> > | Jenis | Cara | Contoh |
> > | --- | --- | --- |
> > | **Data** | Memecah satu file sekuensial menjadi file kecil untuk akses paralel | File besar dibagi 8 potongan |
> > | **Pipeline** | Beberapa komponen berjalan bersamaan pada **stream yang sama** | Lookup record 1 saat record 2 dijumlahkan fieldnya |
> > | **Component** | Beberapa proses pada **stream berbeda** dalam satu job | Mengurutkan satu file sambil de-dup file lain |
> >
> > ```mermaid
> > flowchart LR
> >     subgraph Data
> >         F["File"] --> P1["Bagian 1"]
> >         F --> P2["Bagian 2"]
> >     end
> >     subgraph Pipeline
> >         R1["Extract"] --> R2["Lookup"] --> R3["Load"]
> >     end
> > ```
> >
> > ### Failure Recovery
> >
> > Proses ETL besar dipecah menjadi potongan sekuensial atau paralel. Tiap baris diberi **`row_id`** dan tiap potongan proses **`run_id`**, sehingga saat gagal dapat di-**rollback** dan dijalankan ulang hanya bagian itu. Gunakan juga **checkpoint** setelah fase tertentu: tulis semuanya ke disk, bersihkan file sementara, dan catat state.

> [!cornell] #### Summary
>
> Desain ETL harus mengantisipasi **variasi data** (lewat profiling), **konflik key** antar sumber, **kinerja load** (nonaktifkan constraint dan indeks, bulk load), **paralelisme** data, pipeline, dan component, serta **pemulihan** dengan `row_id`, `run_id`, dan checkpoint.

> [!ad-libitum]- Additional Information
>
> #### Idempotensi
>
> Rancang job agar aman diulang: pakai **upsert/MERGE** atau pola *delete-and-insert* per partisi.
>
> #### Hati-hati Mematikan Constraint
>
> Setelah constraint diaktifkan lagi, validasi seluruh data yang dimuat. Pada sistem yang sedang melayani pengguna, lebih aman memuat ke tabel staging lalu menukar partisi.
>
> #### Proyek Eksplorasi Mandiri
>
> 1. Ukur waktu load 1 juta baris di PostgreSQL: `INSERT` satuan vs `COPY`, dengan dan tanpa indeks.
>
> #### Bacaan Lanjutan
>
> - Dokumentasi Apache Airflow: Tasks dan retries.
