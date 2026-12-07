---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5101 Manajemen Data]]

> [!cornell] Tips Desain Graph Database dan Studi Kasus Optimasi Rute
>
> > ## Questions/Cues
> >
> > - Bagaimana **indeks** membantu graph database?
> > - Kapan edge berarah atau tak berarah?
> > - Mengapa **cycle** dan **skalabilitas** perlu diperhatikan?
> > - Bagaimana mencari rute termurah dengan **batas waktu**?
> >
> > ## Reference Points
> >
> > - IF5101 — Graph Databases (Pages 53-61)
> > - Sullivan, D. — *NoSQL for Mere Mortals*, 2015, Chapter 14
>
> > ### Tips dan Jebakan
> >
> > - **Gunakan indeks.** Neo4j menyediakan `CREATE INDEX`; query processor Cypher otomatis memakainya untuk mempercepat operasi `WHERE` dan `IN`.
> > - **Pilih tipe edge yang tepat.** **Undirected** untuk relasi simetris, **directed** untuk tak simetris. Edge tanpa properti hemat storage, sedangkan edge dengan banyak properti atau nilai besar (misal BLOB) memakan storage signifikan.
> > - **Waspadai cycle.** Cycle adalah path yang kembali ke asalnya (A-B-C-D-E-F-A). Traversal yang tidak memperhitungkannya dapat bermasalah.
> > - **Pikirkan skalabilitas.** Sistem saat itu sanggup jutaan vertex dan edge pada satu server. Pertimbangkan pertumbuhan node/edge, jumlah pengguna, dan ukuran properti. Bila tidak cukup, pilihannya **vertical scaling** atau database yang dapat berskala horizontal seperti **Titan**. Pertimbangkan pula algoritma analisisnya.
> >
> > ### Studi Kasus: Optimasi Rute TGTS
> >
> > Klien TGTS mengirim paket dari pabrik ke pusat distribusi lalu ke pelanggan, dengan dua metode:
> >
> > | Metode | Alur | Sifat |
> > | --- | --- | --- |
> > | Reguler | Pabrik → (darat) bandara hub → (udara) pusat distribusi → (darat) pelanggan | Lebih murah |
> > | Rush | Pabrik → (darat) bandara regional → (udara) bandara regional dekat pelanggan | Lebih mahal, demi tenggat |
> >
> > Analis menemukan klien hanya memakai **sebagian kecil** rute yang mungkin. **Dijkstra** dipakai untuk mencari jalur biaya terendah antar semua lokasi, tetapi itu belum menjawab kendala waktu. Maka edge menyimpan dua properti: **biaya** dan **waktu rata-rata**. Edge tanpa data historis waktunya diestimasi dari rute antar fasilitas sejenis.
> >
> > ### Algoritma Biaya Termurah dengan Batas Waktu
> >
> > Hasil jalur terpendek (total biaya dan waktu) disimpan. Bila jalur termurah melampaui tenggat, dipakai algoritma sendiri dengan masukan fasilitas awal, tujuan, dan waktu tersedia.
> >
> > ```mermaid
> > flowchart TD
> >     A["Ambil path termurah dari daftar"] --> B["Perluas ke fasilitas tetangga,<br/>akumulasi biaya &amp; waktu"]
> >     B --> C{"Waktu melebihi batas?"}
> >     C -- "ya" --> D["Buang path"]
> >     C -- "tidak" --> E["Masukkan ke daftar<br/>terurut berdasar biaya"]
> >     D --> A
> >     E --> F{"Mencapai tujuan?"}
> >     F -- "ya" --> G["Output path termurah<br/>yang memenuhi waktu"]
> >     F -- "tidak" --> A
> > ```
> >
> > Pelajarannya: algoritma mapan menjadi fondasi, tetapi kadang perlu **variasi** untuk kebutuhan spesifik.

> [!cornell] #### Summary
>
> Praktik baik: pakai **indeks**, pilih arah dan bobot edge yang hemat, tangani **cycle**, dan rencanakan **skalabilitas**. Pada kasus TGTS, **Dijkstra** menemukan jalur termurah, lalu algoritma modifikasi yang menyimpan **biaya dan waktu** pada edge mencari rute termurah dalam **batas waktu**.

> [!ad-libitum]- Additional Information
>
> #### Constrained Shortest Path
>
> Masalah ini dikenal sebagai *resource-constrained shortest path* yang secara umum **NP-hard**. Solusi eksaknya memakai *label-setting*: tiap vertex menyimpan beberapa label (biaya, waktu) yang tidak saling mendominasi. Menghentikan saat tujuan **di-pop** dari antrean (bukan saat pertama ditemukan) menjamin optimalitas.
>
> #### Penerus Titan
>
> Titan sudah tidak dikembangkan; penerusnya **JanusGraph**.
>
> #### Proyek Eksplorasi Mandiri
>
> 1. Implementasikan algoritma di atas dengan `heapq` pada 10 fasilitas fiktif.
>
> #### Bacaan Lanjutan
>
> - Neo4j Graph Data Science: Path Finding.
