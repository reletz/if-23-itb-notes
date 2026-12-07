---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5100 Pemrograman untuk Data Analitik]]

> [!cornell] Logistic Regression untuk Klasifikasi
>
> > ## Questions/Cues
> >
> > - Apa yang diprediksi **logistic regression**, dan apa arti bobot positif/negatif?
> > - Apa fungsi `fit`, `coef_`, `predict_proba`, dan `classes_`?
> > - Apa itu **list comprehension**?
> > - Bagaimana performanya dibanding KNN pada Titanic?
> > - Apa efek mengubah **cutoff** probabilitas?
> >
> > ## Reference Points
> >
> > - IF5100 — Classification (Pages 29-39)
>
> > ### Konsep
> >
> > **Logistic regression** analog dengan linear regression, tetapi dirancang untuk memprediksi **probabilitas suatu kejadian**.
> >
> > - Variabel dependen bernilai berhingga, biasanya **0 atau 1**.
> > - Mencari **bobot** untuk tiap fitur: **positif** berarti berkorelasi positif dengan outcome, **negatif** berarti berkorelasi negatif, **besarnya** menunjukkan kekuatan korelasi.
> > - Pencarian bobot adalah masalah optimasi berbasis fungsi **log**; kita biarkan sklearn menyelesaikannya.
> >
> > Jumlah berbobot fitur dilewatkan ke kurva berbentuk S sehingga output $P(label = 1)$ selalu di antara 0 dan 1:
> >
> > $$P(y = 1) = \frac{1}{1 + e^{-(w_0 + w_1 x_1 + \dots + w_n x_n)}}$$
> >
> > (Rumus eksplisit ini tambahan; slide hanya menampilkan kurvanya.) **Cutoff** default $p = 0.5$: di atasnya diprediksi 1.
> >
> > ### Class `LogisticRegression`
> >
> > | Anggota | Fungsi |
> > | --- | --- |
> > | `fit(feature_vectors, labels)` | Melatih model, mengembalikan objek yang sudah fit |
> > | `coef_` | Bobot tiap fitur (satu baris per batas kelas) |
> > | `predict_proba(feature_vectors)` | Probabilitas tiap label, urut sesuai `classes_` |
> > | `classes_` | Label yang dikenal, misalnya `['Died' 'Survived']` |
> >
> > ```python
> > def buildModel(examples, toPrint=True):
> >     featureVecs, labels = [], []
> >     for e in examples:
> >         featureVecs.append(e.getFeatures())
> >         labels.append(e.getLabel())
> >     LogisticRegression = sklearn.linear_model.LogisticRegression
> >     model = LogisticRegression().fit(featureVecs, labels)
> >     if toPrint:
> >         print('model.classes_ =', model.classes_)
> >         for i in range(len(model.coef_)):
> >             print('For label', model.classes_[1])
> >             for j in range(len(model.coef_[0])):
> >                 print('  ', Passenger.featureNames[j], '=', model.coef_[0][j])
> >     return model
> >
> > def applyModel(model, testSet, label, prob=0.5):
> >     testFeatureVecs = [e.getFeatures() for e in testSet]
> >     probs = model.predict_proba(testFeatureVecs)
> >     truePos, falsePos, trueNeg, falseNeg = 0, 0, 0, 0
> >     for i in range(len(probs)):
> >         if probs[i][1] > prob:          # P(Survived)
> >             if testSet[i].getLabel() == label:
> >                 truePos += 1
> >             else:
> >                 falsePos += 1
> >         else:
> >             if testSet[i].getLabel() != label:
> >                 trueNeg += 1
> >             else:
> >                 falseNeg += 1
> >     return truePos, falsePos, trueNeg, falseNeg
> > ```
> >
> > `probs[i]` berbentuk `[P(Died), P(Survived)]`, jadi `probs[i][1]` adalah $P(Survived)$.
> >
> > **List comprehension** `[expr for x in L if syarat]` membuat list baru dengan mengevaluasi `expr` untuk tiap elemen `L`; klausa `if` opsional menyaring elemen. Contoh: `[x*x for x in range(10) if x%2 == 0]` menghasilkan `[0, 4, 16, 36, 64]`.
> >
> > ### Merangkai dan Hasilnya
> >
> > ```python
> > def lr(trainingData, testData, prob=0.5):
> >     model = buildModel(trainingData, False)
> >     return applyModel(model, testData, 'Survived', prob)
> >
> > randomSplits(examples, lr, 10)
> > leaveOneOut(examples, lr)
> > ```
> >
> > `lr` berbentuk sama dengan `knn`, sehingga fungsi pengujian yang sama dipakai tanpa diubah.
> >
> > | Metrik | KNN 80/20 | LR 80/20 | KNN LOO | LR LOO |
> > | --- | --- | --- | --- | --- |
> > | Accuracy | 0.766 | **0.804** | 0.769 | **0.786** |
> > | Sensitivity | 0.67 | **0.719** | 0.663 | **0.705** |
> > | Specificity | 0.836 | **0.859** | 0.842 | 0.842 |
> > | Pos. Pred. Val. | 0.747 | **0.767** | 0.743 | **0.754** |
> >
> > Performanya mirip (selisih beberapa poin), LR sedikit lebih baik, dan LR memberi **insight** lewat bobot fitur.
> >
> > ### Membaca Bobot Fitur
> >
> > Label `Survived`: C1 = **1.668**, C2 = **0.460**, C3 = **-0.503**, age = **-0.031**, male gender = **-2.395**.
> >
> > - **Kelas 1** dan **perempuan** menaikkan peluang selamat; usia berefek negatif kecil (per tahun).
> > - **Hati-hati**: fitur sering saling berkorelasi, jangan terlalu membaca bobot individual.
> >
> > ### Mengubah Cutoff
> >
> > | Metrik (satu split) | $p = 0.1$ | $p = 0.9$ |
> > | --- | --- | --- |
> > | Accuracy | 0.493 | 0.656 |
> > | Sensitivity | **0.976** | 0.176 |
> > | Specificity | 0.161 | **0.984** |
> > | Pos. Pred. Val. | 0.444 | **0.882** |
> >
> > - **Cutoff rendah**: sering menebak "Survived", hampir semua korban selamat tertangkap tetapi banyak alarm palsu.
> > - **Cutoff tinggi**: jarang menebak "Survived", sedikit alarm palsu tetapi sebagian besar yang selamat terlewat.
> >
> > **Cutoff adalah trade-off yang kita pilih sendiri.** Visualisasi seluruh trade-off ini dibahas di [[ROC Curve dan AUC]].

> [!cornell] #### Summary
>
> **Logistic regression** memprediksi **probabilitas** kelas dari jumlah berbobot fitur; di sklearn dilatih dengan `fit`, probabilitasnya diambil dengan `predict_proba` sesuai urutan `classes_`, dan bobotnya ada di `coef_`. Pada Titanic hasilnya **sedikit lebih baik dari KNN** (akurasi 0.804 vs 0.766) sekaligus **lebih informatif**: perempuan dan penumpang kelas 1 lebih mungkin selamat. Menggeser **cutoff** menukar **sensitivity** dengan **specificity**.

> [!ad-libitum]- Additional Information
>
> #### Regularisasi
> `LogisticRegression` sklearn secara default memakai regularisasi **L2** (diatur parameter `C`, makin kecil makin kuat). Akibatnya bobot dipengaruhi skala fitur, jadi standardisasi dulu bila ingin membandingkan besar bobot.
>
> #### Odds Ratio
> $e^{w}$ menunjukkan pengali odds saat fitur naik satu satuan. Untuk male gender, $e^{-2.395} \approx 0.09$: odds selamat laki-laki sekitar sepersebelas perempuan, dengan fitur lain tetap.
>
> #### Proyek Eksplorasi Mandiri
> 1. Cetak `predict_proba` untuk penumpang rekaanmu dan lihat efek mengubah kelas kabin.
> 2. Cari cutoff yang memaksimalkan akurasi pada validation set (bukan test set).
>
> #### Bacaan Lanjutan
> - scikit-learn User Guide: *Logistic regression*
> - Guttag, bab 26
