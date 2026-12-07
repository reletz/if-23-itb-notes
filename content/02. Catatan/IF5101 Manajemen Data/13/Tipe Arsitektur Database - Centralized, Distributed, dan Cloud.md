---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5101 Manajemen Data]]

> [!cornell] Tipe Arsitektur Database - Centralized, Distributed, dan Cloud
>
> > ## Questions/Cues
> >
> > - Apa kelebihan dan kekurangan **centralized database**?
> > - Apa itu **distributed** dan **federated database**?
> > - Apa beda federasi **loosely** dan **tightly coupled**?
> > - Bagaimana **blockchain database** bekerja?
> > - Apa cara menjalankan database di **cloud**?
> >
> > ## Reference Points
> >
> > - IF5101 — Data Storage and Operations (Pages 14-21)
> > - DAMA-DMBOK 2nd Edition, 2017, Chapter 6
>
> > ### Taksonomi
> >
> > ```mermaid
> > flowchart TD
> >     A["Arsitektur database"] --> C["Centralized"]
> >     A --> D["Distributed"]
> >     A --> V["Virtualization / Cloud"]
> >     D --> F["Federated"]
> >     D --> B["Blockchain"]
> >     F --> L["Loosely coupled"]
> >     F --> T["Tightly coupled"]
> > ```
> >
> > ### Centralized
> >
> > Seluruh data berada di **satu sistem di satu tempat**. Kelebihan: integritas maksimal, redundansi minimal, serta lebih mudah dalam proteksi akses, portabilitas data, dan administrasi. Kekurangan: komputer pusat menjadi **single point of failure**.
> >
> > ### Distributed
> >
> > Memberi akses cepat ke data pada banyak node, dirancang **scale out** dari satu server ke ribuan mesin dengan komputasi dan penyimpanan lokal. Perangkat lunaknya **mereplikasi** data demi ketersediaan tinggi dan **mendeteksi serta menangani kegagalan**. Sebagian memakai paradigma **MapReduce**: permintaan dipecah menjadi banyak potongan kerja kecil yang dapat dieksekusi atau diulang di node mana pun.
> >
> > ### Federated
> >
> > **Federated database system** memetakan banyak database otonom menjadi satu database federasi. Data pada database penyusun **tidak benar-benar diintegrasikan**; interoperabilitas data yang menyajikannya sebagai satu objek besar. Cocok untuk integrasi heterogen dan terdistribusi: enterprise information integration, data virtualization, schema matching, dan Master Data Management.
> >
> > - **Loosely coupled**: database komponen menyusun **skema federasinya sendiri**.
> > - **Tightly coupled**: sistem komponen memakai proses independen untuk menyusun dan menerbitkan **skema federasi terintegrasi**.
> >
> > ### Blockchain
> >
> > **Ledger digital terdesentralisasi** yang dipelihara jaringan komputer, bukan otoritas pusat. Tiap blok berisi banyak transaksi dan **terhubung ke blok sebelumnya**. Karena perubahan harus disetujui jaringan, transaksi tercatat **sangat sulit diubah atau dihapus**.
> >
> > ### Virtualization / Cloud
> >
> > Menyediakan komputasi, perangkat lunak, akses data, dan penyimpanan tanpa pengguna perlu tahu lokasi dan konfigurasi fisiknya.
> >
> > | Metode | Yang memasang dan mengelola |
> > | --- | --- |
> > | **Virtual machine image** | Pengguna membeli instance VM untuk menjalankan database sendiri |
> > | **Database-as-a-Service** | Penyedia layanan; pemilik aplikasi membayar sesuai pemakaian |
> > | **Managed database hosting** | Penyedia cloud meng-host dan mengelola atas nama pemilik aplikasi |

> [!cornell] #### Summary
>
> **Centralized** kuat pada integritas tetapi rawan **single point of failure**. **Distributed** mengejar skala dan ketersediaan, termasuk varian **federated** (database otonom tampil sebagai satu, loosely atau tightly coupled) dan **blockchain** (ledger yang sulit diubah). Di **cloud**, database bisa berupa VM image, **DBaaS**, atau managed hosting.

> [!ad-libitum]- Additional Information
>
> #### Federasi Modern
>
> **Query engine** seperti **Trino** atau **Presto** dan platform data virtualization menjalankan query lintas sumber tanpa memindahkan data. Konsekuensinya, kinerja dibatasi sumber paling lambat dan kemampuan *predicate pushdown*.
>
> #### Kapan Blockchain Tidak Perlu
>
> Bila ada satu pihak tepercaya, **append-only table** dengan hash chaining dan audit log biasanya cukup.
>
> #### Proyek Eksplorasi Mandiri
>
> 1. Pakai `postgres_fdw` untuk menggabungkan tabel dari dua instance PostgreSQL.
>
> #### Bacaan Lanjutan
>
> - Sheth & Larson. *Federated Database Systems*, ACM Computing Surveys, 1990.
