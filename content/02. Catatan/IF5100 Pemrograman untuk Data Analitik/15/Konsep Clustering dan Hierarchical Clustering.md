---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5100 Pemrograman untuk Data Analitik]]

> [!cornell] Konsep Clustering dan Hierarchical Clustering
>
> > ## Questions/Cues
> >
> > - Apa beda **supervised** dan **unsupervised** learning, dan di mana posisi clustering?
> > - Mengapa clustering adalah **masalah optimasi** yang butuh constraint?
> > - Bagaimana langkah **hierarchical clustering** (agglomerative)?
> > - Apa beda **single-**, **complete-**, dan **average-linkage**?
> > - Bagaimana **dendrogram** membantu menentukan jumlah cluster?
> >
> > ## Reference Points
> >
> > - IF5100 — Clustering (Slides 2-10)
>
> > ### Paradigma Machine Learning
> >
> > Dalam machine learning kita mengamati sekumpulan contoh (**training data**), menyimpulkan sesuatu tentang proses yang menghasilkan data itu, lalu memakai kesimpulan tersebut untuk memprediksi data yang belum pernah dilihat (**test data**).
> >
> > - **Supervised**: diberi pasangan _feature/label_, cari aturan yang memprediksi label untuk input baru (contoh: klasifikasi, lihat [[Konsep Klasifikasi dan K-Nearest Neighbor]]).
> > - **Unsupervised**: hanya diberi _feature vector_ tanpa label, lalu dikelompokkan menjadi "**natural clusters**". Inilah **clustering**.
> >
> > ### Clustering sebagai Masalah Optimasi
> >
> > Kita ingin cluster $C$ yang **dissimilarity**-nya (variabilitas di dalam cluster) kecil. Ada dua catatan penting:
> >
> > - Variabilitas **tidak dibagi** ukuran cluster, karena cluster **besar dan buruk** lebih parah daripada cluster **kecil dan buruk**.
> > - Mencari $C$ yang meminimalkan dissimilarity **saja tidak cukup**: solusi trivialnya adalah menaruh setiap contoh di cluster-nya sendiri (dissimilarity nol). Maka perlu **constraint**, misalnya **jarak minimum antar cluster** atau **jumlah cluster** yang ditetapkan.
> >
> > Dua metode populer: **hierarchical clustering** dan **k-means** (dibahas di [[K-means dan Algoritma Clustering di Scikit-Learn]]).
> >
> > ### Algoritma Hierarchical Clustering
> >
> > 1. Mulai dengan setiap item sebagai cluster sendiri: $N$ item berarti $N$ cluster.
> > 2. Cari **pasangan cluster terdekat** (paling mirip) dan **gabungkan** menjadi satu, sehingga jumlah cluster berkurang satu.
> > 3. Ulangi sampai semua item berada dalam **satu cluster** berukuran $N$.
> >
> > Pertanyaan kuncinya: **apa arti "jarak" antar cluster** (bukan antar titik)? Jawabannya adalah **linkage metric**.
> >
> > ```mermaid
> > flowchart TD
> >     A["N item = N cluster"] --> B["Cari pasangan cluster<br/>terdekat"]
> >     B --> C["Gabungkan menjadi<br/>satu cluster"]
> >     C --> D{"Tersisa 1<br/>cluster?"}
> >     D -- "Belum" --> B
> >     D -- "Ya" --> E["Hasil: hierarki<br/>(dendrogram)"]
> > ```
> >
> > ### Linkage Metrics
> >
> > | Linkage | Jarak antar dua cluster | Kecenderungan |
> > | --- | --- | --- |
> > | **Single** | **terpendek** dari anggota mana pun di cluster A ke anggota mana pun di cluster B | cluster memanjang ("chaining") |
> > | **Complete** | **terjauh** antar anggota kedua cluster | cluster ringkas dan seimbang |
> > | **Average** | **rata-rata** jarak semua pasangan anggota | kompromi keduanya |
> >
> > ### Contoh: Enam Kota Amerika
> >
> > Enam kota (BOS, NY, CHI, DEN, SF, SEA) dikelompokkan dari matriks jarak fisik (mil), misalnya BOS-NY = 206, NY-CHI = 802, SF-SEA = 808, CHI-DEN = 966.
> >
> > - **Single linkage**: BOS+NY (206) → +CHI (802) → SF+SEA (808) → DEN bergabung ke {BOS, NY, CHI} (966) → semua menyatu.
> > - **Complete linkage**: langkah awal sama, tetapi jarak DEN ke {BOS, NY, CHI} adalah **1949** (terjauh), sedangkan ke {SF, SEA} hanya **1307**. DEN pun bergabung dengan SF dan SEA, memberi dua cluster akhir **{BOS, NY, CHI}** dan **{DEN, SF, SEA}**.
> >
> > Jadi **pilihan linkage dapat mengubah hasil** pada data yang sama.
> >
> > ### Dendrogram dan Memilih Jumlah Cluster
> >
> > **Dendrogram** adalah diagram pohon yang menampilkan urutan penggabungan dan **jarak saat penggabungan** terjadi. Dengan "memotong" pohon pada ketinggian tertentu, kita memperoleh jumlah cluster. Heuristik umum: potong pada **lompatan jarak terbesar**, karena itu tanda dua cluster yang sebenarnya cukup berbeda dipaksa bergabung.
> >
> > ### Karakter Hierarchical Clustering
> >
> > - Jumlah cluster dapat dipilih lewat dendrogram.
> > - **Deterministik** (hasil sama setiap dijalankan).
> > - **Fleksibel** terhadap kriteria linkage.
> > - **Lambat**: algoritma naif $O(n^3)$ (tepatnya $kn^2$), ada varian $O(n^2)$ untuk linkage tertentu.
> > - **K-means** adalah algoritma greedy yang jauh lebih cepat, paling berguna bila kita **sudah tahu** jumlah cluster yang diinginkan.

> [!cornell] #### Summary
>
> **Clustering** adalah pembelajaran **unsupervised** yang mengelompokkan _feature vector_ tanpa label ke dalam "natural clusters". Karena meminimalkan dissimilarity saja menghasilkan solusi trivial (satu contoh per cluster), clustering memerlukan **constraint** seperti jumlah cluster atau jarak minimum antar cluster. **Hierarchical clustering** memulai dari $N$ cluster tunggal dan terus menggabungkan pasangan terdekat hingga tersisa satu, dengan jarak antar cluster ditentukan oleh **single**, **complete**, atau **average linkage**. Hasilnya berupa **dendrogram** yang dipakai memilih jumlah cluster; metode ini deterministik dan fleksibel tetapi lambat ($O(n^3)$ secara naif).

> [!ad-libitum]- Additional Information
>
> #### Ward Linkage
> Selain tiga linkage di slide, sklearn menyediakan **Ward**, yang menggabungkan pasangan cluster yang menambah **total variansi dalam-cluster** paling kecil. Ward adalah default `AgglomerativeClustering` dan biasanya menghasilkan cluster berukuran seimbang.
>
> #### Dendrogram di Python
> ```python
> from scipy.cluster.hierarchy import linkage, dendrogram
> Z = linkage(X, method="complete")   # "single", "average", "ward"
> dendrogram(Z)
> ```
> Berbeda dengan `AgglomerativeClustering` di sklearn, SciPy langsung memberi matriks linkage `Z` yang dapat digambar sebagai dendrogram.
>
> #### Proyek Eksplorasi Mandiri
> 1. Hitung manual hierarchical clustering enam kota dengan **average linkage**, lalu bandingkan dengan single dan complete.
> 2. Jalankan single vs complete linkage pada dataset berbentuk dua bulan sabit (`make_moons`) dan amati efek _chaining_.
>
> #### Bacaan Lanjutan
> - Guttag, _Introduction to Computation and Programming Using Python_ (3rd ed.), bab 27
> - MIT 6.0002 (Fall 2016), Lecture 12: Clustering
> - scikit-learn User Guide: _Clustering_ → _Hierarchical clustering_
