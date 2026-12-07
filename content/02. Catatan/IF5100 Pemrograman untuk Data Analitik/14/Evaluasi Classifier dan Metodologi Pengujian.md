---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5100 Pemrograman untuk Data Analitik]]

> [!cornell] Evaluasi Classifier dan Metodologi Pengujian
>
> > ## Questions/Cues
> >
> > - Mengapa akurasi training tidak cukup untuk menilai model?
> > - Kapan **accuracy** menyesatkan?
> > - Apa definisi **sensitivity, specificity, PPV, NPV**?
> > - Apa beda **leave-one-out** dan **repeated random subsampling**?
> > - Mengapa fungsi pengujian dibuat menerima parameter `method`?
> >
> > ## Reference Points
> >
> > - IF5100 — Classification (Pages 13-16, 23-26)
>
> > ### Training vs Test Accuracy
> >
> > Pada data voting 60 warga Amerika (simulasi), garis solid dan putus-putus sama-sama berakurasi **21/30 = 0.70** di training. Model kompleks berupa segmen-segmen garis:
> >
> > - Pada **training data**: akurasi **0.83**.
> > - Pada **data baru (test)**: akurasi **0.60**.
> >
> > Inilah **overfitting**: model mengikuti keunikan data training yang tidak berlaku umum. Performa harus diukur pada data yang **tidak dipakai melatih**.
> >
> > ### Kapan Accuracy Menyesatkan
> >
> > **Accuracy** masuk akal jika kedua kelas berukuran kira-kira sama, tetapi sangat buruk saat ada **class imbalance**. Jika suatu penyakit diderita **0.1%** populasi, model yang selalu menjawab "sehat" punya akurasi **0.999**, padahal tidak menemukan satu pun penderita.
> >
> > ### Metrik dari Confusion Matrix
> >
> > | | Prediksi positif | Prediksi negatif |
> > | --- | --- | --- |
> > | **Sebenarnya positif** | TP | FN |
> > | **Sebenarnya negatif** | FP | TN |
> >
> > | Metrik | Rumus | Pertanyaan |
> > | --- | --- | --- |
> > | **Sensitivity (recall)** | $TP/(TP+FN)$ | Berapa positif yang tertangkap? |
> > | **Specificity** | $TN/(TN+FP)$ | Berapa negatif yang benar ditolak? |
> > | **Positive predictive value (precision)** | $TP/(TP+FP)$ | Seberapa bisa dipercaya jawaban "positif"? |
> > | **Negative predictive value** | $TN/(TN+FN)$ | Seberapa bisa dipercaya jawaban "negatif"? |
> >
> > Pada contoh penyakit di atas, sensitivity model "selalu sehat" adalah **0**, sehingga kegagalannya langsung terlihat.
> >
> > ### Metodologi Pengujian
> >
> > Satu kali train/test split bisa kebetulan beruntung atau sial. Dua cara mendapat estimasi yang lebih andal:
> >
> > | | Leave-one-out (LOO) | Repeated random subsampling |
> > | --- | --- | --- |
> > | Prosedur | Untuk tiap dari $n$ contoh: latih pada $n-1$, uji pada 1 sisanya, gabungkan hasil | Ulangi $k$ kali: bagi acak 80/20, latih, uji, rata-ratakan |
> > | Cocok | Dataset **kecil** | Dataset **besar** (lebih murah) |
> > | Catatan | Butuh $n$ kali fit | Sebaran antar split menunjukkan stabilitas |
> >
> > ### Implementasi
> >
> > ```python
> > def leaveOneOut(examples, method, toPrint=True):
> >     truePos, falsePos, trueNeg, falseNeg = 0, 0, 0, 0
> >     for i in range(len(examples)):
> >         testCase = examples[i]
> >         trainingData = examples[0:i] + examples[i+1:]
> >         results = method(trainingData, [testCase])
> >         truePos += results[0]
> >         falsePos += results[1]
> >         trueNeg += results[2]
> >         falseNeg += results[3]
> >     if toPrint:
> >         getStats(truePos, falsePos, trueNeg, falseNeg)
> >     return truePos, falsePos, trueNeg, falseNeg
> >
> > def split80_20(examples):
> >     sampleIndices = random.sample(range(len(examples)), len(examples)//5)
> >     trainingSet, testSet = [], []
> >     for i in range(len(examples)):
> >         if i in sampleIndices:
> >             testSet.append(examples[i])
> >         else:
> >             trainingSet.append(examples[i])
> >     return trainingSet, testSet
> >
> > def randomSplits(examples, method, numSplits, toPrint=True):
> >     truePos, falsePos, trueNeg, falseNeg = 0, 0, 0, 0
> >     random.seed(0)
> >     for t in range(numSplits):
> >         trainingSet, testSet = split80_20(examples)
> >         results = method(trainingSet, testSet)
> >         truePos += results[0]
> >         falsePos += results[1]
> >         trueNeg += results[2]
> >         falseNeg += results[3]
> >     getStats(truePos/numSplits, falsePos/numSplits,
> >              trueNeg/numSplits, falseNeg/numSplits, toPrint)
> >     return (truePos/numSplits, falsePos/numSplits,
> >             trueNeg/numSplits, falseNeg/numSplits)
> > ```
> >
> > - `random.sample` memilih `len(examples)//5` indeks **berbeda** (20%) untuk test set.
> > - `random.seed(0)` membuat pembagian acak bisa **direproduksi**.
> > - `method` adalah fungsi apa pun berbentuk **(training, test) → (TP, FP, TN, FN)**. KNN dan logistic regression bisa diuji dengan kode yang sama.

> [!cornell] #### Summary
>
> Model harus dinilai pada **data yang tidak dipakai melatih**: akurasi 0.83 di training yang jatuh ke 0.60 di test menandakan **overfitting**. **Accuracy** menyesatkan saat kelas timpang, sehingga perlu **sensitivity, specificity, PPV, dan NPV**. Agar tidak bergantung pada satu split, pakai **leave-one-out** (data kecil) atau **repeated random subsampling** (data besar), yang dalam kode menerima classifier apa pun lewat parameter `method`.

> [!ad-libitum]- Additional Information
>
> #### k-fold Cross-validation
> Data dibagi $k$ lipatan, tiap lipatan sekali menjadi test set. Berbeda dengan random subsampling, setiap contoh dijamin diuji tepat satu kali. LOO adalah kasus $k = n$. `StratifiedKFold` menjaga proporsi kelas di tiap lipatan, penting untuk data timpang.
>
> #### Data Leakage
> Scaling, imputasi, atau seleksi fitur yang di-fit pada seluruh data sebelum split akan membuat skor test terlalu optimistis.
>
> #### Proyek Eksplorasi Mandiri
> 1. Tulis `getStats` yang mencetak keempat metrik dan aman terhadap pembagian nol.
> 2. Jalankan `randomSplits` dengan beberapa seed dan amati variasi akurasinya.
>
> #### Bacaan Lanjutan
> - Guttag, *Introduction to Computation and Programming Using Python*, 3rd ed., bab 26
> - scikit-learn: *Cross-validation* dan *Metrics and scoring*
