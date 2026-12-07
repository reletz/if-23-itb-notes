---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5101 Manajemen Data]]

> [!cornell] Media Penyimpanan Data dan Database Environments
>
> > ## Questions/Cues
> >
> > - Apa itu **SAN**?
> > - Kapan memakai **in-memory** atau **columnar**?
> > - Apa keunggulan **flash memory**?
> > - Apa saja **database environment** dan fungsinya?
> >
> > ## Reference Points
> >
> > - IF5101 — Data Storage and Operations (Pages 26-30)
> > - DAMA-DMBOK 2nd Edition, 2017, Chapter 6
>
> > ### Media Penyimpanan
> >
> > | Media | Ciri |
> > | --- | --- |
> > | **Disk dan SAN** | Disk menyimpan persisten secara stabil. Disk array dapat dihimpun menjadi **Storage Area Network**, jaringan perangkat penyimpanan yang diakses banyak server sebagai *shared pool*, seolah disk lokal |
> > | **In-Memory Database (IMDB)** | Dimuat dari penyimpanan permanen ke memori volatil saat dinyalakan; seluruh pemrosesan di memori sehingga lebih cepat. Optimal bila sebagian besar/seluruh data muat di memori |
> > | **Columnar compression** | Untuk data bernilai sangat berulang. Misalnya nama *state* disimpan sebagai pointer ke tabel state, sehingga tabel utama jauh lebih kecil dan I/O berkurang |
> > | **Flash memory (SSD)** | Menggabungkan kecepatan akses memori dengan persistensi disk |
> >
> > ### Database Environments
> >
> > - **Production**: tempat seluruh proses bisnis berjalan, environment "nyata" dari sudut bisnis.
> > - **Pre-production**: untuk mengembangkan dan menguji perubahan sebelum masuk produksi. Konfigurasinya harus **sangat mirip produksi** agar masalah terdeteksi.
> >
> > | Environment | Fungsi |
> > | --- | --- |
> > | **Development** | Developer membuat dan menguji kode di lingkungan terpisah, lalu digabung di QA untuk integration testing. Patch dan update pertama kali diterapkan di sini |
> > | **Test** | QA, integration testing, user acceptance testing (UAT), dan kadang stress/performance testing |
> > | **Sandbox / experimental** | Koneksi **read-only** ke data produksi, dapat dikelola pengguna; untuk eksperimen, uji hipotesis, atau menggabungkan data produksi dengan data tambahan |
> >
> > ```mermaid
> > flowchart LR
> >     D["Development"] --> T["Test / QA / UAT"] --> P["Production"]
> >     P -. "read-only" .-> S["Sandbox"]
> > ```

> [!cornell] #### Summary
>
> Pilihan media meliputi **disk/SAN**, **in-memory database**, **columnar compression**, dan **flash/SSD** dengan trade-off kecepatan dan persistensi. Perubahan melewati **development** dan **test** (pre-production yang mirip produksi) sebelum ke **production**, sementara **sandbox** memberi ruang eksperimen read-only.

> [!ad-libitum]- Additional Information
>
> #### Hierarki Penyimpanan
>
> Data *hot* di memori atau NVMe, *warm* di SSD, *cold* di HDD atau object storage. Kebijakan **tiering** memindahkannya otomatis berdasarkan umur dan akses.
>
> #### Data Produksi di Non-Produksi
>
> Salinan data produksi harus melalui **masking** sebelum dipakai di development atau test. Lihat [[Enkripsi, Obfuscation, dan Data Masking]].
>
> #### Proyek Eksplorasi Mandiri
>
> 1. Bandingkan ukuran file CSV dan Parquet untuk kolom bernilai berulang.
>
> #### Bacaan Lanjutan
>
> - Abadi et al. *Column-Stores vs. Row-Stores*, SIGMOD 2008.
