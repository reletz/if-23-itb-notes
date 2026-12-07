---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5101 Manajemen Data]]

> [!cornell] Keunggulan Graph Database
>
> > ## Questions/Cues
> >
> > - Mengapa graph database lebih cepat untuk query relasi?
> > - Bagaimana relasi **many-to-many** dimodelkan?
> > - Contoh kasus apa yang menyulitkan relasional?
> > - Apa manfaat banyak tipe relasi antar-entitas?
> >
> > ## Reference Points
> >
> > - IF5101 — Graph Databases (Pages 10-13)
> > - Sullivan, D. — *NoSQL for Mere Mortals*, 2015, Chapter 12
>
> > ### Query Lebih Cepat karena Tanpa Join
> >
> > Relasi mahasiswa dan mata kuliah pada database relasional membutuhkan tabel `Student`, `Course`, dan tabel penghubung. Untuk menjawab query, database harus melakukan **join**. Pada graph database, cukup **mengikuti edge** dari vertex ke vertex, operasi yang jauh lebih sederhana dan cepat.
> >
> > ```mermaid
> > flowchart LR
> >     S1["Student: Ana"] -- enrolled_in --> C1["Course: IF5101"]
> >     S2["Student: Budi"] -- enrolled_in --> C1
> >     S1 -- enrolled_in --> C2["Course: IF4020"]
> > ```
> >
> > Contoh lain: mencari **Patient Zero** dalam data penularan. Bila data kontak disimpan relasional dan penelusuran dimulai dari Patient A, setiap langkah mundur membutuhkan self-join tambahan, padahal kedalaman rantainya tidak diketahui. Pada graph, ini sekadar penelusuran edge.
> >
> > ### Pemodelan Lebih Sederhana
> >
> > Relasi **many-to-many** pada relasional memerlukan **tabel perantara**. Pada graph, relasi itu langsung menjadi edge sehingga model mirip dengan gambar di papan tulis.
> >
> > ### Banyak Relasi antar-Entitas
> >
> > Graph dapat memodelkan **beberapa tipe relasi** sekaligus, bahkan antara pasangan vertex yang sama. Dua orang bisa sekaligus berteman, rekan kerja, dan saling mengikuti, masing-masing dengan edge bertipe dan berproperti sendiri tanpa menambah skema tabel.
> >
> > | Aspek | Relasional | Graph |
> > | --- | --- | --- |
> > | Menelusuri relasi | Join antar tabel | Ikuti edge |
> > | Many-to-many | Tabel perantara | Edge langsung |
> > | Tipe relasi baru | Ubah skema | Tambah tipe edge |

> [!cornell] #### Summary
>
> Graph database unggul karena **menggantikan join dengan penelusuran edge**, memodelkan **many-to-many** tanpa tabel perantara, dan menampung **banyak tipe relasi** antar-entitas. Kasus seperti pencarian **Patient Zero** menunjukkan keunggulan pada rantai relasi yang dalam.

> [!ad-libitum]- Additional Information
>
> #### Index-free Adjacency
>
> Graph database *native* menyimpan pointer langsung dari node ke tetangganya, sehingga biaya satu hop bergantung pada derajat node, bukan ukuran total data.
>
> #### Padanan di SQL
>
> SQL bisa menelusuri hierarki dengan **recursive CTE** (`WITH RECURSIVE`), dan standar **SQL:2023** menambahkan **SQL/PGQ** untuk query property graph.
>
> #### Proyek Eksplorasi Mandiri
>
> 1. Tulis query pencarian kontak sampai 5 hop dalam SQL rekursif dan Cypher, lalu bandingkan.
>
> #### Bacaan Lanjutan
>
> - Neo4j: *Concepts — Relational to Graph*.
