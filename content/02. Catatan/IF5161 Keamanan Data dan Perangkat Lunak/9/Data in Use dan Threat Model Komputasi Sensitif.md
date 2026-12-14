---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5161 Keamanan Data dan Perangkat Lunak]]

> [!cornell] Data in Use dan Threat Model Komputasi Sensitif
>
> > ## Questions/Cues
> >
> > - Apa bedanya data at rest, in transit, dan in use?
> > - Mengapa enkripsi disk dan TLS belum cukup?
> > - Aset, adversary, dan boundary apa yang perlu dimodelkan?
> > - Lewat jalur apa data bisa bocor saat diproses?
> > - Mengapa security claim ditulis sebelum memilih teknologi?
> >
> > ## Reference Points
> >
> > - IF5161 — W08 Confidential Computing Part 1 (Pages 2-10); Part 2 (Pages 2-3)
>
> > ### Tiga Keadaan Data
> >
> > | Keadaan | Lokasi | Perlindungan umum |
> > |---|---|---|
> > | **At rest** | disk, object store, backup | enkripsi disk/field |
> > | **In transit** | service, jaringan | TLS, authenticated channel |
> > | **In use** | CPU, memory, accelerator | plaintext sedang dikomputasi |
> >
> > Sistem konvensional **mendekripsi data sebelum menghitung**. Akibatnya host berprivilege, kernel yang terkompromi, atau jalur memory yang terekspos tetap bisa melihat plaintext, walaupun disk terenkripsi dan jaringan memakai TLS. Model *defense in depth* (perimeter, host, aplikasi, enkripsi, prosedur) menyisakan satu pertanyaan: **siapa yang bisa membaca plaintext selama komputasi berjalan?** Enkripsi tidak menghilangkan trust; ia hanya **memindahkan** tempat trust diletakkan.
> >
> > ### Kasus Pembuka: Analitik Kesehatan Kolaboratif
> >
> > Tiga rumah sakit ingin melatih model risiko dari rekam medis. Regulasi membatasi berbagi data mentah, tiap rumah sakit tidak percaya admin rumah sakit lain, operator cloud tidak boleh membaca data pasien, tetapi hasilnya harus tetap berguna untuk riset. Satu teknologi tidak menyelesaikan semuanya; setiap bagian masalah butuh mekanisme yang berbeda.
> >
> > ### Aset, Adversary, dan Boundary
> >
> > | Aset | Adversary | Boundary |
> > |---|---|---|
> > | input data | cloud administrator | user ke cloud |
> > | model/algoritma | OS terkompromi | host ke TEE |
> > | key dan credential | co-tenant jahat | data owner ke analyst |
> > | intermediate state | supply-chain attacker | antar participant |
> > | output | analyst yang berwenang | prover ke verifier |
> >
> > Perhatikan bahwa **analyst yang sah** pun bisa menjadi adversary (lewat output), sehingga teknologi yang tepat bergantung pada boundary dan adversary yang dituju.
> >
> > ### Jalur Serangan Data in Use
> >
> > ```mermaid
> > flowchart LR
> >     D["Encrypted data"] --> M["Application memory"]
> >     M --> C["CPU execution"]
> >     C --> R["Result"]
> >     H["Privileged host"] -.-> M
> >     S["Side channel"] -.-> C
> > ```
> >
> > - **Inspeksi memory**, crash dump, malicious hypervisor, DMA, dan debugging interface.
> > - **Manipulasi control flow atau data** selama eksekusi.
> > - **Kebocoran tidak langsung** lewat timing, cache, page fault, daya, atau access pattern.
> > - **Input beracun** atau konsumen output jahat di luar boundary isolasi.
> >
> > ### Security Claim Lebih Dulu
> >
> > Contoh claim: *"Sistem menjaga rekam medis tetap rahasia dari cloud host ketika approved analytics code memprosesnya, dan melepas decryption key hanya setelah execution environment diverifikasi."* Claim ini memaksa empat komitmen desain: **protected asset** (rekam medis), **adversary** (cloud host), **approved computation** (kode analitik yang terukur), dan **required evidence** (hasil attestation yang terverifikasi).

> [!cornell] #### Summary
>
> **Data in use** adalah celah yang tidak ditutup enkripsi at rest maupun TLS karena komputasi membutuhkan plaintext. Threat model harus menyebut aset, adversary, dan boundary, termasuk jalur memory, hypervisor, side channel, dan output. Sebelum memilih teknologi, tulis **security claim** yang memuat protected asset, adversary, approved computation, dan required evidence.

> [!ad-libitum]- Additional Information
>
> #### Cold Boot dan DMA
> Isi DRAM dapat bertahan beberapa saat setelah daya diputus (*cold boot attack*), dan perangkat DMA dapat membaca memory tanpa melewati CPU. Karena itu CPU modern menambahkan **memory encryption** dan **IOMMU**.
>
> #### Proyek Eksplorasi Mandiri
> 1. Gambar data flow diagram kasus tiga rumah sakit dan tandai titik tempat plaintext muncul.
> 2. Buat proses yang menyimpan secret di memory lalu amati apakah ia terlihat di memory dump dengan akses root.
>
> #### Bacaan Lanjutan
> - NIST SP 800-154, *Guide to Data-Centric System Threat Modeling*
> - Confidential Computing Consortium, *A Technical Analysis of Confidential Computing*
