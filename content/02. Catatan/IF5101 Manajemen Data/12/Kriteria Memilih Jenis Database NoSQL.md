---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5101 Manajemen Data]]

> [!cornell] Kriteria Memilih Jenis Database NoSQL
>
> > ## Questions/Cues
> >
> > - Faktor apa saja selain query yang harus dipahami?
> > - Kapan memilih **key-value** atau **document**?
> > - Kapan memilih **column family**?
> > - Bagaimana menilai kecocokan **graph database**?
> >
> > ## Reference Points
> >
> > - IF5101 — Choosing A Database For Your Application (Pages 9-15)
> > - Sullivan, D. — *NoSQL for Mere Mortals*, 2015, Chapter 15
>
> > ### Faktor Pertimbangan
> >
> > Query menggerakkan desain model data, tetapi pahami juga: **volume baca dan tulis**, **toleransi data replika tidak konsisten**, **sifat relasi antar-entitas** dan pengaruhnya pada pola query, kebutuhan **availability dan disaster recovery**, kebutuhan **fleksibilitas model data**, serta kebutuhan **latency**.
> >
> > ### Key-Value
> >
> > Cocok untuk **baca-tulis kecil yang sering** dengan model data **sederhana**; query umumnya sebatas mencari nilai berdasarkan key.
> >
> > - Cache data database relasional.
> > - Atribut transien aplikasi web, misalnya keranjang belanja.
> > - Konfigurasi dan data pengguna aplikasi mobile.
> > - Objek besar seperti gambar dan audio.
> >
> > ### Document
> >
> > Dirancang untuk **fleksibilitas**: atribut bervariasi dengan data besar. **Embedded document** berguna untuk denormalisasi, dan kemampuan query lebih baik dari key-value lewat **indexing** dan filter atribut.
> >
> > - Back-end situs dengan baca-tulis tinggi.
> > - Data beratribut variabel seperti produk.
> > - Metadata beragam.
> > - Aplikasi berstruktur JSON.
> > - Aplikasi yang diuntungkan oleh penyematan struktur.
> >
> > ### Column Family
> >
> > Untuk **volume data besar**, kinerja baca-tulis, dan **ketersediaan tinggi**. Bila muat di satu server, pertimbangkan document atau key-value.
> >
> > - Harus selalu bisa menulis.
> > - Tersebar geografis di beberapa data center.
> > - Toleran terhadap inkonsistensi replika sesaat.
> > - Field dinamis.
> > - Potensi data sangat besar (ratusan terabyte).
> >
> > Area penggunaan: analitik keamanan dari log dan trafik jaringan, *big science* (genetik, proteomik), analisis pasar saham, pencarian skala web, dan jejaring sosial.
> >
> > ### Graph
> >
> > Untuk domain berbentuk **jaringan entitas terhubung**. Uji kecocokan: apakah **instance entitas berelasi dengan instance entitas lain**? Contoh: manajemen jaringan dan infrastruktur TI, identity and access management, business process management, rekomendasi produk, jejaring sosial.
> >
> > ```mermaid
> > flowchart TD
> >     A{"Data berupa jaringan relasi?"} -- "ya" --> G["Graph"]
> >     A -- "tidak" --> B{"Volume sangat besar &amp;<br/>selalu bisa tulis?"}
> >     B -- "ya" --> C["Column family"]
> >     B -- "tidak" --> D{"Perlu query atribut /<br/>struktur bervariasi?"}
> >     D -- "ya" --> E["Document"]
> >     D -- "tidak" --> F["Key-value"]
> > ```

> [!cornell] #### Summary
>
> Selain query, timbang **volume**, **toleransi inkonsistensi**, sifat **relasi**, **availability**, **fleksibilitas**, dan **latency**. **Key-value** untuk akses kecil sederhana, **document** untuk atribut fleksibel, **column family** untuk data masif multi-data center, dan **graph** untuk entitas yang saling terhubung.

> [!ad-libitum]- Additional Information
>
> #### Matriks Keputusan
>
> Beri bobot tiap faktor, nilai tiap kandidat 1-5, lalu jumlahkan skor berbobot. Dokumentasikan hasilnya dalam **Architecture Decision Record (ADR)**.
>
> #### Proyek Eksplorasi Mandiri
>
> 1. Pilih database untuk: sesi login, katalog produk, telemetri IoT, dan deteksi fraud ring; beri alasan.
>
> #### Bacaan Lanjutan
>
> - Kaitan: [[Jenis-jenis NoSQL Database]] dan [[Kapan Memakai Column Family dan Studi Kasus Analisis Pelanggan]].
