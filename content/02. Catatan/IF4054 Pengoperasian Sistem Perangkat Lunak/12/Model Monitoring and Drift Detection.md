---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4054 Pengoperasian Sistem Perangkat Lunak]]

> [!cornell] Model Monitoring and Drift Detection
>
> > ## Questions/Cues
> >
> > - Mengapa degradasi model disebut kegagalan diam-diam?
> > - Apa beda covariate shift, label shift, dan concept drift?
> > - Uji statistik apa yang dipakai untuk tiap jenis fitur?
> > - Tiga lapis monitoring itu apa saja?
> >
> > ## Reference Points
> >
> > - IF4054 ML in Production (Slides 14-22)

> > ### Silent Failure
> >
> > Model yang terdegradasi **tidak crash** dan tidak melempar exception. Prediksi tetap keluar, akurasi turun perlahan, dan baru ketahuan ketika sistem hilir gagal. "Unlike software bugs, model bugs do not throw exceptions." Drift juga bisa **dipicu penyerang** lewat manipulasi input yang sistematis.
> >
> > ### Distribution Shift
> >
> > Model belajar dari distribusi training P(X, Y) tetapi di produksi bertemu P′(X, Y). Penyebab di SCAP: **musim**, **sensor menua atau diganti**, **pola pemakaian gedung berubah**, dan **pergeseran populasi**.
> >
> > | Jenis | Definisi | Arti |
> > |---|---|---|
> > | **Covariate shift** | P′(X) ≠ P(X) | Nilai fitur bergeser, hubungan ke label stabil |
> > | **Label shift** | P′(Y) ≠ P(Y) | Laju anomali berubah, wujud anomali tetap |
> > | **Concept drift** | P′(Y&#124;X) ≠ P(Y&#124;X) | Definisi "anomali" berubah mendasar |
> >
> > ### Uji Statistik
> >
> > | Uji | Input | Sinyal |
> > |---|---|---|
> > | **KS test** | Kontinu | p-value < 0.05 → drift |
> > | **Chi-square** | Kategorikal | Pergeseran pada fitur diskrit |
> > | **PSI** | Apa saja | PSI > 0.2 → pergeseran signifikan |
> > | **MMD** | Dimensi tinggi | Drift multivariat |
> >
> > Praktisnya: KS + PSI untuk fitur sensor numerik, chi-square untuk `building_id` dan `sensor_type`.
> >
> > ### Tiga Lapis Monitoring
> >
> > ```mermaid
> > flowchart LR
> >     D["Data drift<br/>peringatan dini"] --> P["Prediction drift<br/>curigai model"] --> Q["Model quality drift<br/>butuh ground truth"]
> > ```
> >
> > - **Data drift** — terdeteksi sebelum prediksi; aksinya antrekan trigger retrain.
> > - **Prediction drift** — distribusi output berubah; aksinya cari akar masalah.
> > - **Quality drift** — akurasi nyata diukur; paling andal, tetapi ground truth datang **terlambat** (jam sampai hari).
> >
> > ### Evidently AI
> >
> > Framework open-source dengan dua mode: **Reports** (HTML) dan **Test Suites** (untuk CI). Preset: `DataDriftPreset`, `DataQualityPreset`, `RegressionPreset`, `ClassificationPreset`.
> >
> > ```python
> > report = Report(metrics=[DataDriftPreset()])
> > report.run(reference_data=ref_df,   # distribusi training
> >            current_data=cur_df)     # input inference terbaru
> > report.save_html("reports/drift_week12.html")
> > ```
> >
> > ### Kasus Pekan Ujian
> >
> > Model dilatih Maret, sekarang September dan CO₂ melonjak karena gedung penuh. Ini **covariate shift**. `co2_max_1h` dengan PSI 0.31 berarti distribusinya bergeser signifikan sehingga perlu investigasi dan trigger retrain. Namun jangan langsung retrain dengan data saat ini: datanya **musiman** dan belum tentu berlabel, sehingga model bisa belajar menganggap kondisi abnormal sebagai normal.

> [!cornell] #### Summary
>
> Degradasi model terjadi **tanpa error**. Shift dibedakan menjadi **covariate, label, dan concept drift**, dideteksi dengan **KS, chi-square, PSI, atau MMD**. Monitoring berlapis pada **data, prediksi, dan kualitas model**, dengan ground truth sebagai sinyal terkuat tetapi terlambat. **Evidently AI** membandingkan data referensi dengan data terkini.

> [!ad-libitum]- Additional Information
>
> #### Menghitung PSI
> PSI = Σ (p_i − q_i) · ln(p_i / q_i), dengan p proporsi data terkini dan q data referensi pada bin ke-i. Aturan umum: < 0.1 stabil, 0.1–0.2 perlu diperhatikan, > 0.2 signifikan. Pada sampel sangat besar, KS test cenderung "signifikan" untuk pergeseran kecil yang tidak penting.
>
> #### Proyek Eksplorasi Mandiri
> 1. Buat data referensi dan data yang digeser, jalankan `DataDriftPreset`, lalu bandingkan dengan PSI hitungan sendiri.
>
> #### Bacaan Lanjutan
> - evidentlyai.com/docs.
> - Huyen — *Designing Machine Learning Systems*, Bab 8.
