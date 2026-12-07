---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5101 Manajemen Data]]

> [!cornell] Properti dan Tipe Graph
>
> > ## Questions/Cues
> >
> > - Apa itu **order, size, degree**?
> > - Apa beda **closeness** dan **betweenness**?
> > - Kapan dua graph disebut **isomorfik**?
> > - Apa saja **tipe graph**?
> > - Apa kegunaan algoritma **Dijkstra**?
> >
> > ## Reference Points
> >
> > - IF5101 — Graph Databases (Pages 25-36)
> > - Sullivan, D. — *NoSQL for Mere Mortals*, 2015, Chapter 12
>
> > ### Properti untuk Analisis
> >
> > - **Isomorphism**: dua graph isomorfik bila tiap vertex dan edge graph pertama memiliki padanan di graph kedua. Berguna untuk **mendeteksi pola**.
> > - **Order** = jumlah vertex; **size** = jumlah edge. Keduanya memengaruhi waktu dan ruang operasi.
> > - **Degree**: jumlah edge pada suatu vertex; salah satu ukuran **kepentingan** vertex dan relevan untuk penyebaran informasi.
> > - **Closeness**: seberapa jauh suatu vertex dari semua vertex lain. Vertex dengan nilai closeness **tinggi** menjangkau vertex lain lebih cepat. Penting untuk penyebaran informasi, penyakit, atau distribusi barang.
> > - **Betweenness**: seberapa besar vertex menjadi **bottleneck**, membantu menemukan bagian jaringan yang rentan.
> >
> > Contoh: sisi barat dan timur kota punya banyak jalur internal tetapi hanya **satu edge** penyeberang sungai, yaitu 1-2. Vertex 1 dan 2 memiliki betweenness tinggi; menghapus salah satunya memutus graph, sedangkan menghapus vertex 4 atau 9 tidak.
> >
> > ```mermaid
> > flowchart LR
> >     subgraph W["West Side (banyak jalur)"]
> >         A((5)) --- B((3))
> >         A --- C((1))
> >         B --- C
> >     end
> >     subgraph E["East Side (banyak jalur)"]
> >         D((2)) --- F((4))
> >         D --- G((6))
> >         F --- G
> >     end
> >     C == "satu-satunya jembatan" === D
> > ```
> >
> > ### Tipe Graph
> >
> > | Tipe | Ciri | Contoh |
> > | --- | --- | --- |
> > | **Undirected** | Edge tanpa arah | Relasi yang arahnya tidak bermakna |
> > | **Directed** | Edge berarah | Parent-child |
> > | **Flow network** | Berarah, tiap edge punya **kapasitas** | Jaringan transportasi |
> > | **Bipartite** | Dua himpunan vertex; edge hanya antar-himpunan | Orang dan post |
> > | **Multigraph** | Banyak edge antara pasangan vertex | Opsi kirim truk, kereta, pesawat |
> > | **Weighted** | Tiap edge berangka (biaya, kapasitas) | Pencarian jalur terpendek |
> >
> > Pada **flow network** (disebut juga *transportation network*), menurut slide, total kapasitas edge masuk tidak boleh lebih besar daripada total kapasitas edge keluar, kecuali pada vertex **source** dan **sink**.
> >
> > ### Weighted Graph dan Dijkstra
> >
> > Weighted graph lazim dipakai untuk optimasi. **Algoritma Dijkstra** mencari **jalur terpendek** dalam jaringan, dengan laju pertumbuhan sebanding **kuadrat jumlah vertex**, O(V²).

> [!cornell] #### Summary
>
> Graph dianalisis dengan **isomorphism, order, size, degree, closeness, dan betweenness**. Tipenya meliputi **undirected, directed, flow network, bipartite, multigraph, dan weighted**; pada weighted graph, **Dijkstra** mencari jalur terpendek dengan kompleksitas O(V²).

> [!ad-libitum]- Additional Information
>
> #### Rumus Centrality
>
> - Closeness: `C(v) = (n − 1) / Σ d(v,u)`.
> - Betweenness: `B(v) = Σ σ_st(v) / σ_st`, proporsi jalur terpendek yang melewati v.
>
> #### Catatan Akurasi
>
> Definisi baku flow network adalah **konservasi aliran**: *aliran* masuk sama dengan aliran keluar pada vertex antara, dan aliran tiap edge tidak melebihi kapasitasnya. Untuk ujian, pahami juga rumusan versi slide. Dijkstra dengan binary heap berjalan O((V + E) log V) dan tidak berlaku untuk bobot negatif (gunakan Bellman-Ford).
>
> #### Proyek Eksplorasi Mandiri
>
> 1. Hitung degree, closeness, dan betweenness graph jembatan di atas dengan `networkx`.
>
> #### Bacaan Lanjutan
>
> - Newman, M. *Networks*.
