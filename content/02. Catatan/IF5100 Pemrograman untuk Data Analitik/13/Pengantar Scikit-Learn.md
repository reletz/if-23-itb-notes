---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5100 Pemrograman untuk Data Analitik]]

> [!cornell] Pengantar Scikit-Learn
>
> > ## Questions/Cues
> >
> > - Apa itu **scikit-learn** dan library apa yang menjadi pasangannya?
> > - Bagaimana struktur dataset bawaan (`.data` dan `.target`)?
> > - Apa itu **estimator**, dan apa fungsi `fit` dan `predict`?
> > - Mengapa data dibagi menjadi training set dan testing set?
> > - Apa persamaan dan beda pemakaian **k-NN** dan **k-means** di sklearn?
> >
> > ## Reference Points
> >
> > - IF5100 — Introduction to SKLearn (Pages 3-11)
> > - IF5100 — Introduction to ML, Short Version (Pages 22-29)
>
> > ### Apa itu Scikit-Learn?
> >
> > **Scikit-learn** (dulu scikits.learn, dipanggil `sklearn`) adalah library ML **gratis** untuk Python. Berisi algoritma **classification**, **regression**, dan **clustering**, serta dirancang bekerja bersama **NumPy** dan **SciPy**.
> >
> > Sebuah masalah learning memakai $n$ sampel data untuk memprediksi properti data yang belum dikenal. Jika tiap sampel berisi lebih dari satu angka (data **multivariate**), ia punya beberapa **atribut/fitur**. Kategorinya:
> >
> > - **Supervised**: classification, regression.
> > - **Unsupervised**: clustering.
> >
> > Praktik umum evaluasi: bagi data menjadi **training set** (tempat properti dipelajari) dan **testing set** (tempat properti itu diuji).
> >
> > ### Memuat Dataset Bawaan
> >
> > ```python
> > from sklearn import datasets
> >
> > iris = datasets.load_iris()      # classification
> > digits = datasets.load_digits()  # classification
> > # datasets.load_diabetes()       # regression
> >
> > digits.data.shape    # (1797, 64)
> > digits.target        # array([0, 1, 2, ..., 8, 9, 8])
> > ```
> >
> > Dataset adalah objek mirip **dictionary** berisi data dan metadata:
> >
> > - `.data`: array berukuran **(n_samples, n_features)**.
> > - `.target`: label/respons untuk masalah supervised.
> >
> > **Digits dataset**: tiap datapoint adalah gambar digit **8×8** piksel. Ada 10 kelas (0-9), sekitar 180 sampel per kelas, total **1797** sampel, **64 dimensi**, nilai fitur integer 0-16 (greyscale).
> >
> > ### Learning dan Predicting
> >
> > Tugasnya: diberi gambar, tebak digitnya. Di sklearn, **estimator** untuk classification adalah objek Python yang punya method `fit(X, y)` dan `predict(T)` (sebagian juga `predict_proba`). Contohnya `SVC` (support vector classification):
> >
> > ```python
> > from sklearn import svm
> >
> > clf = svm.SVC(gamma=0.001, C=100.)
> > clf.fit(digits.data[:-1], digits.target[:-1])  # semua kecuali gambar terakhir
> > clf.predict(digits.data[-1:])                  # array([8])
> > ```
> >
> > - `gamma` dan `C` adalah **parameter model** yang dipilih sebelum `fit`.
> > - `[:-1]` menyisihkan gambar terakhir untuk diprediksi, sedangkan `[-1:]` mengambilnya dengan tetap berbentuk array 2D.
> > - Slide bertanya: "Apakah kamu setuju dengan classifier ini?" Gambar 8×8 beresolusi rendah sehingga bahkan manusia bisa ragu.
> >
> > ### Satu Resep: load, split, fit, predict/score
> >
> > ```mermaid
> > flowchart LR
> >     L["load data"] --> S["train_test_split"]
> >     S --> F["fit"]
> >     F --> P["predict / score"]
> > ```
> >
> > ```python
> > from sklearn.datasets import load_iris
> > from sklearn.model_selection import train_test_split
> > from sklearn.neighbors import KNeighborsClassifier
> > from sklearn.cluster import KMeans
> >
> > X, y = load_iris(return_X_y=True)
> > X_train, X_test, y_train, y_test = train_test_split(X, y, random_state=0)
> >
> > knn = KNeighborsClassifier(n_neighbors=5).fit(X_train, y_train)
> > knn.score(X_test, y_test)    # 0.9736842105263158
> >
> > km = KMeans(n_clusters=3, n_init=10, random_state=0).fit(X)  # tanpa y
> > km.labels_[[0, 50, 100]]     # array([1, 0, 2], dtype=int32)
> > ```
> >
> > - **k-NN** (supervised) belajar dari `X` **dan** `y`; `score` mengembalikan akurasi pada data yang belum dilihat.
> > - **k-means** (unsupervised) hanya menerima `X`.
> > - `km.labels_` diambil pada indeks 0, 50, 100 (satu bunga per spesies). Hasil `[1, 0, 2]` berarti ketiganya jatuh di cluster berbeda. **Nomor cluster bersifat arbitrer**, bukan kode spesies, jadi tidak boleh langsung dibandingkan dengan `y`.

> [!cornell] #### Summary
>
> **Scikit-learn** adalah library ML Python di atas NumPy/SciPy dengan antarmuka seragam: tiap **estimator** dilatih dengan `fit` lalu dipakai dengan `predict` atau `score`. Dataset bawaan (iris, digits, diabetes) menyimpan fitur di `.data` berukuran (n_samples, n_features) dan label di `.target`. Resep umumnya **load → split → fit → predict/score**; **k-NN** butuh `X` dan `y`, sedangkan **k-means** hanya `X` dan menghasilkan nomor cluster yang arbitrer.

> [!ad-libitum]- Additional Information
>
> #### Pipeline
> `sklearn.pipeline.make_pipeline(StandardScaler(), KNeighborsClassifier())` menggabungkan preprocessing dan model menjadi satu estimator, sehingga scaler otomatis hanya di-fit pada training data.
>
> #### Cross-validation
> `cross_val_score(knn, X, y, cv=5)` mengevaluasi model pada 5 lipatan data, lebih stabil daripada satu kali split.
>
> #### Proyek Eksplorasi Mandiri
> 1. Ganti `n_neighbors` (1, 3, 5, 15) pada iris dan bandingkan `score`-nya.
> 2. Tampilkan `digits.images[-1]` dengan `plt.imshow` dan nilai sendiri tebakan SVC.
>
> #### Bacaan Lanjutan
> - Tutorial resmi: https://scikit-learn.org/stable/tutorial/index.html
> - Data School, *Getting started in scikit-learn with the iris dataset* (video)
