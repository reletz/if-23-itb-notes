---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5100 Pemrograman untuk Data Analitik]]

> [!cornell] Studi Kasus KNN - Marathon dan Titanic
>
> > ## Questions/Cues
> >
> > - Bagaimana pelari marathon direpresentasikan sebagai contoh berlabel?
> > - Mengapa **baseline** penting sebelum menilai classifier?
> > - Apa fitur dan label pada dataset Titanic?
> > - Berapa performa KNN ($k = 3$) pada Titanic dengan dua metode pengujian?
> > - Apa yang bisa disimpulkan dari angka tersebut?
> >
> > ## Reference Points
> >
> > - IF5100 — Classification (Pages 17-22, 27-28)
>
> > ### Menebak Gender Pelari
> >
> > Data `bm_results2012.csv` (Boston Marathon 2012):
> >
> > ```
> > Name,Gender,Age,Div,Ctry,Time
> > Gebremariam Gebregziabher,M,27,14,ETH,142.93
> > Matebo Levy,M,22,2,KEN,133.10
> > Cherop Sharon,F,28,1,KEN,151.83
> > ```
> >
> > Tiap contoh adalah instance class `Runner`: **label** = gender, **vektor fitur** = (age, finishing time).
> >
> > ```python
> > class Runner(object):
> >     def __init__(self, name, gender, age, time):
> >         self._name = name
> >         self._feature_vec = np.array([age, time])
> >         self._label = gender
> >
> >     def feature_dist(self, other):   # Euclidean
> >         return ((self._feature_vec - other._feature_vec)**2).sum()**0.5
> >
> >     def get_age(self):      return self._feature_vec[0]
> >     def get_time(self):     return self._feature_vec[1]
> >     def get_label(self):    return self._label
> >     def get_features(self): return self._feature_vec
> >
> >     def __str__(self):
> >         return (f'{self._name}: {self.get_age()}, '
> >                 f'{self.get_time()}, {self._label}')
> >
> > def build_marathon_examples(file_name):
> >     df = pd.read_csv(file_name)
> >     return [Runner(row['Name'], row['Gender'], row['Age'], row['Time'])
> >             for index, row in df.iterrows()]
> > ```
> >
> > Satu-satunya method yang menarik adalah `feature_dist`, yaitu jarak Euclidean antar vektor fitur dua pelari. Data lalu dibagi **80% training** dan **20% held-out test** dengan `divide_80_20`.
> >
> > ### Baseline
> >
> > Sekitar **58%** pelari di training set adalah laki-laki. Menebak "male" terus-menerus sudah memberi akurasi sekitar 58%. Classifier secanggih apa pun harus **mengalahkan baseline ini** agar berarti.
> >
> > ### Bencana Titanic
> >
> > RMS Titanic tenggelam di Atlantik Utara pada pagi 15 April 1912 setelah menabrak gunung es. Dari 1.300 penumpang, **812 meninggal** (kru: 703 dari 918).
> >
> > - Database: **1046 penumpang**.
> > - Fitur: **kelas kabin** (1, 2, 3), **usia**, **gender**.
> > - Label: Survived atau Died.
> > - Baseline "selalu Died": akurasi di atas **62%** untuk penumpang dan di atas 76% untuk kru.
> >
> > ### Mencoba KNN
> >
> > `KNearestClassify(training, testSet, label, k)` memprediksi apakah tiap contoh di test set berlabel `label`, lalu mengembalikan jumlah TP, FP, TN, FN. Fungsi lambda membungkusnya agar sesuai bentuk `method`:
> >
> > ```python
> > knn = lambda training, testSet: \
> >     KNearestClassify(training, testSet, 'Survived', 3)
> >
> > numSplits = 10
> > randomSplits(examples, knn, numSplits)  # rata-rata 10 split 80/20
> > leaveOneOut(examples, knn)              # leave-one-out
> > ```
> >
> > | Metrik ($k = 3$) | 10 split 80/20 | Leave-one-out |
> > | --- | --- | --- |
> > | Accuracy | 0.766 | 0.769 |
> > | Sensitivity | 0.67 | 0.663 |
> > | Specificity | 0.836 | 0.842 |
> > | Pos. Pred. Val. | 0.747 | 0.743 |
> >
> > Kesimpulan:
> >
> > - **Jauh lebih baik** daripada baseline 62%.
> > - **Hampir tidak ada beda** antara kedua metode pengujian.
> > - Specificity lebih tinggi daripada sensitivity: model lebih pandai mengenali yang meninggal daripada menemukan yang selamat.
> >
> > Fungsi `randomSplits` dan `leaveOneOut` dijelaskan di [[Evaluasi Classifier dan Metodologi Pengujian]].

> [!cornell] #### Summary
>
> Studi kasus ini merepresentasikan data nyata sebagai objek berfitur dan berlabel: pelari marathon (age, time → gender) dan penumpang Titanic (kelas, usia, gender → selamat atau tidak). Selalu bandingkan dengan **baseline** tebakan kelas mayoritas (58% marathon, 62% Titanic). **KNN $k=3$** pada Titanic mencapai akurasi sekitar **0.77**, jauh di atas baseline, dengan hasil serupa antara **10 random split** dan **leave-one-out**.

> [!ad-libitum]- Additional Information
>
> #### Skala Fitur pada Marathon
> Usia dan waktu tempuh punya rentang berbeda, sehingga waktu cenderung mendominasi jarak Euclidean (masalah yang sama dengan jumlah kaki pada contoh hewan). Coba standardisasi sebelum menghitung jarak. Pada Titanic, usia (puluhan) juga jauh lebih besar skalanya daripada fitur 0/1 untuk kelas dan gender.
>
> #### `divide_80_20` dan `split80_20`
> Keduanya melakukan hal yang sama dengan nama berbeda: mengambil 20% indeks acak sebagai test set. Menyimpan `sample_indices` sebagai `set` mempercepat pengecekan `i in ...`.
>
> #### Proyek Eksplorasi Mandiri
> 1. Latih KNN pada Titanic (misalnya `seaborn.load_dataset("titanic")`, yang isinya berbeda dari dataset kuliah) dengan beberapa nilai $k$.
> 2. Ulangi dengan dan tanpa scaling, lalu bandingkan sensitivity-nya.
>
> #### Bacaan Lanjutan
> - Guttag, *Introduction to Computation and Programming Using Python*, 3rd ed., bab 26
