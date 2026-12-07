---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5101 Manajemen Data]]

> [!cornell] Konsep Data Storage and Operations dan Peran DBA
>
> > ## Questions/Cues
> >
> > - Apa yang dicakup **data storage and operations**?
> > - Apa **business drivers, goals, dan principles**-nya?
> > - Apa peran DBA dalam **data lifecycle**?
> > - Apa saja **spesialisasi DBA**?
> >
> > ## Reference Points
> >
> > - IF5101 — Data Storage and Operations (Pages 1-13)
> > - DAMA-DMBOK 2nd Edition, 2017, Chapter 6
>
> > ### Definisi
> >
> > **Data storage and operations** meliputi **perancangan, implementasi, dan dukungan** data tersimpan untuk memaksimalkan nilainya sepanjang siklus hidup. Ada dua sub-aktivitas:
> >
> > - **Database support**: aktivitas terkait siklus hidup data, termasuk menjamin database berkinerja baik.
> > - **Database technology support**: mendefinisikan kebutuhan dan arsitektur teknis, memasang dan mengelola teknologi, serta menyelesaikan masalah teknologi.
> >
> > ### Context Diagram (DAMA)
> >
> > | Elemen | Isi |
> > | --- | --- |
> > | **Inputs** | Data architecture, data requirements, data models, SLA |
> > | **Activities** | (1) Manage database technology: understand, evaluate, manage &amp; monitor. (2) Manage database operations: requirements, business continuity, database instances, performance, test datasets, data migration |
> > | **Deliverables** | Kriteria evaluasi teknologi, database environments, data termigrasi/tereplikasi/berversi, business continuity plans, OLA kinerja |
> > | **Participants** | DBA, data architect |
> > | **Consumers** | Data modeler, software developer, tim pengujian, infrastructure operations |
> >
> > ### Drivers, Goals, Principles
> >
> > **Business driver** utama adalah **business continuation**: sistem yang tidak tersedia dapat mengganggu atau menghentikan operasi perusahaan, sehingga infrastruktur penyimpanan andal mengurangi risiko gangguan.
> >
> > **Goals**: mengelola **ketersediaan** data sepanjang siklus hidup, menjamin **integritas** aset data, dan mengelola **kinerja** transaksi.
> >
> > **Principles**: cari peluang **otomasi**, bangun untuk **reuse**, pahami dan terapkan **best practice** secara tepat, hubungkan standar database dengan kebutuhan dukungan, dan tetapkan ekspektasi peran DBA dalam proyek.
> >
> > ### Data Lifecycle Management
> >
> > Mencakup kebijakan dan prosedur untuk **akuisisi, migrasi, retensi, kedaluwarsa, dan disposisi** data. DBA menjaga akurasi dan konsistensi data selama seluruh siklus hidup.
> >
> > ```mermaid
> > flowchart LR
> >     A["Acquisition"] --> M["Migration"] --> R["Retention"] --> E["Expiration"] --> D["Disposition"]
> > ```
> >
> > ### Peran dan Spesialisasi DBA
> >
> > DBA berperan **dominan** dan mendukung environment development, test, QA, serta khusus. Data steward, data architect, network administrator, data analyst, dan security analyst ikut merencanakan kinerja, retensi, dan recovery.
> >
> > | Spesialisasi | Tanggung jawab |
> > | --- | --- |
> > | **Production DBA** | Operasi data: kinerja dan reliabilitas (tuning, monitoring, error reporting), backup &amp; recovery, clustering &amp; failover, archiving |
> > | **Application DBA** | Satu atau beberapa database di **semua environment**. Pro: layanan lebih baik ke developer. Kontra: mudah terisolasi dari kebutuhan data organisasi dan praktik DBA umum |
> > | **Procedural DBA** | Review dan administrasi objek prosedural: stored procedure, trigger, UDF |
> > | **Development DBA** | Desain data, termasuk database khusus seperti **sandbox** |
> > | **Network Storage Administrator** | Hardware dan software storage array, dengan kebutuhan monitoring berbeda dari database biasa |
> >
> > Peran procedural dan development DBA sering **digabung** dalam satu posisi.

> [!cornell] #### Summary
>
> Data storage and operations menangani **desain, implementasi, dan dukungan** data tersimpan, didorong kebutuhan **business continuation** dengan tujuan **availability, integrity, dan performance**. **DBA** memegang peran utama dengan spesialisasi **production, application, procedural/development DBA**, ditambah **network storage administrator**.

> [!ad-libitum]- Additional Information
>
> #### Dari DBA ke DBRE
>
> Di lingkungan cloud, banyak tugas rutin diambil alih layanan terkelola. Peran bergeser ke **Database Reliability Engineering**: SLO, otomasi, *infrastructure as code*, dan review performa.
>
> #### Proyek Eksplorasi Mandiri
>
> 1. Susun SLO ketersediaan dan latensi untuk database sebuah sistem akademik.
>
> #### Bacaan Lanjutan
>
> - DAMA-DMBOK2, Chapter 6.
> - Campbell & Majors. *Database Reliability Engineering*.
