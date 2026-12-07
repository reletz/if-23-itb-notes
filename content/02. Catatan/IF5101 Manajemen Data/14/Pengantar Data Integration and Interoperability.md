---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5101 Manajemen Data]]

> [!cornell] Pengantar Data Integration and Interoperability
>
> > ## Questions/Cues
> >
> > - Apa yang dimaksud **DII**?
> > - Bagaimana DII bergantung pada area data management lain?
> > - Apa **business drivers** dan **goals**-nya?
> > - Apa **prinsip** perancangannya?
> >
> > ## Reference Points
> >
> > - IF5101 — Data Integration and Interoperability (Pages 1-10)
> > - DAMA-DMBOK 2nd Edition, 2017, Chapter 8
>
> > ### Definisi
> >
> > **Data Integration and Interoperability (DII)** mencakup proses **perpindahan dan konsolidasi data** di dalam dan antar data store, aplikasi, dan organisasi. DII memungkinkan fungsi dasar seperti **migrasi dan konversi** data, **berbagi data** antar aplikasi dan organisasi, serta **distribusi** data ke berbagai data store dan data center.
> >
> > ### Ketergantungan dengan Area Lain
> >
> > | Area | Kaitan |
> > | --- | --- |
> > | **Data Governance** | Mengatur aturan transformasi dan struktur pesan |
> > | **Data Architecture** | Merancang solusi |
> > | **Data Security** | Memastikan solusi melindungi data |
> > | **Metadata** | Inventaris teknis, makna bisnis, aturan transformasi, riwayat operasional, lineage |
> > | **Data Storage and Operations** | Mengelola wujud fisik solusi |
> > | **Data Modeling and Design** | Merancang struktur data |
> >
> > DII juga sangat penting bagi **Data Warehousing &amp; BI** serta **Reference &amp; Master Data Management**, yang berfokus mentransformasi dan mengintegrasikan data dari sumber ke **data hub** terkonsolidasi.
> >
> > ```mermaid
> > flowchart LR
> >     S1["Source A"] --> H["Data hub"]
> >     S2["Source B"] --> H
> >     S3["Organisasi lain"] --> H
> >     H --> W["DW &amp; BI"]
> >     H --> M["MDM"]
> > ```
> >
> > ### Context Diagram
> >
> > Aktivitas DAMA: (1) **plan &amp; analyze**, (2) **design** solusi DII, (3) **develop**, (4) **implement &amp; monitor**. Deliverable-nya antara lain arsitektur DII, spesifikasi pertukaran data, data access agreement, data services, complex event processing, serta threshold dan alert.
> >
> > ### Business Drivers
> >
> > Pendorong utama adalah kebutuhan **mengelola perpindahan data secara efisien**: proses pemindahan antar data store internal dan eksternal, **kompleksitas dan biayanya**, serta **biaya dukungan**. Memindahkan data dengan banyak teknologi, yang masing-masing butuh keahlian pengembangan dan pemeliharaan sendiri, menaikkan biaya dukungan.
> >
> > ### Goals
> >
> > - Menyediakan data dalam **format dan waktu** yang dibutuhkan konsumen, manusia maupun sistem.
> > - **Mengonsolidasi** data secara fisik atau virtual ke data hub.
> > - Menekan biaya dan kompleksitas dengan **model dan antarmuka bersama**.
> > - Mengenali **event bermakna** (peluang dan ancaman) lalu memicu alert dan aksi otomatis.
> > - Mendukung BI, analytics, MDM, dan efisiensi operasional.
> >
> > ### Principles
> >
> > 1. **Perspektif enterprise** dalam desain demi ekstensibilitas, tetapi diterapkan secara **iteratif dan inkremental**.
> > 2. **Seimbangkan kebutuhan lokal dan enterprise**, termasuk dukungan dan pemeliharaan.
> > 3. Pastikan **akuntabilitas bisnis** atas desain dan aktivitas DII.

> [!cornell] #### Summary
>
> **DII** mengelola perpindahan dan konsolidasi data antar sistem dan organisasi, bergantung pada governance, arsitektur, security, metadata, operasi, dan pemodelan. Pendorong utamanya efisiensi serta **biaya dan kompleksitas**, dengan prinsip **berpikir enterprise, kirim inkremental, dan akuntabilitas bisnis**.

> [!ad-libitum]- Additional Information
>
> #### Integration vs Interoperability
>
> **Integrasi** menyatukan data ke bentuk konsisten; **interoperabilitas** membuat sistem berbeda bisa saling bertukar dan memahami data. Interoperabilitas memiliki lapisan teknis, sintaktis, semantik, dan organisasional.
>
> #### Proyek Eksplorasi Mandiri
>
> 1. Petakan aliran data antar sistem akademik (SIX, LMS, keuangan) dan tandai pemilik tiap alirannya.
>
> #### Bacaan Lanjutan
>
> - DAMA-DMBOK2, Chapter 8.
