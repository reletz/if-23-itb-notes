---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4020 Kriptografi]]

> [!cornell] PKI dalam Praktik dan PSrE Indonesia
>
> > ## Questions/Cues
> >
> > - Di mana PKI diterapkan, dan apa tantangan serta ancamannya?
> > - Apa praktik baik membangun PKI?
> > - Bagaimana PKI bertransisi ke kriptografi pasca-kuantum?
> > - Apa itu PSrE dan tanda tangan elektronik dalam regulasi Indonesia?
> >
> > ## Reference Points
> >
> > - IF4020 Kriptografi — Public Key Infrastructure (Slides 17-28)
>
> > ### Penerapan
> >
> > **TLS/HTTPS** (autentikasi server, koneksi terenkripsi), **VPN dan jaringan** (autentikasi perangkat atau pengguna), **email dan dokumen** (tanda tangan, kadang enkripsi), serta **IoT dan enterprise** (identitas perangkat, komunikasi antarmesin).
> >
> > ### Tantangan dan Ancaman
> >
> > | Tata kelola | Keamanan |
> > |---|---|
> > | salah konfigurasi CA, profil, atau *trust store* | kunci privat subscriber atau CA bocor |
> > | validasi sertifikat tidak lengkap atau dinonaktifkan | penerbitan keliru atau tanpa verifikasi memadai |
> > | masa berlaku, inventaris, pencabutan buruk | serangan pada registrasi, administrator, atau sistem CA |
> > | ketergantungan pada ketersediaan dan interoperabilitas | algoritma dan ukuran kunci usang |
> >
> > ### Praktik Baik
> >
> > - Tetapkan **Certificate Policy (CP)** dan **Certification Practice Statement (CPS)** yang jelas.
> > - Pisahkan Root CA dari CA penerbit; terapkan **least privilege**.
> > - Gunakan algoritma, parameter, dan masa berlaku sesuai standar.
> > - **Inventarisasi** sertifikat dan otomatisasi penerbitan, pemantauan, pembaruan.
> > - Uji berkala pencabutan, pemulihan, rotasi kunci, audit, dan respons insiden.
> >
> > ### Transisi Pasca-Kuantum
> >
> > Komputer kuantum berskala relevan mengancam **RSA** dan **ECC** yang menjadi dasar PKI. Transisi **PQC** mencakup inventaris algoritma, pembaruan profil sertifikat, perangkat CA/HSM, protokol, dan interoperabilitas. Algoritma standar seperti **ML-DSA** dapat menjadi bagian pembaruan. PKI harus dirancang agar mampu mengelola pergantian algoritma secara terukur.
> >
> > ### Penyedia PKI
> >
> > Global: **DigiCert, GlobalSign, Sectigo, Entrust, Let's Encrypt** (otomatis untuk HTTPS), dan **IdenTrust**.
> >
> > ### PSrE di Indonesia
> >
> > Di Indonesia penyedia layanan terkait PKI disebut **Penyelenggara Sertifikasi Elektronik (PSrE)**, dan sertifikat digital disebut **sertifikat elektronik**. **PSrE bukan PKI itu sendiri**; ia penyelenggara yang mengoperasikan komponen PKI (terutama CA) dalam kerangka regulasi.
> >
> > | No | PSrE | Situs |
> > |---|---|---|
> > | 1 | BSrE (BSSN) | `bsre.bssn.go.id` |
> > | 2 | Peruri | `ca.peruri.co.id` |
> > | 3 | Privy | `privy.id` |
> > | 4 | VIDA | `vida.id` |
> > | 5 | DigiSign | `digisign.id` |
> > | 6 | Tilaka | `tilaka.id` |
> > | 7 | Xignature | `xignature.co.id` |
> >
> > Daftar resmi: `tte.komdigi.go.id/listpsrenew`. Untuk **Coretax**, DJP mencantumkan empat PSrE noninstansi: Privy, VIDA, Vipas Inovasi Teknologi, dan Digital Tandatangan Asli.
> >
> > ### Istilah Regulasi
> >
> > - **Sertifikat elektronik**: dokumen berisi tanda tangan elektronik dan identitas yang menunjukkan status subjek hukum para pihak, diterbitkan PSrE. Definisi ini berbeda dari sertifikat digital menurut kriptografi.
> > - **Tanda tangan elektronik (TTE)**: informasi elektronik yang dilekatkan atau terkait dengan informasi lain sebagai alat **verifikasi dan autentikasi**.
> >
> > Fungsi TTE: menggantikan tanda tangan basah pada dokumen elektronik, memungkinkan kantor tanpa kertas, dibuat memakai sertifikat elektronik dari PSrE Indonesia, dilindungi **UU ITE Pasal 11** sejak 2008, dan dipercaya swasta, pemerintah, serta sistem peradilan.

> [!cornell] #### Summary
>
> PKI menopang TLS, VPN, email, dokumen, dan IoT, tetapi rentan pada salah konfigurasi, validasi yang lemah, dan kebocoran kunci; penangkalnya **CP/CPS**, pemisahan Root CA, inventaris otomatis, serta uji pencabutan. Ke depan PKI harus siap bermigrasi ke **PQC** seperti **ML-DSA**. Di Indonesia, **PSrE** (misalnya BSrE, Peruri, Privy, VIDA) menerbitkan sertifikat elektronik untuk **tanda tangan elektronik** yang diakui UU ITE.

> [!ad-libitum]- Additional Information
>
> #### TTE Tersertifikasi vs Tidak
>
> PP 71/2019 membedakan TTE **tersertifikasi** (memakai sertifikat dari PSrE Indonesia) dan **tidak tersertifikasi** (misalnya sekadar gambar tanda tangan yang ditempel). Gambar tanda tangan hasil *scan* tidak memberi integritas apa pun.
>
> #### Otomatisasi dengan ACME
>
> Let's Encrypt menerbitkan sertifikat lewat protokol **ACME** (RFC 8555): server membuktikan kendali atas domain, lalu sertifikat 90 hari diperbarui otomatis, misalnya dengan `certbot`.
>
> #### Proyek Eksplorasi Mandiri
> 1. Verifikasi sebuah dokumen PDF bertanda tangan elektronik dan telusuri rantai sertifikatnya sampai root Indonesia.
>
> #### Bacaan Lanjutan
> - UU No. 11/2008 tentang ITE dan perubahannya; PP No. 71/2019.
> - NIST FIPS 204, *ML-DSA*.
