---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5101 Manajemen Data]]

> [!cornell] Jenis Data Security dan Pembatasan Confidentiality serta Regulation
>
> > ## Questions/Cues
> >
> > - Apa saja **jenis** data security?
> > - Apa beda **need-to-know** dan **allowed-to-know**?
> > - Apa tingkatan **klasifikasi kerahasiaan**?
> > - Apa contoh **data teregulasi**?
> >
> > ## Reference Points
> >
> > - IF5101 — Data Security (Pages 36-43)
> > - DAMA-DMBOK 2nd Edition, 2017, Chapter 7
>
> > ### Jenis Data Security
> >
> > | Jenis | Inti |
> > | --- | --- |
> > | **Facility** | Pertahanan pertama: minimal data center terkunci dengan akses terbatas. Manusia adalah titik terlemah |
> > | **Device** | Kebijakan akses perangkat mobile, penyimpanan di laptop/DVD/CD/USB, penghapusan dan pembuangan sesuai records management, anti-malware dan enkripsi, kesadaran kerentanan |
> > | **Credential** | Tiap pengguna punya kredensial; sesuai sensitivitas: identity management system, standar user ID email, standar password, multi-factor identification |
> > | **Electronic communication** | Latih pengguna tidak mengirim info pribadi atau rahasia lewat email dan pesan; anggap blog, portal, wiki, forum, dan media sosial **tidak aman** |
> >
> > ### Dua Konsep Pembatasan
> >
> > - **Confidentiality level**: data yang tidak boleh diketahui di luar organisasi atau di bagian tertentu; dibagikan secara **need-to-know**.
> > - **Regulation**: kategori dari aturan eksternal (hukum, perjanjian, bea cukai, regulasi industri); dibagikan secara **allowed-to-know**.
> >
> > ### Klasifikasi Kerahasiaan
> >
> > ```mermaid
> > flowchart LR
> >     A["For general<br/>audiences"] --> B["Internal use<br/>only"] --> C["Confidential"] --> D["Restricted<br/>confidential"] --> E["Registered<br/>confidential"]
> > ```
> >
> > | Level | Aturan |
> > | --- | --- |
> > | **For general audiences** | Tersedia bagi siapa pun termasuk publik |
> > | **Internal use only** | Terbatas karyawan/anggota, risiko kecil bila tersebar |
> > | **Confidential** | Tidak boleh keluar organisasi tanpa NDA atau sejenisnya |
> > | **Restricted confidential** | Hanya individu berperan tertentu dengan need-to-know |
> > | **Registered confidential** | Siapa pun yang mengakses harus **menandatangani perjanjian legal** dan bertanggung jawab atas kerahasiaannya |
> >
> > ### Data Teregulasi
> >
> > Kategori dengan tindakan proteksi serupa digabung menjadi **regulation family**:
> >
> > - **PII/PPI**: apa pun yang mengidentifikasi individu (nama, alamat, telepon).
> > - **Financially sensitive data**: informasi finansial, termasuk data pemegang saham/insider yang belum dipublikasikan.
> > - **PHI**: data kesehatan dan perawatan medis.
> > - **Educational records**: data pendidikan seseorang.
> >
> > ### Regulasi Industri dan Kontrak
> >
> > - **PCI-DSS**: informasi yang mengidentifikasi pemilik rekening di lembaga keuangan: nama, nomor kartu (angka apa pun di kartu), nomor rekening, tanggal kedaluwarsa.
> > - **Competitive advantage / trade secret**: metode, campuran, formula, sumber, desain, alat, resep, atau teknik proprietary, dilindungi regulasi industri atau hukum IP.
> > - **Contractual restrictions**: kontrak vendor dan mitra mengatur informasi mana boleh digunakan dan dibagikan.

> [!cornell] #### Summary
>
> Keamanan mencakup **facility, device, credential, dan electronic communication**. Pembatasan digerakkan oleh **kerahasiaan** (need-to-know, lima tingkat dari publik hingga registered confidential) dan **regulasi** (allowed-to-know: PII, finansial, PHI, pendidikan, PCI-DSS, rahasia dagang, kontrak).

> [!ad-libitum]- Additional Information
>
> #### Data Loss Prevention
>
> Alat **DLP** memindai email, endpoint, dan penyimpanan untuk pola data teregulasi berdasarkan label klasifikasi.
>
> #### Proyek Eksplorasi Mandiri
>
> 1. Tetapkan level kerahasiaan dan regulation family untuk tiap kolom tabel `mahasiswa`.
>
> #### Bacaan Lanjutan
>
> - PCI Security Standards Council: PCI DSS.
> - UU No. 27 Tahun 2022 (PDP).
