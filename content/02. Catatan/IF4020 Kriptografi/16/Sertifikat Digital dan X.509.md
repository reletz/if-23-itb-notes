---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4020 Kriptografi]]

> [!cornell] Sertifikat Digital dan X.509
>
> > ## Questions/Cues
> >
> > - Mengapa kunci publik perlu disertifikasi?
> > - Apa isi minimal sebuah sertifikat digital dan siapa yang menerbitkannya?
> > - Bagaimana CA menandatangani sertifikat?
> > - Apa saja field dan ekstensi penting pada X.509?
> >
> > ## Reference Points
> >
> > - IF4020 Kriptografi — Sertifikat Digital (Slides 2-17)
>
> > ### Otentikasi dengan Challenge-Response
> >
> > Kriptografi kunci publik dipakai luas, misalnya agar *client* memastikan server bank yang dituju asli. *Client* mengirim **challenge** berupa string acak (*nonce*) 128 bit, misalnya `F37C2412 8F60E0C8 73BFF201 2E9556B1`. Server mengenkripsinya dengan **kunci privat** (sama dengan menandatangani). *Client* mendekripsi dengan kunci publik server; bila hasilnya sama dengan nonce, server memang memegang kunci privat pasangannya.
> >
> > ### Masalah: Kunci Publik Tanpa Identitas
> >
> > 1. Kunci publik tidak memiliki kode yang mengidentifikasi pemiliknya.
> > 2. Kunci publik dapat disalin dan dikirim lewat jaringan.
> > 3. Penyerang bisa mengganti kunci publik dengan miliknya; penerima sulit memastikan pemiliknya.
> >
> > Akibatnya muncul **impersonation attack** atau *phishing*, misalnya peniruan situs BCA pada tahun 2001.
> >
> > ### Sertifikat Digital
> >
> > **Sertifikat digital** adalah dokumen elektronik yang **mengikat kunci publik dengan identitas pemiliknya**, diterbitkan dan **ditandatangani oleh CA (Certification Authority)**. Isi minimalnya: identitas subjek, kunci publik subjek, nama CA (*issuer*), dan **tanda tangan CA**; ditambah nomor seri, masa berlaku, dan sebagainya. CA biasanya institusi terpercaya (contoh: DigiCert).
> >
> > Cara CA membuat sertifikat untuk Alice:
> >
> > 1. Hitung **hash** (misalnya SHA-512) dari kunci publik beserta seluruh informasi identitas pemohon.
> > 2. **Enkripsi hash dengan kunci privat CA**; hasilnya tanda tangan digital CA.
> >
> > ```mermaid
> > flowchart LR
> >     I["Identitas Alice +<br/>kunci publik Alice"] --> H["Hash"]
> >     H --> S["Tanda tangan dengan<br/>kunci privat CA"]
> >     I --> C["Sertifikat Alice"]
> >     S --> C
> > ```
> >
> > Sertifikat dapat dianggap "surat pengantar" dari CA. Agar bisa diverifikasi, **kunci publik CA harus diketahui luas**. Sertifikat **tidak rahasia** dan disimpan di *certificate repository*.
> >
> > Yang dibuktikan sertifikat: **identitas subjek**, **kunci publik** beserta algoritmanya, **otorisasi CA** (perubahan isi dapat dideteksi), dan **batas penggunaan** (masa berlaku dan ekstensi).
> >
> > ### Standar X.509
> >
> > Format sertifikat antar CA bisa berbeda, sehingga **ITU** menetapkan standar **X.509** (versi 1, 2, 3) yang dipakai luas di internet.
> >
> > | Field | Arti |
> > |---|---|
> > | Version | versi X.509 |
> > | Serial Number | bersama nama CA mengidentifikasi sertifikat secara unik |
> > | Certificate Signature Algorithm | algoritma tanda tangan (contoh MD5RSA, SHA1RSA) |
> > | Issuer | nama CA, biasanya nama domain |
> > | Validity period | awal dan akhir masa berlaku |
> > | Subject name | entitas yang disertifikasi |
> > | Subject Public Key Info | kunci publik dan algoritmanya |
> > | Issuer ID, Subject ID | pengenal unik opsional |
> > | Extensions | ekstensi opsional |
> > | Signature, Signature algorithm | tanda tangan CA dan algoritmanya |
> >
> > ### Ekstensi Penting X.509 v3
> >
> > | Ekstensi | Kegunaan |
> > |---|---|
> > | **Subject Alternative Name (SAN)** | nama DNS, IP, atau identitas alternatif yang dilindungi |
> > | **Key Usage** | batas penggunaan kunci (`digitalSignature`, `keyEncipherment`) |
> > | **Extended Key Usage** | tujuan spesifik (`serverAuth`, `clientAuth`) |
> > | **Basic Constraints** | apakah mewakili CA, dan batas kedalaman rantai |
> > | Subject / Authority Key Identifier | mengidentifikasi kunci subjek dan penerbit |
> > | CRL Distribution Points / AIA | lokasi informasi pencabutan atau status |

> [!cornell] #### Summary
>
> Kunci publik sendiri tidak membawa identitas sehingga rawan **impersonation**. **Sertifikat digital** menyelesaikannya dengan **mengikat identitas dan kunci publik** lewat tanda tangan **CA** atas hash isi sertifikat. Formatnya distandarkan oleh **X.509**, dengan field seperti issuer, masa berlaku, dan Subject Public Key Info, serta ekstensi v3 seperti **SAN**, **Key Usage**, dan **Basic Constraints**.

> [!ad-libitum]- Additional Information
>
> #### Membaca Sertifikat dari Terminal
>
> ```bash
> openssl s_client -connect example.com:443 -servername example.com </dev/null | openssl x509 -noout -text
> ```
>
> #### Algoritma Usang
>
> MD5RSA dan SHA1RSA pada contoh slide sudah tidak aman; pada 2008 peneliti memalsukan sertifikat CA memanfaatkan kolisi MD5. Sertifikat modern memakai SHA-256 dengan RSA atau ECDSA.
>
> #### Proyek Eksplorasi Mandiri
> 1. Buka sertifikat sebuah situs perbankan di browser dan petakan tiap field ke tabel di atas.
> 2. Buat sertifikat *self-signed* dengan `openssl req -x509` dan amati peringatan browser.
>
> #### Bacaan Lanjutan
> - RFC 5280, *Internet X.509 PKI Certificate and CRL Profile*.
