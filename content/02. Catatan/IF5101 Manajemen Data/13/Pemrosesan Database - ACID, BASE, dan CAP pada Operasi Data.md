---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5101 Manajemen Data]]

> [!cornell] Pemrosesan Database - ACID, BASE, dan CAP pada Operasi Data
>
> > ## Questions/Cues
> >
> > - Apa arti tiap huruf **ACID**?
> > - Mengapa **BASE** muncul?
> > - Apa perbandingan ACID dan BASE?
> > - Apa isi **CAP Theorem**?
> >
> > ## Reference Points
> >
> > - IF5101 — Data Storage and Operations (Pages 22-25)
> > - DAMA-DMBOK 2nd Edition, 2017, Chapter 6
>
> > ### ACID
> >
> > Batasan untuk mencapai keandalan transaksi:
> >
> > | Sifat | Arti |
> > | --- | --- |
> > | **Atomicity** | Seluruh operasi dilakukan atau tidak sama sekali; satu bagian gagal berarti seluruh transaksi gagal |
> > | **Consistency** | Transaksi memenuhi semua aturan sistem setiap saat; transaksi setengah jadi dibatalkan |
> > | **Isolation** | Tiap transaksi berdiri sendiri |
> > | **Durability** | Setelah selesai, transaksi tidak dapat dibatalkan |
> >
> > ### BASE
> >
> > Lonjakan volume dan variasi data, penyimpanan data tak terstruktur, beban baca-optimal, serta kebutuhan fleksibilitas skala, desain, biaya, dan disaster recovery melahirkan kebalikan ACID:
> >
> > - **Basically Available**: sistem menjamin tingkat ketersediaan meski ada node gagal; data bisa basi tetapi tetap merespons.
> > - **Soft state**: data terus berubah; respons tidak dijamin mutakhir.
> > - **Eventual consistency**: data akhirnya konsisten di semua node, tetapi tidak tiap saat.
> >
> > ### ACID vs BASE
> >
> > | Item | ACID | BASE |
> > | --- | --- | --- |
> > | Struktur data | Skema dan tabel harus ada, kolom bertipe | Dinamis, disesuaikan saat berjalan, menampung data berbeda-beda |
> > | Konsistensi | Strong tersedia | Strong, eventual, atau none |
> > | Fokus pemrosesan | Transaksional; row/column | Key-value dan wide-column store |
> > | Sejarah | Penyimpanan aplikasi 1970-an | Penyimpanan tak terstruktur 2000-an |
> > | Scaling | Bergantung produk | Otomatis menyebar ke commodity server |
> > | Asal | Campuran | Open-source |
> > | Transaksi | Ya | Mungkin |
> >
> > ### CAP Theorem
> >
> > Sistem terdistribusi harus menimbang:
> >
> > - **Consistency**: sistem beroperasi sesuai rancangan dan harapan setiap saat.
> > - **Availability**: tersedia saat diminta dan merespons tiap permintaan.
> > - **Partition tolerance**: tetap beroperasi saat ada kehilangan data atau kegagalan sebagian.
> >
> > Teorema menyatakan **paling banyak dua dari tiga** dapat dimiliki sistem berbagi data.
> >
> > ```mermaid
> > flowchart TD
> >     C["Consistency"] --- A["Availability"]
> >     A --- P["Partition tolerance"]
> >     P --- C
> > ```

> [!cornell] #### Summary
>
> **ACID** (atomicity, consistency, isolation, durability) mengutamakan keandalan transaksi; **BASE** (basically available, soft state, eventual consistency) mengutamakan ketersediaan dan skala. **CAP Theorem** menyatakan sistem terdistribusi hanya dapat memenuhi **paling banyak dua** dari consistency, availability, dan partition tolerance.

> [!ad-libitum]- Additional Information
>
> #### Membaca CAP dengan Benar
>
> Partisi jaringan tidak bisa dihindari, jadi pilihan praktisnya **C atau A saat partisi terjadi**. **PACELC** menambahkan: saat normal pun ada trade-off *latency* vs *consistency*. Huruf C pada CAP berarti *linearizability*, berbeda dengan C pada ACID yang berarti menjaga constraint.
>
> #### Proyek Eksplorasi Mandiri
>
> 1. Uji isolation level PostgreSQL (`read committed` vs `serializable`) dengan dua sesi paralel.
>
> #### Bacaan Lanjutan
>
> - Brewer, E. *CAP Twelve Years Later*.
> - Kaitan: [[BASE dan CAP Theorem]].
