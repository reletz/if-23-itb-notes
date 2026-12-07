---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5101 Manajemen Data]]

> [!cornell] ETL, ELT, dan Data Mapping
>
> > ## Questions/Cues
> >
> > - Apa yang terjadi pada **extract, transform, load**?
> > - Apa contoh jenis **transformasi**?
> > - Kapan memilih **ELT**?
> > - Apa isi sebuah **data mapping**?
> >
> > ## Reference Points
> >
> > - IF5101 — Data Integration and Interoperability (Pages 11-14, 21-22)
> > - DAMA-DMBOK 2nd Edition, 2017, Chapter 8
>
> > ### ETL
> >
> > **Extract, Transform, Load** adalah langkah esensial memindahkan data antar aplikasi dan organisasi, dijalankan berkala (**batch**) atau **real-time** (event-driven).
> >
> > ```mermaid
> > flowchart LR
> >     S["Sources"] --> E["Extract"] --> ST["Staging"] --> T["Transform"] --> L["Load"] --> TG["Target"]
> > ```
> >
> > ### Extract
> >
> > Memilih data yang diperlukan dan mengambilnya dari sumber, lalu menaruhnya di **staging** (disk atau memori). Pada sistem operasional, gunakan sumber daya **sesedikit mungkin** agar tidak mengganggu operasi, misalnya batch di **luar jam sibuk**. Tantangannya menggabungkan data dari sistem berbeda dengan organisasi dan format berbeda: relasional, flat file, NoSQL, XML, JSON.
> >
> > ### Transform
> >
> > Membuat data **kompatibel** dengan struktur target. Fungsi pentingnya **data cleansing** agar hanya data yang layak diteruskan. Tantangan antarmuka antar sistem, misalnya set karakter yang ada di satu sistem tetapi tidak di sistem lain.
> >
> > | Transformasi | Contoh |
> > | --- | --- |
> > | **Format** | EBCDIC ke ASCII |
> > | **Struktur** | Denormalized ke normalized |
> > | **Semantic conversion** | Menyeragamkan nilai agar bermakna konsisten (misal `L/P` dan `1/0` untuk gender) |
> > | **De-duping** | Mendeteksi dan menghapus baris duplikat bila kunci harus unik |
> > | **Re-ordering** | Mengubah urutan elemen atau record mengikuti pola |
> >
> > ### Load
> >
> > Menyimpan atau menyajikan hasil transformasi secara fisik di target. Hasilnya bisa masih perlu diproses untuk diintegrasikan dengan data lain, atau sudah final untuk konsumen.
> >
> > ### ELT
> >
> > Bila target memiliki **kemampuan transformasi lebih besar** daripada sumber atau aplikasi perantara, urutannya menjadi **Extract, Load, Transform**. Transformasi dilakukan setelah load, dan data sumber tersimpan di target sebagai **raw data** yang berguna untuk proses lain.
> >
> > ### Data Mapping
> >
> > **Mapping** adalah proses menyusun matriks lookup sumber-ke-target sekaligus hasilnya. Isinya: sumber yang diekstrak, aturan identifikasi data, target yang dimuat, aturan identifikasi baris target yang diperbarui, dan aturan transformasi atau perhitungan.
> >
> > | Field template | Contoh |
> > | --- | --- |
> > | ETL package | `Load_Dim_Product.dtsx` |
> > | Target table | `ADDW.Dim.Product` |
> > | Source tables | `Production.Product`, `Production.ProductSubcategory` |
> > | Load frequency | Daily |
> > | Target type | SCD Type 1 |
> > | Mapping description | Inner join Product, ProductSubcategory, ProductCategory |
> > | Error handling | Rollback insert/update ke state benar sebelumnya |

> [!cornell] #### Summary
>
> **ETL** mengekstrak ke staging, mentransformasi (format, struktur, semantik, de-duping, re-ordering, cleansing), lalu memuat ke target. **ELT** membalik urutan bila target lebih kuat dan menyimpan **raw data**. **Data mapping** mendokumentasikan sumber, target, aturan, dan transformasinya.

> [!ad-libitum]- Additional Information
>
> #### Slowly Changing Dimension
>
> - **Type 1**: timpa nilai lama.
> - **Type 2**: tambah baris baru dengan rentang berlaku.
> - **Type 3**: tambah kolom nilai sebelumnya.
>
> #### Modern ELT
>
> Alat seperti **Airbyte/Fivetran** menangani E dan L, sedangkan **dbt** menangani T dengan SQL di dalam warehouse. Pola **medallion** (bronze, silver, gold) memanfaatkan raw data.
>
> #### Proyek Eksplorasi Mandiri
>
> 1. Bangun pipeline CSV ke PostgreSQL dengan pandas, lengkap dengan dokumen mapping dan de-duping.
>
> #### Bacaan Lanjutan
>
> - Kimball & Ross. *The Data Warehouse Toolkit*.
