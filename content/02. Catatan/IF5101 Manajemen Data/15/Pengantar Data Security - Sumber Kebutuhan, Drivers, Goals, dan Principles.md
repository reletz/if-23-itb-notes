---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5101 Manajemen Data]]

> [!cornell] Pengantar Data Security - Sumber Kebutuhan, Drivers, Goals, dan Principles
>
> > ## Questions/Cues
> >
> > - Apa yang dicakup **data security**?
> > - Dari mana **kebutuhan** keamanan data berasal?
> > - Apa **business drivers**-nya?
> > - Apa **goals** dan **principles**-nya?
> >
> > ## Reference Points
> >
> > - IF5101 — Data Security (Pages 1-11)
> > - DAMA-DMBOK 2nd Edition, 2017, Chapter 7
>
> > ### Definisi
> >
> > **Data security** meliputi perencanaan, pengembangan, dan pelaksanaan kebijakan serta prosedur keamanan untuk memberi **authentication, authorization, access, dan auditing** yang tepat atas aset data dan informasi. Tujuan praktiknya melindungi aset informasi selaras dengan regulasi **privasi dan kerahasiaan**, perjanjian kontrak, dan kebutuhan bisnis.
> >
> > ### Sumber Kebutuhan
> >
> > | Sumber | Contoh |
> > | --- | --- |
> > | **Stakeholder concerns** | Privasi dan kerahasiaan informasi klien, rahasia dagang, aktivitas mitra, merger dan akuisisi |
> > | **Government regulation** | Pembatasan akses informasi, aturan keterbukaan dan akuntabilitas, hak akses subjek data |
> > | **Necessary business access needs** | Keamanan harus pas, tidak sampai menghalangi pengguna bekerja (**prinsip Goldilocks**) |
> > | **Legitimate business concerns** | Rahasia dagang, riset dan IP, pengetahuan kebutuhan pelanggan, hubungan mitra dan transaksi yang akan datang |
> >
> > ### Business Drivers
> >
> > - **Risk reduction**: risiko terkait kepatuhan regulasi, tanggung jawab fidusia kepada perusahaan dan pemegang saham, reputasi, serta kewajiban hukum dan moral melindungi informasi karyawan, mitra, dan pelanggan. Keamanan informasi dimulai dari **klasifikasi data**.
> >
> > ```mermaid
> > flowchart LR
> >     A["Identifikasi &amp; klasifikasi<br/>data sensitif"] --> B["Temukan lokasinya<br/>di seluruh enterprise"]
> >     B --> C["Tentukan cara<br/>melindunginya"]
> >     C --> D["Pahami interaksinya<br/>dengan proses bisnis"]
> > ```
> >
> > Selain itu nilai **ancaman eksternal** (hacker, kriminal) dan **risiko internal** (karyawan, proses).
> >
> > - **Business growth**: e-commerce tepercaya mendorong laba; keamanan kuat memungkinkan transaksi dan membangun kepercayaan.
> > - **Security as an asset**: klasifikasi keamanan dan sensitivitas regulasi dicatat sebagai **metadata** di level elemen dan dataset, sehingga seluruh enterprise tahu tingkat perlindungan yang dibutuhkan.
> >
> > ### Goals
> >
> > 1. **Mengizinkan akses yang tepat** dan mencegah yang tidak tepat.
> > 2. Mendukung **kepatuhan** regulasi dan kebijakan privasi, perlindungan, kerahasiaan.
> > 3. Memastikan **kebutuhan stakeholder** atas privasi dan kerahasiaan terpenuhi.
> >
> > ### Principles
> >
> > | Prinsip | Inti |
> > | --- | --- |
> > | **Collaboration** | Melibatkan security administrator, data steward/governance, auditor internal-eksternal, dan legal |
> > | **Enterprise approach** | Standar dan kebijakan diterapkan konsisten di seluruh organisasi |
> > | **Proactive management** | Proaktif dan dinamis, melibatkan stakeholder, mengelola perubahan, mengatasi hambatan budaya |
> > | **Clear accountability** | Peran jelas, termasuk **chain of custody** data |
> > | **Metadata-driven** | Klasifikasi keamanan bagian dari definisi data |
> > | **Reduce risk by reducing exposure** | Minimalkan penyebaran data sensitif, terutama ke non-produksi |
> >
> > ### Context Diagram
> >
> > Aktivitas: identifikasi kebutuhan, definisikan **policy**, definisikan **standards**, nilai risiko saat ini, dan terapkan kontrol serta prosedur. Partisipan meliputi data steward, tim information security, internal auditor, dan process analyst.

> [!cornell] #### Summary
>
> **Data security** menjamin authentication, authorization, access, dan audit yang tepat. Kebutuhannya berasal dari **stakeholder, regulasi, kebutuhan akses, dan kepentingan bisnis**, dengan driver **pengurangan risiko** dan **pertumbuhan**. Prinsipnya kolaboratif, enterprise, proaktif, akuntabel, **metadata-driven**, dan mengurangi eksposur.

> [!ad-libitum]- Additional Information
>
> #### CIA Triad
>
> **Confidentiality, Integrity, Availability** adalah kerangka dasar keamanan informasi.
>
> #### Regulasi Indonesia
>
> **UU No. 27 Tahun 2022 tentang Pelindungan Data Pribadi** mengatur hak subjek data, kewajiban pengendali dan prosesor, serta sanksi.
>
> #### Proyek Eksplorasi Mandiri
>
> 1. Buat inventaris dan klasifikasi data untuk sistem akademik kecil.
>
> #### Bacaan Lanjutan
>
> - DAMA-DMBOK2, Chapter 7.
> - ISO/IEC 27001.
