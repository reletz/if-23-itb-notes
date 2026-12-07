---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5101 Manajemen Data]]

> [!cornell] Pedoman Desain Tabel Column Family
>
> > ## Questions/Cues
> >
> > - Mengapa desain dimulai dari **query**?
> > - Apa saja **tujuh pedoman** desain tabel?
> > - Apa itu **valueless column**?
> > - Bagaimana mencegah **hotspotting**?
> > - Kapan struktur kompleks dalam nilai kolom dihindari?
> >
> > ## Reference Points
> >
> > - IF5101 — Column Family Databases (Pages 35-46)
> > - Sullivan, D. — *NoSQL for Mere Mortals*, 2015, Chapter 10
>
> > ### Desain Dimulai dari Query
> >
> > Seperti NoSQL lain, perancangan berangkat dari query yang memberi informasi tentang **entitas, atribut, kriteria query, dan nilai turunan**. Jangan menganggap column family database sama dengan relasional. Ia diimplementasikan sebagai **sparse multidimensional map**, kolomnya dapat berbeda antarbaris dan ditambah secara dinamis, serta **join tidak dipakai** karena data didenormalisasi.
> >
> > ### Tujuh Pedoman
> >
> > 1. **Denormalisasi, bukan join.** Column family database memakai lebih sedikit tabel. Relasi many-to-many yang pada relasional memakai tabel penghubung, di sini ditangkap dengan menduplikasi data.
> > 2. **Manfaatkan valueless column.** Daripada kolom `ProductPurchased1` bernilai `PR_B1839`, jadikan **ID produk sebagai nama kolom**. Keberadaan kolom itu sendiri sudah menyimpan informasi.
> > 3. **Gunakan nama kolom dan nilai kolom untuk menyimpan data.** Laporan produk yang dibeli pelanggan butuh nama produk, jadi simpan ID sebagai nama kolom dan salinan nama produk sebagai nilai. Ini menukar **tambahan storage** dengan **kinerja baca**.
> > 4. **Satu entitas, satu baris.** Seluruh atribut pelanggan atau produk berada pada satu baris, meski jumlah kolom antarbaris berbeda. Karena tulis per baris atomik, pembaruan beberapa kolom berhasil semua atau gagal semua. Menyebar atribut ke banyak tabel tidak disarankan.
> > 5. **Hindari hotspotting pada row key.**
> > 6. **Simpan jumlah versi seperlunya.**
> > 7. **Hindari struktur kompleks dalam nilai kolom.**
> >
> > | Row key (CustomerID) | PR_B1839 | PR_C2201 |
> > | --- | --- | --- |
> > | 123 | Dell Latitude E6410 | |
> > | 287 | | Apple iPhone |
> >
> > ### Hotspotting
> >
> > **Hotspotting** terjadi ketika banyak operasi menumpuk pada sedikit server, sehingga sumber daya klaster lain menganggur. Pencegahannya: **hash** nilai sekuensial yang dihasilkan sistem lain, atau tambahkan **string acak sebagai prefiks**.
> >
> > ```mermaid
> > flowchart TD
> >     S["Row key sekuensial"] --> H["Semua tulis ke satu server (hotspot)"]
> >     S --> X["Hash atau salt prefix"]
> >     X --> B["Tulis tersebar merata"]
> > ```
> >
> > ### Versi Nilai Kolom
> >
> > Timestamp memungkinkan melihat nilai lama dan melakukan **rollback**, tetapi simpan versi hanya sebanyak kebutuhan aplikasi. HBase memungkinkan pengaturan **minimum dan maksimum versi**: versi tidak dihapus bila membuat jumlahnya di bawah minimum, sedangkan versi tertua di atas maksimum dibuang saat **compaction**.
> >
> > ### Struktur Kompleks
> >
> > Objek tertanam lazim di document database, misalnya objek `address` berisi street, city, state, zip. Menyimpannya sebagai satu nilai kolom **mungkin** dilakukan tetapi tidak disarankan tanpa alasan khusus. Dengan **kolom terpisah**, fitur database dapat diterapkan per atribut dan atribut dapat ditempatkan di column family berbeda.

> [!cornell] #### Summary
>
> Rancang tabel dari **query**: **denormalisasi** menggantikan join, **valueless column** dan nama kolom dapat menyimpan data, satu entitas berada di **satu baris** agar atomik, row key harus menghindari **hotspotting** lewat hash atau prefiks acak, versi nilai dibatasi, dan atribut dipecah menjadi **kolom terpisah** alih-alih struktur kompleks.

> [!ad-libitum]- Additional Information
>
> #### Trade-off Salting
>
> Prefiks acak meratakan tulis tetapi membuat **range scan** harus dijalankan pada semua bucket. Alternatifnya *deterministic salt*: `hash(key) % N`, sehingga prefiks bisa dihitung ulang saat membaca satu baris.
>
> #### Proyek Eksplorasi Mandiri
>
> 1. Rancang tabel column family untuk riwayat chat dan tentukan row key yang tidak hotspot.
> 2. Bandingkan sebaran 100 ribu key sekuensial vs ter-hash ke 8 partisi.
>
> #### Bacaan Lanjutan
>
> - HBase Reference Guide: Rowkey Design.
> - Sullivan, D. *NoSQL for Mere Mortals*, Chapter 10.
