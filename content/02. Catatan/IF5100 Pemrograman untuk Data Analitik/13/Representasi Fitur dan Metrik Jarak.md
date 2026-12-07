---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5100 Pemrograman untuk Data Analitik]]

> [!cornell] Representasi Fitur dan Metrik Jarak
>
> > ## Questions/Cues
> >
> > - Apa itu **feature engineering** dan **signal-to-noise ratio**?
> > - Mengapa model reptil tidak selalu bisa dibuat sempurna dari fitur yang ada?
> > - Apa rumus **Minkowski metric**, dan apa kasus khususnya?
> > - Mengapa alligator tampak lebih dekat ke dart frog daripada ke ular?
> > - Apa saja keputusan desain yang memengaruhi definisi jarak?
> >
> > ## Reference Points
> >
> > - IF5100 — Introduction to Machine Learning (Pages 24-33)
>
> > ### Representasi Fitur
> >
> > Fitur **tidak pernah menggambarkan situasi secara lengkap**. **Feature engineering** adalah upaya merepresentasikan contoh sebagai **feature vector** yang memudahkan generalisasi.
> >
> > Misalnya ada 100 contoh mahasiswa untuk memprediksi siapa yang akan dapat A:
> >
> > - Fitur yang membantu: IPK, pengalaman pemrograman sebelumnya (walau bukan prediktor sempurna).
> > - Fitur yang bisa menyebabkan **overfit**: bulan lahir, tinggi badan.
> >
> > Tujuannya memaksimalkan rasio informasi berguna terhadap informasi tidak relevan, yaitu **Signal-to-Noise Ratio (SNR)**.
> >
> > ### Contoh: Apakah Hewan Ini Reptil?
> >
> > Fitur yang tersedia: egg-laying, scales, poisonous, cold-blooded, jumlah kaki. Labelnya: reptile atau bukan.
> >
> > - Model "punya sisik, cold-blooded, dan kaki 0 atau 4" **gagal** pada salmon dan python: keduanya punya nilai **identik** pada fitur yang dipakai, tetapi labelnya berbeda. Tidak ada cara mudah menambah aturan untuk membedakannya.
> > - Model yang lebih baik: **punya sisik dan cold-blooded**. Tidak sempurna, tetapi **tidak ada false negative** (semua yang diklasifikasi bukan reptil memang bukan reptil), dengan beberapa **false positive** (salmon dianggap reptil).
> >
> > Pelajarannya: model sederhana dengan jenis kesalahan yang bisa kita terima sering lebih berguna daripada aturan rumit yang dipaksakan.
> >
> > ### Mengukur Jarak
> >
> > Keputusan dalam feature engineering:
> >
> > - Fitur mana yang dimasukkan dan mana yang hanya menambah noise.
> > - **Bagaimana mengukur jarak** antar contoh (dan antara classifier dengan contoh baru).
> > - **Bobot** tiap dimensi vektor fitur, yang langsung mengubah definisi jarak.
> >
> > Jarak dipakai untuk mengelompokkan contoh yang berdekatan (data tak berlabel) atau mencari permukaan pemisah (data berlabel).
> >
> > ### Minkowski Metric
> >
> > $$dist(X_1, X_2, p) = \left(\sum_{k=1}^{len} \left| X_{1k} - X_{2k} \right|^p\right)^{1/p}$$
> >
> > - $p = 1$: **Manhattan distance** (jumlah selisih absolut, seperti berjalan di grid kota).
> > - $p = 2$: **Euclidean distance** (jarak garis lurus).
> >
> > ```python
> > def minkowski_dist(v1, v2, p):
> >     return sum(abs(a - b) ** p for a, b in zip(v1, v2)) ** (1 / p)
> > ```
> >
> > ### Jarak Euclidean Antar Hewan
> >
> > Urutan fitur: [egg-laying, scales, poisonous, cold-blooded, jumlah kaki].
> >
> > ```python
> > rattlesnake     = [1, 1, 1, 1, 0]
> > boa_constrictor = [0, 1, 0, 1, 0]
> > dart_frog       = [1, 0, 1, 0, 4]
> > alligator       = [1, 1, 0, 1, 4]
> > ```
> >
> > | | rattlesnake | boa | dart frog | alligator |
> > | --- | --- | --- | --- | --- |
> > | rattlesnake | - | 1.414 | 4.243 | 4.123 |
> > | boa | 1.414 | - | 4.472 | 4.123 |
> > | dart frog | 4.243 | 4.472 | - | 1.732 |
> > | alligator | 4.123 | 4.123 | 1.732 | - |
> >
> > Dua ular jelas jauh lebih dekat satu sama lain daripada ke dart frog. Namun setelah alligator ditambahkan, ia **lebih dekat ke dart frog (1.732) daripada ke ular (4.123)**. Mengapa?
> >
> > - Alligator berbeda dari frog di **3 fitur** biner, dari boa hanya **2 fitur**.
> > - Tetapi skala "kaki" adalah 0-4, sedangkan fitur lain 0-1. Selisih kaki 4 menyumbang $4^2 = 16$ ke jarak kuadrat, sehingga **mendominasi**.
> >
> > ### Perbaikan: Jadikan Kaki Fitur Biner
> >
> > Ubah "jumlah kaki" menjadi punya kaki (1) atau tidak (0):
> >
> > | | rattlesnake | boa | dart frog | alligator |
> > | --- | --- | --- | --- | --- |
> > | rattlesnake | - | 1.414 | 1.732 | 1.414 |
> > | boa | 1.414 | - | 2.236 | 1.414 |
> > | dart frog | 1.732 | 2.236 | - | 1.732 |
> > | alligator | 1.414 | 1.414 | 1.732 | - |
> >
> > Sekarang alligator lebih dekat ke ular daripada ke dart frog, jauh lebih masuk akal. **Feature engineering matters!** Data dan algoritmanya sama, hanya representasinya yang berubah.

> [!cornell] #### Summary
>
> Kualitas model sangat ditentukan **representasi fitur**: pilih fitur dengan **signal-to-noise ratio** tinggi, karena fitur tak relevan memicu **overfit** dan fitur yang kurang membuat contoh berbeda tampak identik. Kemiripan diukur dengan metrik jarak, umumnya **Minkowski** ($p=1$ Manhattan, $p=2$ Euclidean). Skala fitur memengaruhi jarak: fitur "jumlah kaki" berskala 0-4 mendominasi fitur biner sehingga alligator tampak dekat dengan dart frog, dan mengubahnya menjadi biner memperbaiki hasil.

> [!ad-libitum]- Additional Information
>
> #### Feature Scaling
> Selain membinerkan, skala bisa disamakan dengan **min-max scaling** (ke rentang 0-1) atau **standardization** (mean 0, standar deviasi 1). Di scikit-learn: `MinMaxScaler` dan `StandardScaler`. Fit scaler **hanya pada training set** agar informasi test set tidak bocor. Lihat juga [[Normalisasi, Encoding, dan Binning]].
>
> #### Metrik Lain
> **Chebyshev** ($p \to \infty$) mengambil selisih terbesar; **cosine similarity** membandingkan arah vektor (umum untuk teks); **Hamming** menghitung posisi yang berbeda (data kategorikal/biner).
>
> #### Proyek Eksplorasi Mandiri
> 1. Hitung ulang kedua tabel jarak dengan `minkowski_dist`, lalu coba $p = 1$. Apakah kesimpulannya berubah?
> 2. Beri bobot pada tiap fitur dan cari bobot yang membuat reptil paling terpisah dari non-reptil.
>
> #### Bacaan Lanjutan
> - Guttag, *Introduction to Computation and Programming Using Python*, 3rd ed., bab 24
