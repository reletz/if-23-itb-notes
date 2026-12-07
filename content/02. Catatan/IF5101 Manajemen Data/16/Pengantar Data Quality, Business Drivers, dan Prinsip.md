---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5101 Manajemen Data]]

> [!cornell] Pengantar Data Quality, Business Drivers, dan Prinsip
>
> > ## Questions/Cues
> >
> > - Apa yang dimaksud **data quality**?
> > - Mengapa **kualitas data** tidak bisa diasumsikan begitu saja?
> > - Apa **business drivers** dan **goals**-nya?
> > - Apa saja **prinsip** data quality management?
> >
> > ## Reference Points
> >
> > - IF5101 — Data Quality (Pages 1-12)
> > - DAMA-DMBOK 2nd Edition, 2017, Chapter 13

> > ### Asumsi yang Perlu Diuji
> >
> > Setiap klaim tentang nilai data mengandaikan bahwa data itu **andal dan tepercaya**, yaitu berkualitas tinggi. Asumsi ini bisa runtuh karena: kurangnya pemahaman tentang dampak data buruk bagi keberhasilan organisasi, perencanaan yang buruk, desain sistem yang **terkotak-kotak (siloed)**, proses pengembangan yang tidak konsisten, dokumentasi yang tidak lengkap, minimnya standar, dan **lemahnya governance**.
> >
> > ### Program, Bukan Proyek
> >
> > Semua disiplin data management ikut menentukan kualitas data, dan tujuan semuanya adalah data berkualitas tinggi. **Data Quality Management** mirip *continuous quality management* pada produk lain: mengelola data sepanjang siklus hidupnya dengan menetapkan standar, membangun kualitas ke dalam proses yang membuat, mengubah, dan menyimpan data, lalu mengukur data terhadap standar. Seperti governance, ini adalah **program** yang berjalan terus, mencakup pekerjaan proyek dan pemeliharaan, serta komunikasi dan pelatihan. Keberhasilan jangka panjang bergantung pada perubahan **budaya** organisasi menuju pola pikir kualitas.
> >
> > ```mermaid
> > flowchart LR
> >     S["Standar"] --> P["Bangun kualitas<br/>ke dalam proses"] --> M["Ukur terhadap<br/>standar"] --> I["Perbaiki"] --> S
> > ```
> >
> > ### Business Drivers
> >
> > - Meningkatkan **nilai** data dan peluang penggunaannya.
> > - Mengurangi **risiko dan biaya** akibat data buruk.
> > - Meningkatkan **efisiensi dan produktivitas** organisasi.
> > - Menjaga dan meningkatkan **reputasi**.
> >
> > Organisasi yang ingin mengambil nilai dari datanya menyadari bahwa data berkualitas tinggi **lebih berharga** daripada data berkualitas rendah.
> >
> > ### Goals
> >
> > 1. Pendekatan terkelola agar data **fit for purpose**, sesuai kebutuhan konsumen data.
> > 2. Menetapkan standar dan spesifikasi kontrol kualitas sebagai bagian siklus hidup data.
> > 3. Mendefinisikan dan menerapkan proses untuk **mengukur, memantau, dan melaporkan** level kualitas.
> > 4. Mengidentifikasi dan mengadvokasi peluang perbaikan melalui perubahan proses dan sistem.
> >
> > ### Prinsip
> >
> > | Prinsip | Inti |
> > | --- | --- |
> > | **Criticality** | Fokus pada data paling kritis bagi perusahaan dan pelanggan |
> > | **Lifecycle management** | Kualitas dikelola dari pembuatan atau pengadaan hingga pembuangan |
> > | **Prevention** | Cegah kesalahan, jangan hanya memperbaiki catatan |
> > | **Root cause remediation** | Atasi akar masalah, bukan gejalanya |
> > | **Governance** | Aktivitas governance dan kualitas saling mendukung |
> > | **Standards-driven** | Persyaratan dinyatakan sebagai standar yang **terukur** |
> > | **Objective measurement and transparency** | Pengukuran objektif dan konsisten |
> > | **Embedded in business processes** | Pemilik proses bisnis bertanggung jawab atas kualitas output-nya |
> > | **Systematically enforced** | Pemilik sistem menegakkan persyaratan kualitas secara sistematis |
> > | **Connected to service levels** | Pelaporan dan manajemen isu masuk ke **SLA** |
> >
> > ### Definisi Data Quality
> >
> > Istilah ini merujuk pada **karakteristik** data berkualitas tinggi dan juga pada **proses** untuk mengukur atau memperbaikinya. Data berkualitas tinggi bila memenuhi harapan dan kebutuhan konsumennya, yaitu **fit for purpose**. Kualitas karenanya bergantung pada **konteks** dan kebutuhan konsumen. Tantangannya, harapan kualitas sering tidak diketahui sehingga profesional harus memahami kebutuhan pelanggan mereka dan cara mengukurnya.
> >
> > ### Critical Data
> >
> > Data kritis dinilai dari apakah dibutuhkan untuk: (1) **pelaporan regulasi**, (2) **pelaporan keuangan**, (3) **kebijakan bisnis**, (4) **operasi berkelanjutan**, dan (5) **strategi bisnis**, terutama diferensiasi kompetitif. **Master data** kritis menurut definisi. Elemen data juga dapat dinilai dari proses yang mengonsumsinya, laporan tempat ia muncul, atau risiko finansial, regulasi, dan reputasi bila terjadi kesalahan.

> [!cornell] #### Summary
>
> **Data quality** adalah kesesuaian data dengan kebutuhan konsumen (**fit for purpose**), sekaligus proses untuk mengukur dan memperbaikinya. Ia didorong oleh **nilai, risiko, efisiensi, dan reputasi**, dan dijalankan sebagai **program berkelanjutan** dengan prinsip pencegahan, pengukuran objektif, pengelolaan siklus hidup, dan penanganan **akar masalah**. Fokus pertama adalah **data kritis**.

> [!ad-libitum]- Additional Information
>
> #### Mengapa Data Buruk Mahal
>
> Biaya data buruk biasanya muncul sebagai keputusan yang salah dan pekerjaan rekonsiliasi manual yang berulang, bukan sebagai satu angka tunggal.
>
> #### Proyek Eksplorasi Mandiri
>
> 1. Pilih satu tabel di sistem akademik kampus, lalu tuliskan tiga aturan kualitas untuk kolom-kolom paling kritisnya.
>
> #### Bacaan Lanjutan
>
> - DAMA-DMBOK2, Chapter 13.
> - Kaitan: [[Data Governance Maturity Model - IBM dan Stanford]] dan [[Prinsip dan Tantangan Data Management]].
