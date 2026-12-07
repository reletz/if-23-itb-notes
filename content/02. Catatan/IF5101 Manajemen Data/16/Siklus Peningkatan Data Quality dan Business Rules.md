---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5101 Manajemen Data]]

> [!cornell] Siklus Peningkatan Data Quality dan Business Rules
>
> > ## Questions/Cues
> >
> > - Apa dasar pendekatan peningkatan kualitas data?
> > - Apa empat tahap **PDCA**?
> > - Apa itu **business rule** data quality?
> > - Jenis aturan apa saja yang umum?
> >
> > ## Reference Points
> >
> > - IF5101 — Data Quality (Pages 27-30)
> > - DAMA-DMBOK 2nd Edition, 2017, Chapter 13

> > ### Data sebagai Produk Proses
> >
> > Sebagian besar pendekatan peningkatan kualitas data berasal dari teknik perbaikan kualitas produk fisik. Data dipandang sebagai **produk dari serangkaian proses**. Untuk memperbaikinya, kita harus menilai hubungan **input dan output**: memastikan input memenuhi syarat proses dan output sesuai harapan.
> >
> > Pendekatan umumnya adalah siklus **Shewhart/Deming** (PDCA):
> >
> > | Tahap | Kegiatan |
> > | --- | --- |
> > | **Plan** | Menilai ruang lingkup, dampak, dan prioritas isu yang diketahui; mengevaluasi alternatif penanganannya |
> > | **Do** | Menangani akar masalah dan memastikan kualitas data memenuhi persyaratan bisnis |
> > | **Check** | Memantau kualitas data sesuai metrik yang disepakati, dengan pemantauan berkelanjutan |
> > | **Act** | Menangani isu yang muncul; siklus dimulai ulang saat penyebab isu sudah terkendali dan solusi diusulkan |
> >
> > ```mermaid
> > flowchart LR
> >     PL["Plan"] --> DO["Do"] --> CH["Check"] --> AC["Act"] --> PL
> > ```
> >
> > ### Business Rules
> >
> > **Aturan bisnis data quality** menjelaskan bagaimana data harus ada agar berguna dan dapat dipakai dalam organisasi.
> >
> > | Jenis | Inti |
> > | --- | --- |
> > | **Definitional conformance** | Pemahaman yang sama atas definisi data diterapkan konsisten dalam proses |
> > | **Value presence / completeness** | Aturan kapan nilai kosong diterima atau tidak |
> > | **Format compliance** | Pola nilai, misal format nomor telepon |
> > | **Value domain membership** | Nilai harus berasal dari daftar nilai yang didefinisikan |
> > | **Range conformance** | Nilai numerik, leksikografis, atau waktu harus dalam rentang |
> > | **Mapping conformance** | Nilai harus sesuai dengan domain lain yang setara melalui pemetaan |
> > | **Consistency rules** | Relasi antar atribut bergantung pada nilai aktualnya |
> > | **Accuracy verification** | Membandingkan nilai dengan sumber terverifikasi |
> > | **Uniqueness verification** | Hanya satu record untuk setiap objek dunia nyata |
> > | **Timeliness validation** | Data tersedia dan dapat diakses sesuai harapan |
> >
> > ### Contoh Aturan
> >
> > - *"Kode pos harus diisi"* adalah aturan **value presence**.
> > - *"Jenis kelamin harus L atau P"* adalah aturan **value domain membership**.
> > - *"Tanggal lulus tidak boleh sebelum tanggal masuk"* adalah aturan **consistency**.

> [!cornell] #### Summary
>
> Peningkatan kualitas data mengikuti siklus **Plan–Do–Check–Act** yang memperlakukan data sebagai hasil proses. **Business rules** menyatakan syarat data agar berguna: definisi, kelengkapan, format, domain, rentang, pemetaan, konsistensi, akurasi, keunikan, dan ketepatan waktu.

> [!ad-libitum]- Additional Information
>
> #### Aturan sebagai Kontrak
>
> Aturan bisnis yang didokumentasikan dapat menjadi **kontrak data** antara produsen dan konsumen. Dengan kontrak tertulis, tim sumber tahu apa yang diharapkan sebelum mengubah sistemnya.
>
> #### Proyek Eksplorasi Mandiri
>
> 1. Tulis sepuluh business rule untuk tabel `pembayaran_ukt` dan klasifikasikan tiap rule ke jenisnya.
>
> #### Bacaan Lanjutan
>
> - Deming, W. E. *Out of the Crisis*.
> - Kaitan: [[Dimensi Data Quality dan Kerangka Pengukurannya]].
