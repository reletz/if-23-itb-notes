---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5101 Manajemen Data]]

> [!cornell] Standar Pertukaran, Tools, Aktivitas, dan Governance DII
>
> > ## Questions/Cues
> >
> > - Apa itu **data exchange standard**?
> > - Apa saja **tools** dan **aktivitas** DII?
> > - Apa yang perlu dinilai sebelum implementasi?
> > - Apa peran **data sharing agreement** dan **lineage**?
> > - **Metrics** apa yang dipakai?
> >
> > ## Reference Points
> >
> > - IF5101 — Data Integration and Interoperability (Pages 46-54)
> > - DAMA-DMBOK 2nd Edition, 2017, Chapter 8
>
> > ### Data Exchange Standards
> >
> > Aturan formal tentang **struktur elemen data**. **Data exchange specification** adalah model bersama yang menyeragamkan format berbagi data, sehingga interoperabilitas lebih sederhana, biaya dukungan turun, dan data lebih dipahami.
> >
> > | Standar | Domain |
> > | --- | --- |
> > | **GTFS** (General Transit Feed Specification) | Informasi transportasi publik, standar de facto dunia |
> > | **HL7** (Health Level Seven) | Pertukaran data klinis dan administratif kesehatan |
> > | **FDX** (Financial Data Exchange) | FDX API untuk berbagi data finansial |
> >
> > ### Tools
> >
> > Data transformation engine/ETL tool, data virtualization server, enterprise service bus, business rules engine, alat pemodelan data dan proses, data profiling, dan metadata repository.
> >
> > ### Aktivitas
> >
> > ```mermaid
> > flowchart LR
> >     A["Plan &amp; analyze"] --> B["Design solusi"] --> C["Develop solusi"] --> D["Implement &amp; monitor"]
> > ```
> >
> > | Tahap | Rincian |
> > | --- | --- |
> > | **Plan &amp; analyze** | Kebutuhan integrasi dan lifecycle, data discovery, dokumentasi lineage, profiling, business rules |
> > | **Design** | Arsitektur integrasi, pilih interaction model, rancang data service/pola pertukaran, model hub, antarmuka, pesan, petakan sumber ke target, orkestrasi |
> > | **Develop** | Data service, data flow, pendekatan migrasi dan publikasi, alur CEP, pemeliharaan metadata DII |
> > | **Implement &amp; monitor** | Menerapkan dan memantau solusi |
> >
> > ### Pedoman Implementasi
> >
> > - **Readiness/risk assessment** seputar penerapan alat integrasi enterprise atau penguatan interoperabilitas.
> > - Rancang solusi untuk **banyak aplikasi dan organisasi**, bukan hanya yang pertama.
> > - Fokus pada area yang **belum terintegrasi**, bukan mengganti integrasi yang sudah berjalan.
> > - Putuskan tanggung jawab **terpusat** atau di tim aplikasi **terdesentralisasi**.
> > - Integrasi sering dianggap murni teknis, padahal nilainya bergantung pada **pengetahuan bisnis mendalam**.
> >
> > ### Governance
> >
> > Desain pesan, model data, dan aturan transformasi berdampak langsung pada kemampuan organisasi memakai data, sehingga keputusannya harus **business-driven** dan didukung **policy** pendekatan enterprise.
> >
> > - **Data sharing agreement / MOU**: dibuat **sebelum** antarmuka dikembangkan atau data diberikan, mengatur tanggung jawab dan penggunaan yang diperbolehkan, disetujui **business data steward**.
> > - **Data lineage**: pelacakan bagaimana data dihasilkan, ditransformasi, dikirim, dan dipakai. Wajib terdokumentasi, dibutuhkan saat mengubah data flow, dan dikelola sebagai bagian penting metadata.
> >
> > | Kategori metric | Contoh |
> > | --- | --- |
> > | **Availability** | Ketersediaan data yang diminta |
> > | **Volume &amp; speed** | Volume dipindahkan, ditransformasi, dianalisis; kecepatan; latency pembaruan ke ketersediaan; latency event ke aksi; waktu menghadirkan sumber baru |
> > | **Cost &amp; complexity** | Biaya pengembangan dan pengelolaan, kemudahan memperoleh data baru, kompleksitas solusi, jumlah sistem pemakai |

> [!cornell] #### Summary
>
> **Standar pertukaran** (GTFS, HL7, FDX) mempermudah interoperabilitas. DII dijalankan melalui **plan, design, develop, implement &amp; monitor**, dan diatur lewat keputusan **business-driven**, **data sharing agreement**, **data lineage**, serta metrics ketersediaan, volume/kecepatan, dan biaya/kompleksitas.

> [!ad-libitum]- Additional Information
>
> #### Standar di Indonesia
>
> **Satu Data Indonesia** (Perpres 39/2019) mensyaratkan standar data, metadata, interoperabilitas, dan kode referensi. Di kesehatan, **SATUSEHAT** memakai **HL7 FHIR**.
>
> #### Lineage Otomatis
>
> **OpenLineage** dan **DataHub** mengumpulkan lineage dari job pipeline.
>
> #### Proyek Eksplorasi Mandiri
>
> 1. Unduh feed GTFS publik dan muat ke SQLite.
> 2. Susun draf data sharing agreement satu halaman antara dua unit kampus.
>
> #### Bacaan Lanjutan
>
> - https://gtfs.org dan https://hl7.org/fhir
