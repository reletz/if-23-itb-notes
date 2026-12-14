---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5161 Keamanan Data dan Perangkat Lunak]]

> [!cornell] Kepercayaan Terdesentralisasi dan Security Claim DLT
>
> > ## Questions/Cues
> >
> > - Mengapa ledger yang utuh bisa menyimpan fakta yang salah?
> > - Komponen apa saja yang menyusun dApp?
> > - Apa beda centralized dan distributed ledger?
> > - Security claim apa yang bisa diajukan untuk DLT?
> > - Apakah desentralisasi menghilangkan trust?
> >
> > ## Reference Points
> >
> > - IF5161 — W13 DLT and dApp Security I (Pages 2-8)
>
> > ### Kasus Pembuka: Ledger Immutable, Hasil Salah
> >
> > dApp supply chain mencatat kiriman sebagai *delivered* lalu otomatis membayar. Smart contract berjalan persis sesuai deploy, transaksi final, oracle mengirim event terautentikasi, **tetapi sumber oracle dikendalikan akun logistik yang terkompromi**. Ledger kini mengawetkan fakta bisnis yang salah. **Integritas ledger bisa dengan setia menjaga pernyataan yang salah atau tak berwenang.**
> >
> > ### dApp adalah Sistem Terdistribusi
> >
> > ```mermaid
> > flowchart LR
> >     W["Wallet &amp; key"] --> F["Frontend &amp; naming"] --> R["RPC / node"] --> C["Smart contract &amp; state"]
> >     O["Oracle, relayer, keeper,<br/>bridge, API"] --> C
> >     C --> I["Indexer, database,<br/>storage, governance"]
> > ```
> >
> > Analisis keamanan harus mengikuti **value dan authority** di seluruh jalur transaksi.
> >
> > ### Centralized vs Distributed Ledger
> >
> > | Centralized | Distributed |
> > |---|---|
> > | satu otoritas menentukan state dan recovery | banyak node memverifikasi aturan transisi bersama |
> > | koreksi mudah, otoritas terkonsentrasi | sulit ditulis ulang sepihak, recovery terkoordinasi sulit |
> >
> > Keduanya tetap bergantung pada software, identity, operasi, dan governance. **Pilih arsitektur dari trust model yang dibutuhkan, bukan dari kata "decentralized".**
> >
> > ### Security Claim Lebih Dulu
> >
> > | Claim | Isi |
> > |---|---|
> > | **State integrity** | transisi diterima mengikuti aturan yang disepakati |
> > | **Authorization** | aksi terlindungi butuh otorisasi valid sesuai policy aplikasi |
> > | **Ordering/finality** | history memenuhi asumsi konfirmasi yang dinyatakan |
> > | **Availability** | cukup banyak participant independen menjaga layanan |
> > | **Auditability** | aksi relevan bisa ditelusuri ke evidence |
> > | **Privacy** | data dan metadata yang terungkap tetap dalam batas |
> >
> > **Jangan pilih ledger sebelum claim dan adversary-nya eksplisit.** Claim harus *falsifiable*.
> >
> > ### Posisi dalam Kuliah
> >
> > **Desentralisasi mengubah tempat trust diletakkan, bukan menghilangkannya.** Trust tersebar ke ledger, key, protokol, governance, dan layanan off-chain. Hasil yang diharapkan adalah **assurance model untuk seluruh dApp**, bukan daftar fitur blockchain.

> [!cornell] #### Summary
>
> dApp adalah **sistem terdistribusi** dengan banyak trust boundary; ledger yang utuh tidak menjamin fakta dunia nyata benar. Pemilihan DLT dimulai dari **security claim** (integrity, authorization, finality, availability, auditability, privacy) dan adversary yang jelas.

> [!ad-libitum]- Additional Information
>
> #### Kapan Tidak Perlu Blockchain
> Bila ada satu otoritas yang dipercaya semua pihak, database dengan **append-only log** yang ditandatangani sering sudah cukup dan lebih murah. NISTIR 8202 menyediakan panduan keputusan.
>
> #### Proyek Eksplorasi Mandiri
> 1. Tulis tiga claim falsifiable untuk dApp voting organisasi kampus, beserta counter-evidence.
> 2. Gambar jalur value pada kasus supply chain dan tandai titik yang bisa berbohong.
>
> #### Bacaan Lanjutan
> - NISTIR 8202, *Blockchain Technology Overview*
> - NISTIR 8301, *Blockchain Networks: Token Design and Management Overview*
