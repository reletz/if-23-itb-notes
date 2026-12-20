---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4054 Pengoperasian Sistem Perangkat Lunak]]

> [!cornell] Error Budgets, Composite Reliability and Budget Policy
>
> > ## Questions/Cues
> >
> > - Berapa downtime yang diizinkan tiap tingkat SLO?
> > - Bagaimana menghitung error budget dalam waktu dan jumlah request?
> > - Mengapa keandalan rantai lebih rendah dari tiap komponennya?
> > - Apa yang dilakukan saat budget habis?
> >
> > ## Reference Points
> >
> > - IF4054 SRE Foundations (Slides 16-21)

> > ### Dari SLI ke SLO
> >
> > Target dipilih dari **kebutuhan user** dan performa saat ini, dengan **rolling window** 28 atau 30 hari.
> >
> > | SLO | Downtime dalam 30 hari |
> > |---|---|
> > | 99% | 7.2 jam |
> > | 99.5% | 3.6 jam |
> > | 99.9% | 43.2 menit |
> > | 99.99% | 4.3 menit |
> >
> > ### Menghitung Error Budget
> >
> > Untuk SLO 99.9% selama 30 hari:
> >
> > - **Waktu**: 0.1% × 43.200 menit = **43.2 menit**.
> > - **Request**: 10 event/s ≈ 26 juta per 30 hari, jadi 0.1% ≈ **26.000 request buruk**.
> >
> > Budget ini **boleh dibelanjakan** untuk deploy, eksperimen, dan chaos testing, asalkan sengaja, bukan tidak sengaja.
> >
> > ### Composite Reliability
> >
> > Komponen yang berantai **dikalikan**:
> >
> > ```mermaid
> > flowchart LR
> >     A["Ingest API<br/>99.9%"] --> K["Kafka<br/>99.9%"] --> F["Freshness pipeline<br/>99.5%"] --> E["End to end<br/>99.3%"]
> > ```
> >
> > 0.999 × 0.999 × 0.995 ≈ 0.993. End-to-end selalu lebih rendah daripada mata rantai mana pun.
> >
> > ### Error Budget Policy
> >
> > | Kondisi budget | Tindakan |
> > |---|---|
> > | Sehat | Rilis fitur, jalankan eksperimen chaos |
> > | Terpakai lebih dari separuh | Hanya perubahan berisiko rendah yang di-review |
> > | Habis | Freeze fitur, perbaiki reliability |
> >
> > Kebijakan ini **disepakati sebelum insiden** oleh developer dan operator.
> >
> > ### Latihan Hitung
> >
> > **Ingest API** ber-SLO 99.5% mengalami outage total 2 jam. Budget = 0.5% × 43.200 = **216 menit**. Terpakai 120/216 = **55.6%**, lebih dari separuh, jadi hanya perubahan berisiko rendah.
> >
> > **Dashboard hijau**: consumer macet sejak 02:00. SLI **freshness** baru merah sekitar **03:00** (data berumur 60 menit). Dengan SLO 99%, budget = **432 menit**. Sampai 08:00 ada 300 menit buruk, sekitar **69%** budget habis dalam satu malam.

> [!cornell] #### Summary
>
> Error budget adalah jatah kegagalan yang boleh dibelanjakan: 99.9% per 30 hari = **43.2 menit**. Keandalan rantai **dikalikan** sehingga lebih rendah dari tiap komponen. **Error budget policy** yang disepakati di muka menentukan apakah tim boleh terus merilis, harus berhati-hati, atau **freeze**.

> [!ad-libitum]- Additional Information
>
> #### Target Komponen dari Target End-to-End
> Jika end-to-end harus 99.9% dan ada tiga komponen serial, masing-masing kira-kira butuh 99.97%. Redundansi paralel membalik rumusnya: dua replika independen 99% memberi 1 − 0.01² = 99.99%, sejauh kegagalannya benar-benar independen.
>
> #### Proyek Eksplorasi Mandiri
> 1. Buat spreadsheet kalkulator budget (waktu dan request) untuk beberapa tingkat SLO.
>
> #### Bacaan Lanjutan
> - Google — *The SRE Workbook*, bab *Error Budget Policy*.
