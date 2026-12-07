---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5101 Manajemen Data]]

> [!cornell] Latency, Mode Pemrosesan Data, dan Change Data Capture
>
> > ## Questions/Cues
> >
> > - Apa itu **latency** dalam integrasi data?
> > - Apa beda **batch, near-real-time, stream, real-time**?
> > - Apa itu **delta** dan **snapshot**?
> > - Apa beda **asinkron** dan **sinkron**?
> > - Apa tiga teknik **CDC**?
> >
> > ## Reference Points
> >
> > - IF5101 — Data Integration and Interoperability (Pages 23-30)
> > - DAMA-DMBOK 2nd Edition, 2017, Chapter 8
>
> > ### Latency
> >
> > **Latency** adalah selisih waktu antara data dihasilkan di sumber dan **tersedia dipakai** di target. Urutan dari tertinggi ke terendah:
> >
> > ```mermaid
> > flowchart LR
> >     B["Batch<br/>(tertinggi)"] --> N["Near-real-time<br/>event-driven"] --> S["Stream"] --> R["Real-time synchronous<br/>(terendah)"]
> > ```
> >
> > Batch, near-real-time, dan stream bersifat **asinkron**, sedangkan real-time bersifat **sinkron**.
> >
> > ### Batch
> >
> > Data berpindah dalam gumpalan atau file, atas permintaan atau berkala. Isinya berupa seluruh data pada satu titik waktu (**snapshot**) atau hanya yang berubah sejak pengiriman terakhir (**delta**). Latency tinggi, tetapi sangat berguna untuk **volume besar dalam jendela waktu singkat**.
> >
> > ### Near-Real-Time (Event-Driven)
> >
> > Data diproses dalam kumpulan kecil terjadwal sepanjang hari, atau saat **event** terjadi. Latency lebih rendah dan beban sistem sering lebih ringan daripada batch karena tersebar, tetapi biasanya lebih lambat dari real-time sinkron. Proses load target harus memantau **state dan dependensi**, dan data bisa datang **tidak sesuai urutan** yang dibutuhkan.
> >
> > Pada aliran **asinkron**, penyedia data **tidak menunggu acknowledgement**. Sumber tetap berjalan dan tidak ikut mati bila target tidak tersedia. Karena pembaruan tidak seketika, disebut near-real-time.
> >
> > ### Stream Processing
> >
> > Latency rendah untuk meminimalkan waktu respons terhadap event, mungkin memakai SSD atau in-memory database. Butuh **investasi besar**, layak bila organisasi memerlukan perpindahan sangat cepat jarak jauh. Data stream menangkap pembelian barang atau sekuritas, komentar media sosial, dan bacaan sensor. Umumnya **asinkron** dan memakai **massive multi-processing**.
> >
> > ### Real-Time Synchronous
> >
> > Dipakai bila dua dataset harus **selalu sinkron sempurna**. Proses **menunggu konfirmasi** sebelum aktivitas berikutnya. Akibatnya transaksi yang dapat diproses lebih sedikit. State management lebih sederhana karena urutan transaksi jelas, tetapi dapat menimbulkan **blocking** dan menunda transaksi lain.
> >
> > ### Change Data Capture
> >
> > CDC **menghemat bandwidth** dengan hanya menyertakan data yang berubah dalam rentang waktu tertentu. Ia memantau **insert, update, delete** dan meneruskan delta ke konsumen. Tiga teknik berbasis data:
> >
> > 1. Sumber mengisi **timestamp, kode, atau flag** penanda perubahan; proses extract memilih baris berdasarkan penanda itu.
> > 2. Sumber menambahkan **objek dan identifier** yang berubah ke daftar sederhana yang mengendalikan ekstraksi.
> > 3. Sumber **menyalin data berubah** ke objek terpisah sebagai bagian transaksi; objek ini tidak harus berada di dalam DBMS.

> [!cornell] #### Summary
>
> **Latency** menurun dari **batch** (snapshot atau delta) ke **near-real-time**, **stream**, lalu **real-time sinkron** yang menjaga dua dataset selaras dengan risiko blocking. **CDC** hanya mengirim perubahan lewat penanda pada data, daftar identifier, atau salinan data yang berubah.

> [!ad-libitum]- Additional Information
>
> #### Log-based CDC
>
> Selain tiga teknik di atas, membaca **transaction log** (lihat [[Proses Umum Operasional Database]]) tidak membebani query sumber dan menangkap delete.
>
> #### Delivery Semantics
>
> Sistem asinkron memiliki jaminan *at-most-once*, *at-least-once*, atau *exactly-once*. Dengan at-least-once, konsumen harus **idempoten**.
>
> #### Proyek Eksplorasi Mandiri
>
> 1. Implementasikan CDC berbasis kolom `updated_at`, lalu tunjukkan mengapa hard delete terlewat.
>
> #### Bacaan Lanjutan
>
> - Akidau et al. *Streaming Systems*.
