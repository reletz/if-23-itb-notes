---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5100 Pemrograman untuk Data Analitik]]

> [!cornell] Konsep Klasifikasi dan K-Nearest Neighbor
>
> > ## Questions/Cues
> >
> > - Apa itu **classifier**, dan apa beda one-class, binary, dan multi-class?
> > - Apa beda **regression** dan **classification**?
> > - Bagaimana **nearest neighbour** memakai distance matrix untuk menebak label?
> > - Mengapa perlu **k** tetangga, dan apa yang terjadi bila votingnya seri?
> > - Apa kelebihan dan kekurangan **KNN**?
> >
> > ## Reference Points
> >
> > - IF5100 — Classification (Pages 1-12)
>
> > ### Classifier
> >
> > **Classifier** adalah model supervised learning yang menetapkan setiap contoh ke salah satu dari **himpunan kelas (label) yang berhingga**. Contoh: email ini spam atau bukan?
> >
> > - **One-class learning**: data training hanya dari satu kelas. Model mempelajari seperti apa yang "normal" lalu menandai yang tidak cocok. Dipakai saat contoh di luar kelas langka, misalnya **anomaly detection** atau serangan jaringan baru.
> > - **Two-class (binary)**: dua label, misalnya spam/bukan, survived/died.
> > - **Multi-class**: tiga label atau lebih, misalnya digit tulisan tangan 0-9 atau spesies hewan.
> >
> > ### Regression vs Classification
> >
> > | | Regression | Classification |
> > | --- | --- | --- |
> > | Output | Bilangan real (412.7, -15, ...) | Label dari himpunan berhingga |
> > | Contoh | Harga rumah dari luas lantai | Spam atau bukan |
> >
> > Keduanya **supervised learning** karena belajar dari contoh yang jawabannya diketahui. Hanya jenis outputnya yang berbeda.
> >
> > ### Nearest Neighbour dengan Distance Matrix
> >
> > Pendekatan paling sederhana:
> >
> > 1. **Ingat** data training (tidak ada langkah "training" sungguhan).
> > 2. Untuk contoh baru $x$, cari contoh training dengan **jarak terkecil** ke $x$.
> > 3. Prediksi label contoh terdekat itu.
> >
> > Slide memakai data hewan dengan fitur biner (egg-laying, scales, poisonous, cold-blooded, punya kaki). Enam hewan pertama sudah berlabel (cobra, rattlesnake, boa = reptil; chicken, guppy, dart frog = bukan), lalu zebra, python, dan alligator ditebak dari jaraknya ke enam hewan itu:
> >
> > | Diuji | Tetangga terdekat | Prediksi 1-NN | Label sebenarnya |
> > | --- | --- | --- | --- |
> > | zebra | guppy, dart frog (1.414) | bukan reptil | bukan reptil |
> > | python | cobra, rattlesnake, boa (1.0) | reptil | reptil |
> > | alligator | chicken (1.0) | bukan reptil | **reptil** |
> >
> > Alligator salah ditebak karena satu tetangga kebetulan paling dekat. (Tabel ringkasan ini diturunkan dari distance matrix di slide.)
> >
> > ### Dari 1 Tetangga ke k Tetangga
> >
> > Pada contoh digit tulisan tangan:
> >
> > - **2 tetangga terdekat** adalah sebuah "4" dan sebuah "9": **seri**, tidak bisa diputuskan.
> > - **6 tetangga terdekat** didominasi "4", sehingga prediksinya **4**.
> >
> > **K-Nearest Neighbor (KNN)** mengambil $k$ contoh training terdekat lalu melakukan **majority voting**. Nilai $k$ memengaruhi keputusan: titik yang sama bisa berlabel lain saat lingkaran tetangganya diperbesar. Untuk klasifikasi dua kelas, $k$ **ganjil** menghindari seri.
> >
> > ```mermaid
> > flowchart LR
> >     X["Contoh baru x"] --> D["Hitung jarak ke<br/>semua data training"]
> >     D --> K["Ambil k terdekat"]
> >     K --> V["Majority vote"]
> >     V --> Y["Label prediksi"]
> > ```
> >
> > ```python
> > from collections import Counter
> >
> > def knn_predict(training, x, k, dist):
> >     nearest = sorted(training, key=lambda ex: dist(ex.features, x))[:k]
> >     return Counter(ex.label for ex in nearest).most_common(1)[0][0]
> > ```
> >
> > ### Kelebihan dan Kekurangan KNN
> >
> > | Kelebihan | Kekurangan |
> > | --- | --- |
> > | **Learning cepat**: tidak ada training eksplisit, cukup simpan data | **Boros memori**; prediksi bisa lambat karena dibandingkan dengan semua contoh (struktur seperti **k-d tree** lebih baik dari brute force) |
> > | **Tanpa teori atau asumsi** tentang data | **Tanpa model**: tidak menjelaskan proses yang menghasilkan data |
> > | **Mudah dijelaskan**: "mirip dengan k contoh ini" | |

> [!cornell] #### Summary
>
> **Classifier** adalah model supervised yang memberi label diskret (one-class, binary, atau multi-class), berbeda dari **regression** yang memprediksi bilangan real. **Nearest neighbour** hanya menyimpan data training dan meniru label contoh terdekat; **KNN** memperluasnya dengan **majority voting** atas $k$ tetangga agar tidak bergantung pada satu titik. KNN murah saat belajar dan mudah dijelaskan, tetapi **mahal saat prediksi** dan tidak menghasilkan model yang menjelaskan data.

> [!ad-libitum]- Additional Information
>
> #### Memilih k
> $k$ kecil membuat batas keputusan berliku dan peka noise (**overfit**); $k$ terlalu besar membuat prediksi cenderung ke kelas mayoritas (**underfit**). Pilih lewat cross-validation. `weights="distance"` pada `KNeighborsClassifier` memberi suara lebih besar pada tetangga yang lebih dekat.
>
> #### Curse of Dimensionality
> Pada dimensi tinggi, jarak antar titik menjadi hampir sama sehingga "tetangga terdekat" kurang bermakna. Seleksi atau reduksi fitur membantu.
>
> #### Proyek Eksplorasi Mandiri
> 1. Terapkan `knn_predict` pada data hewan dengan $k = 1, 3, 5$. Apa yang terjadi pada alligator dan bagaimana kamu menangani jarak yang seri?
> 2. Latih KNN pada `load_digits` dan tampilkan gambar yang salah ditebak.
>
> #### Bacaan Lanjutan
> - Guttag, *Introduction to Computation and Programming Using Python*, 3rd ed., bab 26
> - MIT OCW 6.0002 (Fall 2016), Lecture 13
