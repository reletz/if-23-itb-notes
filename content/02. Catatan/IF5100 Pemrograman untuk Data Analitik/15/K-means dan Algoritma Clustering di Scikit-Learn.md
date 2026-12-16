---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5100 Pemrograman untuk Data Analitik]]

> [!cornell] K-means dan Algoritma Clustering di Scikit-Learn
>
> > ## Questions/Cues
> >
> > - Bagaimana langkah dan kompleksitas **algoritma k-means**?
> > - Mengapa hasil k-means bergantung pada **k** dan **centroid awal**, dan bagaimana mitigasinya?
> > - Bagaimana memilih **k**?
> > - Bagaimana clustering dievaluasi pada data pasien, dan mengapa perlu **normalisasi z-score**?
> > - Algoritma clustering lain apa yang ada di **scikit-learn**, dan apa tugas Classroom Study-nya?
> >
> > ## Reference Points
> >
> > - IF5100 — Clustering (Slides 11-38)
> > - IF5100 — Clustering Classroom Study (Slides 2-3)
>
> > ### Algoritma K-means
> >
> > ```python
> > randomly choose k examples as initial centroids
> > while True:
> >     create k clusters by assigning each example to closest centroid
> >     compute k new centroids by averaging examples in each cluster
> >     if centroids don't change:
> >         break
> > ```
> >
> > Kompleksitas **satu iterasi** adalah $O(k \cdot n \cdot d)$, dengan $n$ jumlah titik dan $d$ waktu menghitung jarak sepasang titik. Pada contoh slide ($k = 4$), centroid bergeser dan keanggotaan cluster berubah selama beberapa iterasi hingga stabil (iterasi 1-5).
> >
> > ```mermaid
> > flowchart LR
> >     A["Pilih k centroid<br/>awal secara acak"] --> B["Assign tiap titik ke<br/>centroid terdekat"]
> >     B --> C["Hitung ulang centroid<br/>= rata-rata cluster"]
> >     C --> D{"Centroid<br/>berubah?"}
> >     D -- "Ya" --> B
> >     D -- "Tidak" --> E["Selesai"]
> > ```
> >
> > ### Masalah pada K-means
> >
> > - Memilih **k yang "salah"** (misal $k = 3$ pada data berkelompok dua) memberi hasil aneh.
> > - Hasil bergantung pada **centroid awal**: jumlah iterasi bahkan **hasil akhir** bisa berbeda, karena algoritma **greedy** dapat terjebak di **local optimum** berbeda. Slide menunjukkan "unlucky initial centroids" yang konvergen ke pengelompokan buruk.
> >
> > ### Memilih K dan Mengurangi Ketergantungan Centroid Awal
> >
> > - **Pengetahuan domain** (_a priori_): ada dua jenis orang → $k = 2$; ada lima jenis bakteri → $k = 5$.
> > - **Mencari k yang baik**: coba beberapa nilai $k$ dan evaluasi kualitasnya, atau jalankan hierarchical clustering pada **subset data** dahulu.
> > - **Mitigasi centroid awal**: jalankan k-means **berkali-kali** dengan centroid acak berbeda, lalu pilih hasil dengan dissimilarity terkecil:
> >
> > ```python
> > best = kMeans(points)
> > for t in range(numTrials):
> >     C = kMeans(points)
> >     if dissimilarity(C) < dissimilarity(best):
> >         best = C
> > return best
> > ```
> >
> > Di sklearn, ini setara parameter `n_init` pada `KMeans`.
> >
> > ### Studi Kasus: Pasien Jantung
> >
> > Setiap pasien punya 4 fitur: **heart rate** (HR), jumlah **serangan jantung sebelumnya** (Att), **ST elevation** (STE, biner), dan **usia**. Outcome ("death") bersifat **probabilistik**, misalnya lansia dengan banyak serangan berisiko lebih tinggi.
> >
> > Walau clustering itu unsupervised, **label outcome tetap dipakai untuk mengevaluasi**: kita mengelompokkan lalu memeriksa **kemurnian (purity)** tiap cluster terhadap outcome, yakni fraksi pasien positif per cluster. Implementasinya memakai class `Example` (fitur dan label) dan class `Cluster` dengan method pusat (centroid) dan `members()` yang memakai **`yield`**, yaitu **generator** yang bisa diiterasi.
> >
> > ### Normalisasi Z-score dan Hasilnya
> >
> > Fitur berskala berbeda (HR ~ puluhan-ratusan, STE 0/1) membuat jarak didominasi fitur besar, maka dipakai **z-score normalization** $z = \frac{x - \mu}{\sigma}$. Total pasien positif = **83** dari 250. Seed random generator dipasang agar hasil **reproducible**.
> >
> > | Kondisi | Cluster | Fraksi positif |
> > | --- | --- | --- |
> > | Tanpa scaling, $k = 2$ | ukuran 118 dan 132 | 0.3305 dan 0.3333 (tidak informatif) |
> > | Dengan scaling, $k = 2$ | ukuran 224 dan 26 | 0.2902 dan **0.6923** |
> >
> > Cluster kecil berisi mayoritas positif, tetapi **sensitivity rendah**: banyak positif ada di cluster besar.
> >
> > **Hipotesis**: subgrup pasien positif punya karakteristik berbeda. Ujinya dengan mencoba $k$ lain:
> >
> > | $k$ | Cluster dengan fraksi positif tinggi | Cluster dengan fraksi positif rendah |
> > | --- | --- | --- |
> > | 4 | 26 (0.692), 76 (0.711) | 86 (0.081), 62 (0.065) |
> > | 6 | 26 (0.692), 36 (0.778), 40 (0.675) | 49 (0.020), 45 (0.089), 54 (0.093) |
> >
> > Dengan $k$ lebih besar, cluster menjadi **lebih murni**, tetapi memilih $k$ final tetap pertimbangan kita (**"Pick a k"**).
> >
> > ### Algoritma Clustering Lain di scikit-learn
> >
> > | Metode | Parameter utama | Cocok untuk |
> > | --- | --- | --- |
> > | **K-Means** | jumlah cluster | umum, ukuran cluster merata, geometri datar |
> > | **Affinity propagation** | damping, preference | banyak cluster, ukuran tak merata |
> > | **Mean-shift** | bandwidth | banyak cluster, geometri non-datar |
> > | **Spectral clustering** | jumlah cluster | sedikit cluster, geometri non-datar |
> > | **Ward / Agglomerative** | jumlah cluster atau ambang jarak (+ linkage) | banyak cluster, constraint konektivitas |
> > | **DBSCAN** | ukuran neighborhood | geometri non-datar, **pembuangan outlier** |
> > | **HDBSCAN / OPTICS** | keanggotaan minimum | kepadatan cluster bervariasi |
> > | **Gaussian mixtures** | banyak | geometri datar, density estimation |
> > | **BIRCH** | branching factor, threshold | dataset besar, reduksi data |
> > | **Bisecting K-Means** | jumlah cluster | umum, hierarkis |
> >
> > Ada pula perbedaan **inductive** (model bisa memprediksi data baru) dan **transductive** (hanya mengelompokkan data yang diberikan).
> >
> > ### Classroom Study
> >
> > Berkelompok **2 orang**: cari dataset clustering di internet, pilih **2 algoritma sklearn selain k-means**, terapkan, lalu **bandingkan hasilnya**. Lakukan preprocessing seperlunya (termasuk feature engineering dan feature selection). Kumpulkan di Teams dengan nama file `<NIM-1>_<NIM-2>_clustering.ipynb`, tenggat 2 Des 2026 pukul 15:00.

> [!cornell] #### Summary
>
> **K-means** berulang kali meng-_assign_ tiap titik ke centroid terdekat lalu menghitung ulang centroid sebagai rata-rata cluster hingga stabil, dengan biaya $O(k \cdot n \cdot d)$ per iterasi. Sebagai algoritma **greedy**, hasilnya sensitif terhadap **k** dan **centroid awal** (local optimum), sehingga k dipilih lewat pengetahuan domain atau pencarian nilai, dan algoritma dijalankan **berulang kali** dengan memilih dissimilarity terkecil. Pada data pasien, **normalisasi z-score** dan percobaan beberapa **k** menghasilkan cluster dengan **kemurnian** outcome yang lebih tinggi. Scikit-learn juga menyediakan banyak alternatif (DBSCAN, Gaussian mixtures, spectral, dan lain-lain) yang dipilih menurut geometri data, skala, dan kebutuhan penanganan outlier.

> [!ad-libitum]- Additional Information
>
> #### Elbow dan Silhouette
> Untuk memilih $k$ tanpa label: **elbow method** memplot `inertia_` (jumlah kuadrat jarak ke centroid) terhadap $k$ lalu mencari "siku"; **silhouette score** (`sklearn.metrics.silhouette_score`) mengukur seberapa dekat titik ke clusternya dibanding cluster terdekat lain (nilai mendekati 1 lebih baik).
>
> #### K-means++
> Default `KMeans` sklearn memakai inisialisasi **k-means++** yang menyebar centroid awal sehingga mengurangi risiko "unlucky initial centroids".
>
> ```python
> from sklearn.cluster import KMeans, DBSCAN
> from sklearn.preprocessing import StandardScaler
> X = StandardScaler().fit_transform(X)
> labels = KMeans(n_clusters=4, n_init=10, random_state=0).fit_predict(X)
> ```
>
> #### Proyek Eksplorasi Mandiri
> 1. Pada Classroom Study, bandingkan mis. **DBSCAN** dan **Agglomerative** dengan k-means memakai silhouette score dan visualisasi PCA 2D.
> 2. Ulangi percobaan pasien dengan `n_init=1` dan `n_init=10`, lalu bandingkan variasi hasil antar `random_state`.
>
> #### Bacaan Lanjutan
> - scikit-learn User Guide: [Clustering](https://scikit-learn.org/stable/modules/clustering.html)
> - Guttag, _Introduction to Computation and Programming Using Python_ (3rd ed.), bab 27
> - MIT 6.0002 (Fall 2016), Lecture 12
