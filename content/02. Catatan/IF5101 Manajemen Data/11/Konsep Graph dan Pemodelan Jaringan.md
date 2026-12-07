---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5101 Manajemen Data]]

> [!cornell] Konsep Graph dan Pemodelan Jaringan
>
> > ## Questions/Cues
> >
> > - Apa itu **graph**, **vertex**, dan **edge**?
> > - Domain apa saja yang alami dimodelkan sebagai graph?
> > - Kapan memakai satu edge atau dua edge?
> > - Apa itu **tree** dan **bipartite graph**?
> >
> > ## Reference Points
> >
> > - IF5101 — Graph Databases (Pages 1-9)
> > - Sullivan, D. — *NoSQL for Mere Mortals*, 2015, Chapter 12
>
> > ### Apa Itu Graph
> >
> > **Graph** adalah objek matematika yang terdiri atas **vertex** dan **edge**. Vertex merepresentasikan sesuatu: kota, protein, karyawan, rangkaian listrik, sambungan pipa air, organisme dalam ekosistem, atau stasiun kereta. Edge merepresentasikan **hubungan** antar-entitas: jalan antarkota, rekan kerja, interaksi protein, relasi predator-mangsa, atau rel antarstasiun. Kesamaan semua contoh itu adalah setiap benda **berhubungan** dengan benda lain.
> >
> > ```mermaid
> > flowchart LR
> >     A(("Vertex A")) -- "edge" --- B(("Vertex B"))
> > ```
> >
> > ### Lokasi Geografis
> >
> > Kota, desa, atau persimpangan menjadi **vertex** berproperti nama, lintang, bujur, serta populasi dan luas. Jalan raya dan rel menjadi **edge** berproperti panjang, tahun dibangun, dan kecepatan maksimum. Satu edge dapat mewakili lalu lintas **dua arah**, atau dipakai **dua edge**, satu untuk tiap arah perjalanan.
> >
> > ### Penyebaran Penyakit Menular
> >
> > Vertex adalah orang (usia, berat badan, status infeksi), edge adalah **interaksi** antar orang dengan properti seperti probabilitas penularan.
> >
> > ### Entitas Abstrak dan Konkret
> >
> > Graph juga cocok untuk relasi abstrak seperti **part-of**. Hierarki dimodelkan dengan graph khusus bernama **tree** yang memiliki satu vertex istimewa, yaitu **root**.
> >
> > ### Media Sosial
> >
> > Pada graph *people-like-posts*, edge hanya mengarah dari **orang ke post**; tidak ada edge antar orang atau antar post. Graph seperti ini disebut **bipartite graph**.
> >
> > ```mermaid
> > flowchart LR
> >     P1["Orang 1"] -- likes --> X["Post X"]
> >     P1 -- likes --> Y["Post Y"]
> >     P2["Orang 2"] -- likes --> Y
> > ```

> [!cornell] #### Summary
>
> **Graph** tersusun dari **vertex** (entitas) dan **edge** (hubungan), keduanya dapat memiliki properti. Ia alami untuk peta jalan, penularan penyakit, hierarki **part-of** (tree dengan root), dan media sosial (**bipartite**). Arah hubungan menentukan apakah cukup satu edge atau perlu dua.

> [!ad-libitum]- Additional Information
>
> #### Property Graph vs RDF
>
> Neo4j memakai **labeled property graph**: node berlabel dan relasi bertipe dengan properti. Dunia semantic web memakai **RDF**, yaitu triple *subject-predicate-object* yang diquery dengan **SPARQL**.
>
> #### Proyek Eksplorasi Mandiri
>
> 1. Modelkan jaringan KRL atau TransJakarta sebagai graph dan tentukan properti vertex dan edge.
> 2. Visualisasikan dengan library `networkx` di Python.
>
> #### Bacaan Lanjutan
>
> - Robinson, Webber, Eifrem. *Graph Databases*, O'Reilly.
