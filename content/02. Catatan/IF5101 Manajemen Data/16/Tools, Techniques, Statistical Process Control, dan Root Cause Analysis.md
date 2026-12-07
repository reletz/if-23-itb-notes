---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5101 Manajemen Data]]

> [!cornell] Tools, Techniques, Statistical Process Control, dan Root Cause Analysis
>
> > ## Questions/Cues
> >
> > - Apa saja **tools** data quality?
> > - Apa beda **preventive** dan **corrective** action?
> > - Apa itu **SPC** dan **control chart**?
> > - Apa itu **root cause analysis**?
> > - Apa karakteristik **metrik** yang baik?
> >
> > ## Reference Points
> >
> > - IF5101 — Data Quality (Pages 56-60)
> > - DAMA-DMBOK 2nd Edition, 2017, Chapter 13

> > ### Tools
> >
> > - **Data profiling tools**: statistik tingkat tinggi untuk mengenali pola dan penilaian awal.
> > - **Data querying tools**: kueri lebih dalam untuk menjawab pertanyaan dari profiling dan menemukan akar masalah.
> > - **Modeling and ETL tools**: desain model dan proses ETL berdampak langsung pada kualitas data.
> > - **Data quality rule templates**: menangkap ekspektasi data dan menjembatani komunikasi bisnis dan teknis.
> > - **Metadata repositories**: definisi kualitas data yang baik adalah metadata berharga.
> >
> > ### Techniques
> >
> > | Jenis | Isi |
> > | --- | --- |
> > | **Preventive actions** | Cegah data buruk masuk: kontrol entri, latih produsen data, tegakkan aturan, tuntut kualitas dari pemasok, tata kelola dan stewardship, change control formal |
> > | **Corrective actions** | Diterapkan setelah masalah terdeteksi. Isu harus diatasi secara sistemik di **akar masalahnya** untuk menekan biaya dan risiko koreksi. Bisa **otomatis** atau **manual** |
> > | **Quality check and audit code modules** | Modul kode yang dapat dibagikan dan digunakan ulang untuk menjalankan pemeriksaan dan audit berulang, diambil developer dari library |
> >
> > ### Statistical Process Control (SPC)
> >
> > **SPC** mengelola proses dengan menganalisis pengukuran variasi pada input, output, atau langkah proses. Dalam data quality, SPC berangkat dari asumsi bahwa **data adalah produk dari suatu proses**. SPC dipakai untuk **kontrol, deteksi, dan perbaikan**.
> >
> > Alat utamanya adalah **control chart**: grafik deret waktu dengan garis tengah (rata-rata) serta **batas kendali atas dan bawah** (UCL dan LCL) yang menggambarkan variabilitas. Pada proses yang stabil, pengukuran di luar batas kendali menandakan **special cause**, yaitu penyebab khusus yang harus dicari.
> >
> > ```mermaid
> > flowchart LR
> >     M["Ukur metrik<br/>dari waktu ke waktu"] --> C["Plot control chart<br/>(rata-rata, UCL, LCL)"] --> D{"Di luar<br/>batas?"}
> >     D -- "ya" --> SC["Special cause:<br/>root cause analysis"]
> >     D -- "tidak" --> OK["Proses stabil:<br/>pantau terus"]
> > ```
> >
> > ### Root Cause Analysis
> >
> > **Akar masalah** adalah faktor yang bila dihilangkan akan menghapus masalah itu sendiri. Root cause analysis memahami faktor yang berkontribusi dan cara kerjanya. Teknik umum: **analisis Pareto** (aturan 80/20), **diagram fishbone** (Ishikawa), **track and trace**, **process analysis**, dan **Five Whys**.
> >
> > ### Metrik yang Efektif
> >
> > Metrik sebaiknya memenuhi enam karakteristik:
> >
> > | Karakteristik | Arti |
> > | --- | --- |
> > | **Measurability** | Dapat dihitung |
> > | **Business relevance** | Relevan bagi konsumen data |
> > | **Acceptability** | Ada ambang untuk menentukan apakah data memenuhi harapan bisnis |
> > | **Accountability / stewardship** | Disetujui pemilik bisnis dan data steward |
> > | **Controllability** | Mencerminkan aspek bisnis yang dapat dikendalikan |
> > | **Trending** | Memungkinkan mengukur perbaikan dari waktu ke waktu |

> [!cornell] #### Summary
>
> Tools data quality meliputi **profiling, querying, ETL, rule template, dan metadata repository**. Tindakan **preventif** lebih murah daripada **korektif**, yang sebaiknya menyasar akar masalah. **SPC** dengan **control chart** (UCL, LCL, garis rata-rata) membedakan variasi normal dari special cause, lalu **root cause analysis** (Pareto, fishbone, Five Whys) mencari penyebabnya. Metrik yang baik terukur, relevan, memiliki ambang, disetujui, dapat dikendalikan, dan dapat dibandingkan dari waktu ke waktu.

> [!ad-libitum]- Additional Information
>
> #### Contoh Control Chart
>
> Slide 60 menampilkan control chart proses ETL (`TGT_TBL_ETL_DT`) dengan persentase default per hari. Garis tengah sekitar 0,1885 dan batas kendali sekitar 0,2106 (UCL) dan 0,1664 (LCL). Titik di luar batas menjadi sinyal untuk diselidiki, bukan otomatis kesalahan.
>
> #### Aturan Western Electric
>
> Selain titik di luar batas, pola seperti **delapan titik berturut-turut di satu sisi garis tengah** juga menandakan special cause.
>
> #### Proyek Eksplorasi Mandiri
>
> 1. Buat control chart dengan matplotlib dari log jumlah baris harian sebuah pipeline, lalu tandai titik di luar batas 3-sigma.
>
> #### Bacaan Lanjutan
>
> - Montgomery, D. *Introduction to Statistical Quality Control*.
> - Kaitan: [[Data Quality Activities - Operasi, Rule, dan SLA]].
