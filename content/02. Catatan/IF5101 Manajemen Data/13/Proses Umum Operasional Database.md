---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5101 Manajemen Data]]

> [!cornell] Proses Umum Operasional Database
>
> > ## Questions/Cues
> >
> > - Apa beda **archiving** dan **purging**?
> > - Bagaimana **CDC** mendeteksi perubahan?
> > - Apa beda replikasi **aktif** dan **pasif**?
> > - Apa tiga jenis **recovery**?
> > - Apa itu **retention** dan **sharding**?
> >
> > ## Reference Points
> >
> > - IF5101 — Data Storage and Operations (Pages 31-37)
> > - DAMA-DMBOK 2nd Edition, 2017, Chapter 6
>
> > ### Archiving dan Purging
> >
> > **Archiving** memindahkan data dari media yang langsung terakses ke media berkinerja lebih rendah dan lebih murah (disk murah, tape, jukebox CD/DVD) untuk data yang tidak aktif dibutuhkan.
> >
> > - Restore cukup menyalin data kembali ke sistem.
> > - Selaraskan dengan **strategi partisi**.
> > - Saat teknologi atau struktur produksi berubah, arsip harus dievaluasi agar tetap terbaca.
> >
> > **Purging** menghapus data **secara total** sehingga tidak bisa dipulihkan. Penyimpanan akan penuh dan kinerja menurun, dan sebagian data kehilangan nilai. Prinsipnya: **biaya memelihara data tidak boleh melebihi nilainya**. Yang di-purge adalah data usang yang tidak diperlukan, bahkan untuk keperluan regulasi.
> >
> > ### Capacity and Growth Projection
> >
> > Tentukan ukuran database beserta overhead seperti indeks (**kapasitas**), seberapa banyak dan cepat data **masuk** dan **keluar**, serta apakah ukurannya tetap atau perlu tumbuh.
> >
> > ### Change Data Capture (CDC)
> >
> > Proses mendeteksi perubahan data dan memastikan informasinya disimpan dengan tepat, cara **non-invasif** mereplikasi perubahan ke target tanpa memengaruhi sumber.
> >
> > - **Data versioning**: memeriksa kolom penanda perubahan (last-update timestamp, nomor versi, status).
> > - **Log reading**: membaca log perubahan lalu menerapkannya ke sistem sekunder.
> >
> > ### Replication
> >
> > Data yang sama disimpan di banyak perangkat. Dengan membagi beban ke database identik di hardware atau data center berbeda, fungsi terjaga saat puncak beban atau bencana.
> >
> > | Jenis | Cara |
> > | --- | --- |
> > | **Active** | Data yang sama dibuat dan disimpan di setiap replika dari replika lain |
> > | **Passive** | Diproses di satu **primary**, lalu hasil state-nya diteruskan ke secondary |
> >
> > Dua dimensi skala menurut slide: **horizontal data scaling** berarti lebih banyak replika; **vertical data scaling** berarti replika ditempatkan **lebih jauh secara geografis**.
> >
> > ### Resiliency and Recovery
> >
> > **Resiliency** mengukur toleransi sistem terhadap kondisi error; database yang mendeteksi lalu membatalkan atau memulihkan otomatis error umum (misal *runaway query*) disebut resilient.
> >
> > - **Immediate recovery**: diatasi lewat desain, misal memprediksi dan menangani otomatis masalah akibat failover.
> > - **Critical recovery**: rencana memulihkan secepat mungkin agar bisnis tidak terhenti.
> > - **Non-critical recovery**: boleh ditunda sampai sistem lebih kritis pulih.
> >
> > ### Retention dan Sharding
> >
> > **Retention** adalah lama data tetap tersedia; direncanakan dalam desain fisik dan memengaruhi kapasitas. **Sharding** mengisolasi potongan kecil database yang dapat diperbarui mandiri, sehingga replikasi cukup berupa penyalinan file.
> >
> > ```mermaid
> > flowchart LR
> >     A["Data aktif"] -- "jarang dipakai" --> B["Archive"]
> >     A -- "usang" --> C["Purge"]
> >     B -- "restore" --> A
> >     B -- "melewati retensi" --> C
> > ```

> [!cornell] #### Summary
>
> Operasi database mencakup **archiving** (pindah, dapat dipulihkan) dan **purging** (hapus permanen), **proyeksi kapasitas**, **CDC** lewat versioning atau log, **replikasi** aktif/pasif, **resiliency dan recovery** (immediate, critical, non-critical), serta **retention** dan **sharding**.

> [!ad-libitum]- Additional Information
>
> #### RPO dan RTO
>
> **Recovery Point Objective** adalah batas data yang boleh hilang; **Recovery Time Objective** batas waktu pemulihan. Keduanya menentukan frekuensi backup dan jenis replikasi (sinkron atau asinkron).
>
> #### CDC Berbasis Log
>
> **Debezium** membaca WAL PostgreSQL atau binlog MySQL lalu menerbitkan perubahan ke Kafka, termasuk operasi delete yang sering terlewat oleh pendekatan timestamp.
>
> #### Proyek Eksplorasi Mandiri
>
> 1. Lakukan backup PostgreSQL dan *point-in-time recovery* ke waktu sebelum `DELETE` tak sengaja.
>
> #### Bacaan Lanjutan
>
> - Kleppmann. *DDIA*, Chapter 5 (Replication).
