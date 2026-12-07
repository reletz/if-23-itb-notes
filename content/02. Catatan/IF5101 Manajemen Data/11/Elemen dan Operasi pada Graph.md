---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5101 Manajemen Data]]

> [!cornell] Elemen dan Operasi pada Graph
>
> > ## Questions/Cues
> >
> > - Apa saja **elemen** graph?
> > - Apa arti **weight** dan arah pada edge?
> > - Apa itu **path** dan **loop**?
> > - Apa saja operasi khas graph?
> >
> > ## Reference Points
> >
> > - IF5101 — Graph Databases (Pages 14-24)
> > - Sullivan, D. — *NoSQL for Mere Mortals*, 2015, Chapter 12
>
> > ### Vertex dan Edge
> >
> > **Vertex** merepresentasikan entitas dengan **identifier unik**, analog dengan row key atau primary key. Ia dapat mewakili apa pun yang berelasi dengan entitas lain dan memiliki **properti**, misalnya Person (nama, alamat, tanggal lahir) atau City (populasi, koordinat, nama).
> >
> > **Edge** (disebut juga *link* atau *arc*) mendefinisikan relasi antar-vertex dan juga dapat berproperti: jarak, batas kecepatan, dan jumlah lajur pada database jalan; atau jenis hubungan (pernikahan, adopsi, biologis) pada silsilah.
> >
> > - **Weight**: nilai pada edge yang mewakili biaya, jarak, atau ukuran lain.
> > - Edge dapat **directed** (berarah) atau **undirected** (tak berarah).
> >
> > ### Path dan Loop
> >
> > **Path** adalah rangkaian vertex beserta edge di antaranya, misalnya B → D → H → I merupakan path dari B ke I. Path penting karena menangkap **bagaimana vertex berhubungan**. **Loop** adalah edge yang menghubungkan vertex dengan **dirinya sendiri**.
> >
> > ### Operasi Khas Graph
> >
> > Selain CRUD, ada tiga operasi khas:
> >
> > - **Union**: gabungan seluruh vertex dan edge dari dua graph.
> > - **Intersection**: vertex dan edge yang **dimiliki keduanya**.
> > - **Traversal**: mengunjungi seluruh vertex dengan cara tertentu.
> >
> > Contoh: graph A memiliki edge 1-2, 1-3, 1-4; graph B memiliki edge 1-4, 4-5, 4-6, 5-6.
> >
> > | Operasi | Vertex | Edge |
> > | --- | --- | --- |
> > | A ∪ B | 1, 2, 3, 4, 5, 6 | 1-2, 1-3, 1-4, 4-5, 4-6, 5-6 |
> > | A ∩ B | 1, 4 | 1-4 |
> >
> > ```mermaid
> > flowchart LR
> >     V1((1)) --- V2((2))
> >     V1 --- V3((3))
> >     V1 === V4((4))
> >     V4 --- V5((5))
> >     V4 --- V6((6))
> >     V5 --- V6
> > ```
> >
> > Garis tebal 1-4 adalah irisan; seluruh gambar adalah gabungan.

> [!cornell] #### Summary
>
> Elemen graph adalah **vertex** (berid unik dan berproperti), **edge** (berarah atau tidak, dapat berbobot), **path**, dan **loop**. Operasi khasnya **union**, **intersection**, dan **traversal**.

> [!ad-libitum]- Additional Information
>
> #### Strategi Traversal
>
> - **BFS**: menelusuri per lapisan dengan queue, menemukan jalur terpendek pada graph tak berbobot.
> - **DFS**: menelusuri sedalam mungkin dengan stack atau rekursi, berguna untuk deteksi siklus.
>
> Keduanya O(V + E) dengan adjacency list.
>
> #### Representasi Graph
>
> *Adjacency matrix* O(V²) memori dengan cek edge O(1); *adjacency list* O(V + E) memori, cocok untuk graph jarang.
>
> #### Proyek Eksplorasi Mandiri
>
> 1. Implementasikan union, intersection, BFS, dan DFS dengan set dan dictionary Python.
>
> #### Bacaan Lanjutan
>
> - Cormen dkk. *Introduction to Algorithms*, bab Graph Algorithms.
