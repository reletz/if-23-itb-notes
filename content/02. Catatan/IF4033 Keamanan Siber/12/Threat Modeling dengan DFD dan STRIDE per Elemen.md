---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4033 Keamanan Siber]]

> [!cornell] Threat Modeling dengan DFD dan STRIDE per Elemen
>
> > ## Questions/Cues
> >
> > - Apa empat pertanyaan threat modeling?
> > - Apa simbol DFD dan bagaimana menggambar zona kepercayaan?
> > - Properti apa yang dilanggar tiap huruf STRIDE?
> > - Ancaman STRIDE mana yang relevan untuk tiap elemen DFD?
> > - Di mana authorization seharusnya diletakkan?
> >
> > ## Reference Points
> >
> > - IF4033 — Rangkuman Cyber Security (Pages 8-9)
>
> > ### Empat Pertanyaan (Threat Modeling Manifesto)
> >
> > | # | Pertanyaan | Alat |
> > |---|---|---|
> > | 1 | *What are we working on?* | Model sistem (DFD) |
> > | 2 | *What can go wrong?* | STRIDE, ATT&CK |
> > | 3 | *What are we going to do about it?* | Kontrol, D3FEND |
> > | 4 | *Did we do a good job?* | Validasi, review |
> >
> > ### Simbol DFD
> >
> > | Simbol | Elemen | Contoh |
> > |---|---|---|
> > | Persegi panjang | External entity | Student, LMS |
> > | Lingkaran | Process | Auth service |
> > | Dua garis sejajar | Data store | User DB |
> > | Panah | Data flow | HTTPS request |
> > | Garis putus-putus | Trust boundary | Internet / DMZ |
> >
> > ### Contoh: University Mobile App API
> >
> > ```mermaid
> > flowchart LR
> >     subgraph U["Untrusted: Internet"]
> >         ST["Student mobile app"]
> >         AT["Attacker"]
> >     end
> >     subgraph DMZ["Semi-trusted: DMZ"]
> >         GW(("API Gateway"))
> >     end
> >     subgraph IN["Trusted: internal network"]
> >         AU(("Auth Service"))
> >         AC(("Academic Service"))
> >         DB[("Student DB")]
> >     end
> >     LMS["LMS pihak ketiga"]
> >     ST -->|"HTTPS + JWT"| GW
> >     AT -->|"abuse attempts"| GW
> >     GW --> AU
> >     GW --> AC
> >     AC --> DB
> >     AC <-->|"REST"| LMS
> > ```
> >
> > ### STRIDE
> >
> > | Huruf | Ancaman | Melanggar | Pertanyaan khas |
> > |---|---|---|---|
> > | **S** | Spoofing | Authenticity | Bisa pura-pura jadi user atau service lain? |
> > | **T** | Tampering | Integrity | Data bisa diubah in transit atau at rest? |
> > | **R** | Repudiation | Non-repudiation | User bisa menyangkal aksi tanpa bukti? |
> > | **I** | Information disclosure | Confidentiality | Data bisa bocor ke pihak tak berwenang? |
> > | **D** | Denial of service | Availability | Layanan bisa dihabiskan atau di-crash? |
> > | **E** | Elevation of privilege | Authorization | Bisa dapat hak yang tidak seharusnya? |
> >
> > ### STRIDE per Elemen
> >
> > Supaya tidak brute force mengecek enam ancaman di setiap panah:
> >
> > | Elemen | S | T | R | I | D | E |
> > |---|---|---|---|---|---|---|
> > | External entity | X | | X | | | |
> > | Process | X | X | X | X | X | X |
> > | Data store | | X | X | X | X | |
> > | Data flow | | X | | X | X | |
> >
> > ### STRIDE pada Login Flow
> >
> > | | Skenario | Dampak |
> > |---|---|---|
> > | S | Credential stuffing memakai password bocor | Account takeover |
> > | T | Klaim role di token yang tidak di-sign diubah | Privilege abuse |
> > | R | Tidak ada audit log perubahan nilai | Tidak bisa membuktikan siapa yang mengubah |
> > | I | Error verbose mengungkap "user exists" | User enumeration |
> > | D | Percobaan login tanpa batas menghabiskan auth service | Outage |
> > | E | Mahasiswa memanggil endpoint khusus dosen | Manipulasi nilai |
> >
> > ### Latihan: `POST /api/attendance/checkin`
> >
> > Mahasiswa memindai QR di kelas. Contoh jawaban:
> >
> > - **S**: memakai token/akun teman untuk check-in.
> > - **T**: mengubah payload (ID kelas, timestamp, lokasi) atau memakai ulang/membagikan foto QR.
> > - **R**: "saya sudah presensi" padahal tidak, atau sebaliknya. Dibuktikan lewat log yang mencatat siapa, kapan, dan dari device mana.
> >
> > Titip absen dengan **sengaja memberikan akun** bukan spoofing murni, karena pemilik akun ikut memberikannya.
> >
> > ### Poin dari Contoh Sistem Kampus
> >
> > - Spoofing juga mencakup **komponen palsu** (pura-pura jadi API gateway, service liar di jaringan). Autentikasi harus **dua arah**: bukan hanya peminta yang diperiksa, yang dimintai juga harus terbukti asli.
> > - Di data center fisik bisa muncul server tak dikenal. Karena itu sering dibuat **overlay network** (VPC) di atas jaringan fisik: performa turun sedikit, risikonya terukur.
> > - **Authorization di mana?** Auth service biasanya hanya authentication. Authorization harus **juga di service pemilik data**. Menitipkannya hanya di gateway adalah praktik buruk.
> > - Boundary lebih kecil lebih aman tetapi lebih repot. Boleh memilih boundary lebih besar asal **risikonya ditulis dan diterima**.
> > - **Risiko = likelihood × impact**. Ada dampak besar yang sangat tidak mungkin (butuh kemampuan setingkat NSA), ada dampak kecil yang mudah terjadi: "batu di gunung vs kerikil di dalam sepatu".

> [!cornell] #### Summary
>
> Threat modeling menjawab empat pertanyaan: apa yang dibangun (**DFD**), apa yang bisa salah (**STRIDE**), apa tindakannya, dan apakah sudah baik. **STRIDE per elemen** membatasi ancaman yang perlu dicek per jenis elemen; hanya **process** yang terkena keenamnya. Autentikasi harus dua arah, **authorization** ada di service pemilik data, dan prioritas mengikuti **likelihood × impact**.

> [!ad-libitum]- Additional Information
>
> #### Catatan Terkait
> [[STRIDE dan Pemetaan Kontrol]], [[Threat Modeling STRIDE dan Checklist Cloud-Native]], [[PASTA dan LINDDUN]].
>
> #### Tips dari Feedback UTS
> Tentukan ancaman yang relevan **karena aset dan bisnis di kasus**, lalu tunjuk fakta kasusnya. Hindari daftar generik.
>
> #### Proyek Eksplorasi Mandiri
> 1. Buat DFD dan tabel STRIDE dengan **OWASP Threat Dragon** untuk satu fitur aplikasi sendiri.
>
> #### Bacaan Lanjutan
> - threatmodelingmanifesto.org
> - Adam Shostack, *Threat Modeling: Designing for Security*.
