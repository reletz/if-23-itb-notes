---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5101 Manajemen Data]]

> [!cornell] Perancangan dan Querying Graph Database
>
> > ## Questions/Cues
> >
> > - Masalah apa yang cocok untuk graph database?
> > - Apa **langkah awal** mendesain graph database?
> > - Kapan dua edge berarah dapat digabung?
> > - Apa beda **Cypher** dan **Gremlin**?
> >
> > ## Reference Points
> >
> > - IF5101 — Graph Databases (Pages 37-52)
> > - Sullivan, D. — *NoSQL for Mere Mortals*, 2015, Chapter 13
>
> > ### Kapan Cocok
> >
> > Graph database cocok untuk domain yang mudah dinyatakan sebagai **entitas dan relasi**, dari protein sampai planet. Query khasnya: mengidentifikasi relasi dua entitas, properti bersama edge dari suatu node, agregat properti edge, dan agregat properti node.
> >
> > ### Contoh: Jejaring Sosial Developer NoSQL
> >
> > Fitur: bergabung/keluar, mengikuti developer lain, bertanya kepada ahli, saran koneksi berdasar minat, dan peringkat anggota. Mulai dari dua entitas:
> >
> > - **Developer**: nama, lokasi, database NoSQL yang dipakai, lama pengalaman, bidang minat.
> > - **Post**: tanggal, kata kunci topik, tipe (question, tip, news), judul, isi.
> >
> > Ada empat kombinasi relasi: developer-developer (misal **follows**), developer-post, post-developer, dan post-post. Karena *created* dan *created by* selalu saling mengimplikasikan, cukup **satu edge** (boleh tak berarah) daripada dua edge berarah.
> >
> > ### Queries Drive Design
> >
> > Tidak ada satu model graph yang benar untuk semua masalah. Mulai dari query domain, lalu petakan ke query graph atas vertex, edge, dan ukuran seperti **centrality** dan **betweenness**.
> >
> > ```mermaid
> > flowchart LR
> >     A["1. Identifikasi query"] --> B["2. Identifikasi entitas"]
> >     B --> C["3. Identifikasi relasi"]
> >     C --> D["4. Petakan query domain<br/>ke query graph &amp; algoritma"]
> > ```
> >
> > ### Cypher: Deklaratif
> >
> > Bahasa query **Neo4j** yang mirip SQL; kita menyatakan **kriteria** vertex dan edge.
> >
> > ```cypher
> > CREATE (robert:Developer {name: 'Robert Smith'})
> > CREATE (andrea:Developer {name: 'Andrea Wilson'})
> > CREATE (charles:Developer {name: 'Charles Vita'})
> > CREATE (robert)-[:FOLLOWS]->(andrea)
> > CREATE (andrea)-[:FOLLOWS]->(charles)
> >
> > MATCH (developer:Developer) RETURN developer
> > MATCH (robert:Developer {name: 'Robert Smith'})--(developer:Developer)
> > RETURN developer
> > ```
> >
> > Cypher juga memiliki `WHERE`, `ORDER BY`, `LIMIT`, `UNION`, `COUNT`, `DISTINCT`, `SUM`, dan `AVG`.
> >
> > ### Gremlin: Traversal
> >
> > Gremlin (Apache TinkerPop) menelusuri graph dan menguji tiap vertex yang dikunjungi.
> >
> > ```groovy
> > v = G.v(1)
> > v.outE        // [1-follows-2], [1-follows-5]
> > v2 = G.v(2)
> > v2.outE       // [2-follows-3], [2-follows-4], [2-follows-6]
> > ```
> >
> > | Istilah | Arti |
> > | --- | --- |
> > | `outE` / `inE` / `bothE` | Edge keluar / masuk / keduanya dari vertex |
> > | `outV` / `inV` / `bothV` | Vertex asal / tujuan / keduanya dari edge |
> >
> > Traversal dapat dilakukan secara **depth-first** (sedalam mungkin dulu) atau **breadth-first** (semua tetangga dulu).

> [!cornell] #### Summary
>
> Desain graph database dimulai dari **query**, lalu **entitas** dan **relasi**, kemudian dipetakan ke algoritma graph; relasi yang saling mengimplikasikan cukup satu edge. **Cypher** bersifat deklaratif (Neo4j), sedangkan **Gremlin** berbasis **traversal** dengan DFS atau BFS.

> [!ad-libitum]- Additional Information
>
> #### Catatan Sintaks
>
> Slide menulis `[FOLLOWS]`, yang di Cypher berarti *variabel* bernama FOLLOWS; tipe relasi ditulis `[:FOLLOWS]`. Sintaks `G.v(1)` adalah TinkerPop 2; TinkerPop 3 memakai `g.V(1).outE()`.
>
> #### GQL
>
> Tahun 2024 terbit standar **ISO GQL**, bahasa query property graph yang banyak dipengaruhi Cypher.
>
> #### Proyek Eksplorasi Mandiri
>
> 1. Buat graph developer di Neo4j Sandbox dan tulis query rekomendasi *friend of friend*.
>
> #### Bacaan Lanjutan
>
> - Neo4j Cypher Manual; Apache TinkerPop Reference.
