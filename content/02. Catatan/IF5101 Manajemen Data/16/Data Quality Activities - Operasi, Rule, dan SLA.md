---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5101 Manajemen Data]]

> [!cornell] Data Quality Activities - Operasi, Rule, dan SLA
>
> > ## Questions/Cues
> >
> > - Bagaimana menyusun **strategi** data quality?
> > - Bagaimana menentukan **prioritas** perbaikan?
> > - Apa isi **SLA** data quality?
> > - Bagaimana **mengelola isu** kualitas data?
> > - Apa yang dilaporkan dalam **scorecard**?
> >
> > ## Reference Points
> >
> > - IF5101 — Data Quality (Pages 44-55)
> > - DAMA-DMBOK 2nd Edition, 2017, Chapter 13

> > ### Tahapan Aktivitas
> >
> > | Tahap | Kegiatan |
> > | --- | --- |
> > | **Define a data quality strategy** | Pahami kebutuhan bisnis, definisikan istilah, identifikasi titik sakit, dan bangun konsensus tentang pendorong dan prioritas |
> > | **Define high quality data** | Adopsi atau kembangkan **framework** dan metodologi; fokus pada data paling penting; analis mengidentifikasi business rule |
> > | **Perform an initial data quality assessment** | Pelajari data untuk merumuskan rencana perbaikan yang dapat ditindaklanjuti |
> > | **Identify and prioritize potential improvements** | Profiling skala besar untuk memahami luasnya isu; prioritas dari gabungan analisis data dan diskusi pemangku kepentingan |
> > | **Define goals for data quality improvement** | Dari **remediasi sederhana** (koreksi record) hingga **perbaikan akar masalah** |
> > | **Develop and deploy data quality operations** | Kelola rule, ukur dan pantau, buat prosedur operasional isu, tetapkan SLA, dan buat laporan |
> >
> > ### Mengelola Business Rules
> >
> > Aturan membuat ekspektasi jelas, menjadi persyaratan bagi **edit dan kontrol sistem** yang mencegah isu, dan menjadi persyaratan bagi vendor atau pihak eksternal. Aturan sebaiknya **terdokumentasi**, didefinisikan dengan **dimensi** kualitas, terkait dampak bisnis, didukung analisis data, dikonfirmasi SME, dan dapat diakses semua konsumen.
> >
> > ### Pengukuran Operasional
> >
> > Ada dua alasan: **memberi tahu konsumen** tentang level kualitas, dan **mengelola risiko** perubahan yang masuk lewat perubahan proses bisnis atau teknis. Metrik dan hasil disusun agar dapat dilaporkan ke berbagai level.
> >
> > ### Pengelolaan Isu
> >
> > Isu ditangani dalam empat langkah:
> >
> > 1. **Diagnosing issues**: tinjau gejala, telusuri **lineage** data, identifikasi asal masalah, dan temukan kemungkinan akar penyebab.
> > 2. **Formulating options for remediation**: evaluasi alternatif penyelesaian.
> > 3. **Resolving issues**: pilih cara terbaik bersama pemilik bisnis.
> > 4. Catat setiap keputusan di **sistem pelacakan insiden**.
> >
> > Untuk pelacakan efektif: **standarkan kosakata** isu, berikan **penugasan** jelas, kelola **eskalasi** sesuai dampak, durasi, dan urgensi, serta kelola **alur kerja resolusi**.
> >
> > ### Service Level Agreement (SLA)
> >
> > SLA data quality menetapkan harapan organisasi atas **respons dan remediasi** isu di setiap sistem. Isinya:
> >
> > - Elemen data yang tercakup dan dampak bisnis bila ada cacat.
> > - Dimensi kualitas untuk setiap elemen, beserta harapan di setiap sistem dalam **rantai nilai data**.
> > - Metode pengukuran dan **ambang penerimaan**.
> > - **Steward** yang diberi tahu bila ambang tidak terpenuhi.
> > - **Tenggat** perbaikan dan strategi eskalasi, termasuk kemungkinan penghargaan dan sanksi.
> >
> > ### Pelaporan
> >
> > Pelaporan berfokus pada:
> >
> > - **Scorecard**: pandangan tingkat tinggi skor metrik terhadap ambang, dilaporkan ke berbagai level.
> > - **Trend**: kualitas dari waktu ke waktu, apakah naik atau turun.
> > - **Metrik SLA**: apakah staf merespons isu tepat waktu.
> > - **Manajemen isu**: status isu dan penyelesaiannya.
> > - **Kepatuhan**: tim DQ, IT, dan bisnis terhadap kebijakan.
> > - **Dampak positif** proyek perbaikan.

> [!cornell] #### Summary
>
> Aktivitas data quality bermula dari **strategi, definisi data berkualitas, dan penilaian awal**, lalu memprioritaskan perbaikan dan mengoperasikan **rule, pengukuran, SLA, serta pengelolaan isu** (diagnosis, opsi, resolusi, eskalasi). Pelaporan lewat **scorecard, tren, dan metrik SLA** menjaga kepatuhan dan memperlihatkan dampak perbaikan.

> [!ad-libitum]- Additional Information
>
> #### Ticketing untuk Data
>
> Sistem tiket seperti Jira atau GitHub Issues dapat dipakai sebagai incident tracker data, dengan label dimensi dan sistem sumber.
>
> #### Data Quality Gate
>
> Di pipeline CI/CD, *data quality gate* menghentikan rilis bila metrik tidak memenuhi ambang, misalnya dengan **Great Expectations** atau **dbt tests**.
>
> #### Proyek Eksplorasi Mandiri
>
> 1. Susun SLA satu halaman untuk dataset mahasiswa: elemen, dimensi, ambang, steward, dan tenggat.
>
> #### Bacaan Lanjutan
>
> - DAMA-DMBOK2, Chapter 13: Data Quality Activities.
