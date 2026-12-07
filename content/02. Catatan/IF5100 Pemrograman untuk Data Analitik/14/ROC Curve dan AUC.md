---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5100 Pemrograman untuk Data Analitik]]

> [!cornell] ROC Curve dan AUC
>
> > ## Questions/Cues
> >
> > - Apa itu **TPR** dan **FPR**, dan bagaimana menghitungnya dari satu cutoff?
> > - Bagaimana membangun **ROC curve** dari banyak cutoff?
> > - Bagaimana membaca posisi kurva terhadap diagonal dan pojok kiri atas?
> > - Apa arti probabilistik dari **AUC**?
> > - Bagaimana `buildROC` bekerja?
> >
> > ## Reference Points
> >
> > - IF5100 — Classification (Pages 40-48)
>
> > ### Langkah 1: Satu Cutoff
> >
> > Contoh mainan 10 penumpang (4 selamat, 6 tidak), diurutkan menurut $P(Survived)$:
> >
> > | Nama | P(Survived) | Sebenarnya | Prediksi ($p = 0.5$) | Outcome |
> > | --- | --- | --- | --- | --- |
> > | A | 0.95 | Survived | Survived | TP |
> > | B | 0.85 | Survived | Survived | TP |
> > | C | 0.70 | Died | Survived | FP |
> > | D | 0.60 | Survived | Survived | TP |
> > | E | 0.55 | Died | Survived | FP |
> > | F | 0.40 | Survived | Died | FN |
> > | G | 0.30 | Died | Died | TN |
> > | H | 0.20 | Died | Died | TN |
> > | I | 0.15 | Died | Died | TN |
> > | J | 0.05 | Died | Died | TN |
> >
> > TP = 3, FN = 1, FP = 2, TN = 4.
> >
> > - **TPR** $= TP/(TP+FN) = 3/4 = 0.75$: porsi korban selamat yang tertangkap (sama dengan **sensitivity**).
> > - **FPR** $= FP/(FP+TN) = 2/6 = 0.33$: porsi yang meninggal tetapi salah ditandai (sama dengan **1 - specificity**).
> >
> > Satu cutoff menghasilkan **satu titik** (0.33, 0.75).
> >
> > ### Langkah 2: Semua Cutoff
> >
> > | Cutoff $p$ | Diprediksi "Survived" | TP | FP | TPR | FPR |
> > | --- | --- | --- | --- | --- | --- |
> > | 1.00 | 0 | 0 | 0 | 0.00 | 0.00 |
> > | 0.90 | 1 | 1 | 0 | 0.25 | 0.00 |
> > | 0.75 | 2 | 2 | 0 | 0.50 | 0.00 |
> > | 0.65 | 3 | 2 | 1 | 0.50 | 0.17 |
> > | 0.58 | 4 | 3 | 1 | 0.75 | 0.17 |
> > | 0.50 | 5 | 3 | 2 | 0.75 | 0.33 |
> > | 0.35 | 6 | 4 | 2 | 1.00 | 0.33 |
> > | 0.10 | 9 | 4 | 5 | 1.00 | 0.83 |
> > | 0.00 | 10 | 4 | 6 | 1.00 | 1.00 |
> >
> > Menurunkan $p$ membuat lebih banyak yang diprediksi selamat, sehingga TP dan FP **hanya bisa naik**: titik bergerak ke atas atau ke kanan.
> >
> > ### Langkah 3: Plot
> >
> > Tiap baris menjadi satu titik ($x$ = FPR, $y$ = TPR). Hubungkan dari (0,0) ke (1,1): itulah **ROC (Receiver Operating Characteristic) curve**. Diagonal putus-putus adalah model yang menebak acak (TPR = FPR untuk semua cutoff).
> >
> > ### Cara Membaca
> >
> > - **Makin dekat pojok kiri atas, makin baik**: TPR tinggi dengan FPR rendah. Titik (0,1) sempurna.
> > - **Di diagonal**: sama dengan menebak, tidak belajar apa-apa.
> > - **Di bawah diagonal**: lebih buruk dari menebak; balik prediksinya dan model menjadi bagus.
> > - $p = 1$ berada di (0,0), $p = 0$ di (1,1). **Memilih cutoff = memilih titik** pada kurva.
> >
> > ### AUC: Area Under the Curve
> >
> > Satu angka untuk **semua cutoff**:
> >
> > - **1.0** sempurna, **0.5** tebakan acak (tidak ada kemampuan memisahkan), mendekati **0** berarti salah secara konsisten (bisa dibalik).
> > - **Makna**: ambil satu korban selamat dan satu yang meninggal secara acak, AUC adalah **peluang model memberi skor lebih tinggi pada yang selamat**.
> >
> > Pada contoh mainan ada $4 \times 6 = 24$ pasangan. Yang selamat menang di 21 pasangan: A menang 6, B 6, D 5 (kalah dari C), F 4 (kalah dari C dan E). Jadi **AUC = 21/24 = 0.875**.
> >
> > ### Implementasi
> >
> > ```python
> > def buildROC(trainingSet, testSet, title, plot=True):
> >     model = buildModel(trainingSet, True)
> >     xVals, yVals = [], []
> >     p = 0.0
> >     while p <= 1.0:
> >         truePos, falsePos, trueNeg, falseNeg = \
> >             applyModel(model, testSet, 'Survived', p)
> >         xVals.append(1.0 - specificity(trueNeg, falsePos))
> >         yVals.append(sensitivity(truePos, falseNeg))
> >         p += 0.01
> >     auroc = sklearn.metrics.auc(xVals, yVals)
> >     if plot:
> >         pylab.plot(xVals, yVals)
> >         pylab.plot([0, 1], [0, 1])
> >         pylab.title(title + '\nAUROC = ' + str(round(auroc, 3)))
> >         pylab.xlabel('1 - specificity')
> >         pylab.ylabel('Sensitivity')
> >     return auroc
> > ```
> >
> > Untuk model logistic regression Titanic pada satu split, **AUROC = 0.861**, artinya pemisahan antara yang selamat dan tidak sudah baik.

> [!cornell] #### Summary
>
> **ROC curve** memplot **TPR (sensitivity)** terhadap **FPR (1 - specificity)** untuk setiap cutoff, sehingga memperlihatkan seluruh trade-off model. Makin melengkung ke kiri atas makin baik; diagonal berarti menebak acak. **AUC** merangkumnya menjadi satu angka, yaitu peluang contoh positif acak diberi skor lebih tinggi daripada contoh negatif acak. Contoh mainan memberi **0.875** dan model logistic regression Titanic **0.861**.

> [!ad-libitum]- Additional Information
>
> #### Cara Praktis di sklearn
> `fpr, tpr, thr = sklearn.metrics.roc_curve(y_true, scores, pos_label='Survived')` mengevaluasi semua threshold yang relevan, dan `roc_auc_score` menghitung AUC langsung. Ini lebih akurat daripada loop `p += 0.01`: akumulasi float membuat nilai terakhir sedikit di atas 1.0 sehingga $p = 1.0$ terlewat.
>
> #### Precision-Recall Curve
> Pada data yang sangat timpang, ROC bisa tampak optimistis karena TN sangat banyak. **PR curve** sering lebih informatif.
>
> #### Proyek Eksplorasi Mandiri
> 1. Hitung AUC contoh mainan dengan aturan trapesium dan cocokkan dengan 0.875.
> 2. Plot ROC KNN dan logistic regression pada satu grafik.
>
> #### Bacaan Lanjutan
> - Guttag, bab 26
> - https://towardsdatascience.com/understanding-auc-roc-curve-68b2303cc9c5
