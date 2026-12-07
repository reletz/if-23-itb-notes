---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5101 Manajemen Data]]

> [!cornell] Mengukur Data Quality - Metrik, ISO 8000, dan Metadata
>
> > ## Questions/Cues
> >
> > - Bagaimana menyusun **metrik** data quality?
> > - Bagaimana menghitung metrik **completeness** dan **uniqueness**?
> > - Apa itu **ISO 8000**?
> > - Apa peran **metadata** dalam data quality?
> >
> > ## Reference Points
> >
> > - IF5101 — Data Quality (Pages 22-26)
> > - DAMA-DMBOK 2nd Edition, 2017, Chapter 13

> > ### Mengukur dan Mengorganisasi Metrik
> >
> > Bagian dari aktivitas data quality adalah **mengembangkan dan menerapkan operasi** kualitas data: mengukur dan memantau. Mengorganisasi metrik dan hasilnya membantu menata ukuran, metrik, dan indikator dalam laporan, mengungkap kemungkinan **rollup**, dan memperbaiki komunikasi.
> >
> > ### Contoh Metrik
> >
> > Setiap metrik memuat **dimensi, measure, rumus, dan status indicator** (acceptable atau unacceptable dengan ambang tertentu).
> >
> > | Dimensi dan aturan bisnis | Measure | Metrik | Status |
> > | --- | --- | --- | --- |
> > | **Completeness**: populasi field wajib | Jumlah record dengan field terisi, dibanding total record | (populated / total) × 100 | Unacceptable bila di bawah **80%** terisi |
> > | **Completeness** contoh: kode pos wajib di tabel alamat | Terisi 700.000, kosong 300.000, total 1.000.000 | 700.000 / 1.000.000 × 100 = **70%** | Unacceptable |
> > | **Uniqueness**: satu record per entitas | Jumlah record duplikat dan persentasenya | (duplikat / total) × 100 | Unacceptable bila di atas **0%** |
> > | **Uniqueness** contoh: satu baris per kode pos di master | Duplikat 1.000, total 1.000.000 | 10.000 / 1.000.000 × 100 = **1,0%** | Unacceptable |
> >
> > **Catatan sumber:** contoh uniqueness pada slide menulis "1.000 duplikat", tetapi rumusnya memakai **10.000**. Angka 1,0% hanya cocok bila jumlah duplikatnya 10.000. Saat menghitung sendiri, pastikan jumlah pembilang dan rumus sama.
> >
> > ```mermaid
> > flowchart LR
> >     R["Aturan bisnis"] --> M["Measure"] --> F["Metrik (rumus)"] --> S{"Melewati<br/>ambang?"}
> >     S -- "ya" --> OK["Acceptable"]
> >     S -- "tidak" --> NG["Unacceptable"]
> > ```
> >
> > ### ISO 8000
> >
> > **ISO 8000** adalah standar internasional data quality dan **enterprise master data**. Ia mendefinisikan fitur dan persyaratan pertukaran master data antar mitra bisnis, serta konsep **portability** sebagai syarat master data perusahaan. Penerapannya terbukti menurunkan biaya pengadaan, merasionalisasi inventaris, dan menghemat biaya rantai pasok. Standar ini dikembangkan oleh ISO/TC 184 SC 4 dan **berhak cipta**, tidak bebas diakses.
> >
> > ### Metadata dan Data Quality
> >
> > Kualitas data didasarkan pada seberapa baik ia memenuhi kebutuhan konsumennya. **Metadata** mendefinisikan apa yang direpresentasikan data, sehingga kritis dalam mengelola kualitas. **Metadata repository** dapat menyimpan hasil pengukuran kualitas agar dibagikan ke seluruh organisasi, sehingga tim data quality dapat mencapai konsensus tentang prioritas dan pendorong perbaikan.

> [!cornell] #### Summary
>
> Metrik data quality memuat **dimensi, measure, rumus, dan ambang status**. Contoh: completeness kode pos 70% (di bawah 80% berarti tidak diterima), dan uniqueness 1,0% (di atas 0% berarti tidak diterima). **ISO 8000** menetapkan standar pertukaran master data dan portability. **Metadata** mendefinisikan makna data sekaligus menjadi tempat hasil pengukuran dibagikan.

> [!ad-libitum]- Additional Information
>
> #### Lapisan Metrik
>
> Metrik sebaiknya disusun dalam tiga lapis: **metrik teknis** (jumlah null, duplikat), **metrik proses** (waktu perbaikan isu), dan **metrik bisnis** (dampak pada laporan atau keputusan). Laporan eksekutif biasanya memakai lapis ketiga.
>
> #### Proyek Eksplorasi Mandiri
>
> 1. Hitung persentase null dan duplikat pada dataset publik (misal data kelulusan) dengan pandas, lalu tetapkan ambangnya.
>
> #### Bacaan Lanjutan
>
> - ISO 8000 (Overview): iso.org.
> - Kaitan: [[Data Governance Maturity Model - IBM dan Stanford]].
