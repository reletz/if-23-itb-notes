---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5100 Pemrograman untuk Data Analitik]]

> [!cornell] Clustering, Classification, dan Isu dalam Learning
>
> > ## Questions/Cues
> >
> > - Faktor apa saja yang menentukan model yang dipelajari?
> > - Apa isu utama pada **clustering** dan pada **classification**?
> > - Bagaimana membaca **confusion matrix**, dan mengapa akurasi yang sama belum berarti model sama baik?
> > - Apa beda **positive predictive value**, **sensitivity**, dan **specificity**?
> > - Mengapa model yang lebih rumit belum tentu lebih baik?
> >
> > ## Reference Points
> >
> > - IF5100 — Introduction to Machine Learning (Pages 35-47)
>
> > ### Isu Saat Mempelajari Model
> >
> > Model yang dipelajari bergantung pada:
> >
> > - **Distance metric** antar contoh.
> > - Pilihan **feature vector**.
> > - **Batasan kerumitan** model: jumlah cluster yang ditentukan, atau kerumitan permukaan pemisah.
> >
> > Kita ingin menghindari **overfitting**, misalnya setiap contoh menjadi cluster sendiri, atau permukaan pemisah yang berliku-liku mengikuti setiap titik.
> >
> > ### Pendekatan Clustering
> >
> > Jika diketahui ada $k$ kelompok tanpa label: pilih $k$ exemplar, masukkan tiap sampel ke exemplar terdekat, cari median tiap cluster sebagai exemplar baru, ulangi sampai stabil.
> >
> > Isunya: **berapa jumlah cluster terbaik**, serta fitur dan metrik jarak mana yang dipakai. Pada data pemain football, memaksa $k = 3$ memunculkan kelompok ketiga di antara kelompok ringan dan berat. Hasilnya tetap "valid" secara algoritma, sehingga nilai $k$ harus dipilih dengan pertimbangan.
> >
> > ### Pendekatan Classification
> >
> > - Cari permukaan **sederhana** (garis atau bidang terbaik) yang memisahkan kelas.
> > - Cari permukaan yang **lebih kompleks**, dengan batasan.
> > - Pakai **voting**: ambil $k$ contoh training terdekat, pilih label mayoritas.
> >
> > Isunya: bagaimana menghindari overfitting, bagaimana mengukur performa, dan bagaimana memilih fitur.
> >
> > ### Contoh: Preferensi Pemilih
> >
> > Data simulasi pemilih dengan dua fitur (**usia** dan **jarak dari Boston**) dan label Democrat/Republican. Data dibagi acak menjadi **training set** dan **test set**. Tujuan awalnya meminimalkan error pada training data, mirip mencocokkan kurva ke data.
> >
> > Dua model kandidat: **garis solid** (miring) dan **garis putus-putus** (vertikal). Dengan Democrat sebagai kelas positif, confusion matrix pada training set:
> >
> > | Model | TP | FN | FP | TN |
> > | --- | --- | --- | --- | --- |
> > | Solid line | 12 | 0 | 9 | 9 |
> > | Dashed line | 11 | 1 | 8 | 10 |
> >
> > $$accuracy = \frac{TP + TN}{TP + TN + FP + FN}$$
> >
> > Keduanya punya **training accuracy 0.7** (21/30). Jadi mana yang lebih baik? Akurasi saja tidak cukup.
> >
> > ### Model yang Lebih Kompleks
> >
> > Permukaan berupa rangkaian segmen garis menghasilkan TP = 12, FP = 5, TN = 13, FN = 0, sehingga **akurasi 25/30 = 0.833** pada training data. Angka ini lebih tinggi, tetapi model rumit rawan hanya "menghafal" training data. Buktinya pada data baru diuji di [[Evaluasi Classifier dan Metodologi Pengujian]].
> >
> > ### Ukuran Statistik Lain
> >
> > $$PPV = \frac{TP}{TP + FP} \quad sensitivity = \frac{TP}{TP + FN} \quad specificity = \frac{TN}{TN + FP}$$
> >
> > - **Positive predictive value (precision)**: dari yang diprediksi positif, berapa yang benar.
> > - **Sensitivity (recall)**: persentase positif yang berhasil **ditemukan**.
> > - **Specificity**: persentase negatif yang berhasil **ditolak**.
> >
> > | Model | Accuracy | PPV | Sensitivity | Specificity |
> > | --- | --- | --- | --- | --- |
> > | Solid line | 0.70 | 0.57 | 1.00 | 0.50 |
> > | Dashed line | 0.70 | 0.58 | 0.92 | 0.56 |
> > | Kompleks | 0.83 | 0.71 | 1.00 | 0.72 |
> >
> > Solid line tidak pernah melewatkan Democrat, dashed line sedikit lebih jarang salah menuduh Republican sebagai Democrat. Pilihan "terbaik" bergantung pada **kesalahan mana yang lebih mahal**.

> [!cornell] #### Summary
>
> Hasil learning bergantung pada **fitur**, **metrik jarak**, dan **batasan kerumitan** (jumlah cluster atau bentuk permukaan pemisah); kerumitan berlebih memicu **overfitting**. Clustering bermasalah pada pemilihan $k$, sedangkan classification pada overfitting, pengukuran performa, dan pemilihan fitur. Pada contoh pemilih, dua model garis sama-sama berakurasi **0.7** tetapi profil kesalahannya berbeda, sehingga perlu melihat **PPV**, **sensitivity**, dan **specificity**. Model kompleks mencapai **0.833** di training, tetapi itu belum menjamin performa pada data baru.

> [!ad-libitum]- Additional Information
>
> #### Memilih Jumlah Cluster
> Dua teknik umum: **elbow method** (plot total jarak dalam cluster terhadap $k$, cari titik sikunya) dan **silhouette score** (seberapa mirip titik dengan clusternya sendiri dibanding cluster lain, rentang -1 sampai 1).
>
> #### F1-score
> Rata-rata harmonik precision dan recall: $F_1 = 2 \cdot \frac{precision \cdot recall}{precision + recall}$. Berguna jika ingin satu angka yang menghukum ketimpangan keduanya.
>
> #### Proyek Eksplorasi Mandiri
> 1. Verifikasi seluruh angka pada tabel ukuran statistik dari confusion matrix.
> 2. Pikirkan kasus di mana kamu rela specificity turun demi sensitivity tinggi, dan sebaliknya.
>
> #### Bacaan Lanjutan
> - Guttag, *Introduction to Computation and Programming Using Python*, 3rd ed., bab 25-26
