---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5101 Manajemen Data]]

> [!cornell] Penyebab Masalah Data Quality
>
> > ## Questions/Cues
> >
> > - Apa penyebab masalah data quality dari sisi **kepemimpinan**?
> > - Bagaimana **proses entri data** menimbulkan kesalahan?
> > - Apa penyebab dari **pemrosesan** data?
> > - Apa dampak **field overloading** dan **temporal mismatch**?
> > - Mengapa **patch manual** berbahaya?
> >
> > ## Reference Points
> >
> > - IF5101 — Data Quality (Pages 31-38)
> > - DAMA-DMBOK 2nd Edition, 2017, Chapter 13

> > ### Kepemimpinan
> >
> > Banyak masalah kualitas data berakar pada kurangnya **komitmen organisasi** terhadap data berkualitas tinggi. Komitmen itu sendiri lahir dari lemahnya kepemimpinan, baik dalam bentuk **governance** maupun **manajemen**. Hambatan utamanya: kurangnya kesadaran pimpinan dan staf, tidak adanya pembenaran bisnis untuk perbaikan, instrumen governance yang tidak tepat, dan kesulitan mengukur nilai.
> >
> > ### Proses Entri Data
> >
> > | Penyebab | Dampak |
> > | --- | --- |
> > | **Antarmuka entri tanpa validasi** | Pengguna mengambil jalan pintas: melewati field non-wajib, lupa memperbarui field default |
> > | **Tata letak list** | Urutan nilai di dropdown dapat memicu kesalahan pilih |
> > | **Field overloading** | Field dipakai ulang untuk tujuan bisnis berbeda, tanpa mengubah model data dan UI |
> > | **Pelatihan kurang** | Pemroses yang tidak paham dampak data buruk, atau dinilai dari kecepatan, membuat keputusan tanpa mempertimbangkan kualitas |
> > | **Perubahan aturan bisnis terlambat** | Aturan baru tidak masuk sistem tepat waktu atau tidak menyeluruh |
> > | **Eksekusi proses tidak konsisten** | Data yang dibuat dengan cara berbeda-beda cenderung tidak konsisten |
> >
> > ### Pemrosesan Data
> >
> > | Penyebab | Dampak |
> > | --- | --- |
> > | **Asumsi keliru tentang sumber** | Kesalahan produksi akibat dokumentasi usang atau transfer pengetahuan kurang |
> > | **Aturan usang** | Aturan bisnis berubah tetapi tidak ditinjau berkala |
> > | **Perubahan struktur sumber** | Sistem sumber mengubah struktur tanpa memberi tahu konsumen hilir |
> > | **Kegagalan referential integrity** | Validasi dimatikan demi kinerja respons menimbulkan data tak konsisten |
> > | **Kegagalan uniqueness** | Duplikat tak terdeteksi, agregasi bisa terlalu besar |
> > | **Coding inaccuracies** | Mapping atau aturan pemrosesan salah menghasilkan perhitungan atau relasi keliru |
> > | **Asumsi model data tak didukung data** | Panjang field terlampaui atau data masuk ke key yang salah |
> > | **Field overloading** | Nilai membingungkan, struktur bermasalah, key salah tetapkan |
> > | **Temporal mismatch** | Format tanggal dan waktu berbeda antar sistem, menyebabkan kehilangan data saat sinkronisasi |
> > | **Weak data management** | Master data yang belum matang memilih sumber tidak andal |
> > | **Duplikasi data** | Dari satu sumber menjadi banyak salinan lokal, atau dari banyak sumber |
> >
> > ### Perbaikan yang Menjadi Masalah
> >
> > Perubahan sering dilakukan lewat **patch manual, script, atau perintah langsung** ke database. Umumnya dibuat terburu-buru untuk memperbaiki data darurat, dan berisiko besar menimbulkan kesalahan baru: mengubah lebih banyak data dari yang dibutuhkan atau tidak menerapkan patch ke **seluruh data historis** yang terdampak.

> [!cornell] #### Summary
>
> Masalah kualitas data umumnya berakar pada **kepemimpinan** yang lemah, **proses entri** tanpa kontrol, **pemrosesan** yang mengandung asumsi usang dan perubahan struktur tanpa pemberitahuan, serta **field overloading** dan **temporal mismatch**. Perbaikan darurat lewat patch manual sering menambah masalah baru.

> [!ad-libitum]- Additional Information
>
> #### Pencegahan dengan Constraint
>
> Constraint seperti `NOT NULL`, `UNIQUE`, dan `FOREIGN KEY` mencegah banyak penyebab di atas di level database. Mematikannya demi kinerja sebaiknya hanya sementara, dengan validasi ulang setelahnya.
>
> #### Patch yang Aman
>
> Patch darurat sebaiknya ditulis sebagai **migrasi yang dapat ditinjau**, dijalankan dulu di staging, dan dicatat di sistem tiket.
>
> #### Proyek Eksplorasi Mandiri
>
> 1. Pilih satu penyebab di atas dan rancang kontrol pencegahannya di satu form entri data.
>
> #### Bacaan Lanjutan
>
> - DAMA-DMBOK2, Chapter 13: Common Causes.
