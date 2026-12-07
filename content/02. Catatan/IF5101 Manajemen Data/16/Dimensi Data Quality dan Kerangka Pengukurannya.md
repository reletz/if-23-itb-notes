---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5101 Manajemen Data]]

> [!cornell] Dimensi Data Quality dan Kerangka Pengukurannya
>
> > ## Questions/Cues
> >
> > - Apa itu **dimensi** data quality?
> > - Bagaimana kerangka **Strong-Wang**, **Redman**, dan **English** berbeda?
> > - Apa enam dimensi inti versi **DAMA UK**?
> > - Apa arti tiap dimensi umum?
> >
> > ## Reference Points
> >
> > - IF5101 — Data Quality (Pages 13-21)
> > - DAMA-DMBOK 2nd Edition, 2017, Chapter 13

> > ### Dimensi sebagai Kosakata
> >
> > Dimensi data quality adalah **karakteristik yang dapat diukur** dari data. Istilahnya diambil dari dimensi pengukuran benda fisik (panjang, lebar, tinggi). Dimensi menyediakan **kosakata** untuk mendefinisikan persyaratan kualitas, dan banyak pemikir bidang ini telah menerbitkan kumpulan dimensinya sendiri.
> >
> > ### Tiga Kerangka Klasik
> >
> > | Kerangka | Fokus | Dimensi |
> > | --- | --- | --- |
> > | **Strong-Wang (1996)** | Persepsi konsumen data | **Intrinsic**: accuracy, objectivity, believability, reputation. **Contextual**: value-added, relevancy, timeliness, completeness, appropriate amount. **Representational**: interpretability, ease of understanding, representational consistency, concise representation. **Accessibility**: accessibility, access security |
> > | **Redman (1996)** | Model data | Mendefinisikan item data sebagai **representable triple** (nilai dari domain atribut dalam entitas). Tiga kategori: **data model** (content, composition, consistency, reaction to change), **data values** (accuracy, completeness, currency, consistency), **representation** (appropriateness, interpretability, portability, format, efficient use of storage) |
> > | **English (1999)** | Warehouse dan business information | **Inherent**: definitional conformance, completeness, validity/business rule conformance, accuracy (to surrogate and to reality), precision, non-duplication, equivalence dan concurrency of redundant data. **Pragmatic**: accessibility, timeliness, contextual clarity, usability, derivation integrity, rightness, fact completeness |
> >
> > ```mermaid
> > flowchart TD
> >     DQ["Dimensi data quality"] --> I["Inherent<br/>(sifat data itu sendiri)"]
> >     DQ --> P["Pragmatic<br/>(cara data dipakai)"]
> >     I --> IA["Accuracy, completeness,<br/>validity, uniqueness"]
> >     P --> PA["Accessibility, timeliness,<br/>usability"]
> > ```
> >
> > ### Enam Dimensi Inti DAMA UK (2013)
> >
> > | Dimensi | Arti |
> > | --- | --- |
> > | **Completeness** | Proporsi data tersimpan terhadap potensi **100%** |
> > | **Uniqueness** | Tidak ada entitas yang tercatat lebih dari sekali |
> > | **Timeliness** | Sejauh mana data merepresentasikan kenyataan pada waktu yang diperlukan |
> > | **Validity** | Data valid bila sesuai sintaks (format, tipe, rentang) definisinya |
> > | **Accuracy** | Sejauh mana data merepresentasikan objek atau kejadian dunia nyata |
> > | **Consistency** | Ketiadaan perbedaan saat membandingkan dua atau lebih representasi sebuah benda terhadap definisi |
> >
> > ### Dimensi Umum dan Maknanya
> >
> > - **Accuracy**: data benar merepresentasikan entitas dunia nyata. Sulit diukur kecuali organisasi bisa mengulang pengumpulan data atau mengonfirmasi record secara manual.
> > - **Completeness**: semua data yang diperlukan ada. Dapat diukur di level **dataset, record, atau kolom**: apakah semua record yang diharapkan ada, apakah record terisi dengan benar, dan apakah kolom terisi sesuai harapan.
> > - **Consistency**: nilai konsisten **dalam** dan **antar** dataset, dan konsisten pula ukuran serta komposisi dataset antar sistem atau waktu.
> > - **Integrity**: mencakup completeness, accuracy, dan consistency. Biasanya berarti **referential integrity** (dua objek terhubung lewat kunci referensi) atau konsistensi internal tanpa lubang. Data tanpa integritas dianggap **rusak atau hilang**.
> > - **Reasonability**: apakah pola data sesuai harapan. Bila subjektif, rumuskan bersama konsumen data agar menjadi perbandingan objektif.
> > - **Timeliness**: diukur terhadap **volatilitas** yang diharapkan, yaitu seberapa sering data berubah dan mengapa. **Currency** adalah apakah nilai merupakan versi paling mutakhir.
> > - **Uniqueness / de-duplication**: tidak ada entitas yang ada lebih dari sekali. Diukur dengan menguji **struktur key**.
> > - **Validity**: nilai sesuai domain yang didefinisikan, berupa daftar nilai (tabel referensi), rentang, atau aturan. Tipe, format, dan presisi harus diperhitungkan. Data juga bisa hanya valid untuk periode tertentu.

> [!cornell] #### Summary
>
> Dimensi data quality memberi kosakata pengukuran: **Strong-Wang** menurut persepsi konsumen, **Redman** menurut model data, dan **English** menurut inheren dan pragmatis. DAMA UK merangkum enam dimensi inti: **completeness, uniqueness, timeliness, validity, accuracy, consistency**, dengan dimensi umum seperti **integrity** dan **reasonability** sebagai turunannya.

> [!ad-libitum]- Additional Information
>
> #### Hubungan Antar-Dimensi
>
> Dimensi tidak berdiri sendiri. Data yang **tidak lengkap** sering juga **tidak akurat** dalam agregasi. **Uniqueness** yang gagal dapat merusak **consistency**. Ketepatan waktu bisa menggugurkan akurasi meski nilainya benar pada saat dicatat.
>
> #### Dimensi Lain di Literatur
>
> Model **ISO/IEC 25012** dan **TDQM** (Wang) juga memakai dimensi serupa, tetapi dengan nama dan pengelompokan berbeda. Saat mengutip, sebutkan sumber dimensi yang dipakai.
>
> #### Proyek Eksplorasi Mandiri
>
> 1. Ambil tabel `mahasiswa` dan petakan setiap kolom ke enam dimensi DAMA UK.
>
> #### Bacaan Lanjutan
>
> - Wang, R. & Strong, D. (1996). *Beyond Accuracy: What Data Quality Means to Data Consumers*.
> - Redman, T. (1996). *Data Quality for the Information Age*.
> - English, L. (1999). *Improving Data Warehouse and Business Information Quality*.
