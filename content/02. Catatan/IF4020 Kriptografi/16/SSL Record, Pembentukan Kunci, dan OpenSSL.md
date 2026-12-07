---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4020 Kriptografi]]

> [!cornell] SSL Record, Pembentukan Kunci, dan OpenSSL
>
> > ## Questions/Cues
> >
> > - Bagaimana master secret dan kunci enkripsi diturunkan?
> > - Apa yang dilakukan sub-protokol SSL Record pada data?
> > - Mengapa SSL memperlambat komunikasi?
> > - Apa beda TLS dan SSL, serta apa itu OpenSSL?
> >
> > ## Reference Points
> >
> > - IF4020 Kriptografi — SSL dan TLS (Slides 28-43)
>
> > ### Tiga Tahap Turunan Kunci
> >
> > ```mermaid
> > flowchart LR
> >     P["Premaster secret<br/>+ ClientRandom<br/>+ ServerRandom"] --> M["Master secret<br/>384 bit"]
> >     M --> K["Key material"]
> >     K --> KM["client/server MAC"]
> >     K --> KC["client/server cipher key"]
> >     K --> KI["client/server IV"]
> > ```
> >
> > - **Master secret**: dihitung kedua pihak. Untuk tiap label `'A'`, `'BB'`, `'CCC'`: $\text{MD5}(pre \parallel \text{SHA}(\text{label} \parallel pre \parallel CR \parallel SR))$. Tiga hasil MD5 digabung menjadi **384 bit**.
> > - **Key material**: konstruksi sama, tetapi memakai **master secret** menggantikan premaster dan urutan random-nya server lalu client; blok hash terus dibuat sampai cukup.
> > - **Pemotongan**: key material dibagi menjadi **client MAC, server MAC** (rahasia untuk MAC), **client cipher, server cipher** (kunci simetris), dan **client IV, server IV** (untuk mode CBC).
> >
> > Setelah ini kanal aman selesai dibentuk dan `http://` pada URL menjadi `https://`. Tanpa SSL, koneksi rentan **pemalsuan pesan, pencurian data, dan penyadapan**.
> >
> > ### Sub-protokol SSL Record
> >
> > Pada pengirim: data aplikasi **difragmentasi**, **dikompresi**, ditambah **MAC**, **dienkripsi**, lalu diberi **header record**.
> >
> > ```mermaid
> > flowchart LR
> >     D["Data aplikasi"] --> F["Fragmentasi"] --> C["Kompresi"] --> M["Tambah MAC"] --> E["Enkripsi"] --> H["Tambah header"]
> > ```
> >
> > Format record: header **Content Type, Major Version, Minor Version, Compressed Length**; bagian terenkripsi berisi plainteks (opsional terkompresi) dan **MAC** sepanjang 0, 16, atau 20 byte. Penerima membalik prosesnya: dekripsi, otentikasi dengan MAC, dekompresi, rakit ulang.
> >
> > ### Overhead
> >
> > SSL **2 sampai 10 kali lebih lambat** daripada sesi TCP biasa. Pada **handshake**, client melakukan operasi kunci publik dan server operasi kunci privat (client biasanya menunggu server). Pada **transfer data**, bebannya enkripsi simetris. Akselerator perangkat keras (kartu PCI) dapat dipasang pada server.
> >
> > ### TLS
> >
> > Tahun 1996 Netscape mengajukan SSL ke **IETF** untuk distandarkan, hasilnya **TLS** (RFC 2246), dapat dianggap **SSL 3.1**, implementasi pertama 1999. Format record sama, tetapi berbeda pada: nomor versi, MAC, fungsi *pseudorandom*, kode *alert*, cipher suite, jenis sertifikat client, pesan `certificate_verify` dan `finished`, komputasi kriptografi, dan *padding*.
> >
> > ### OpenSSL
> >
> > Toolkit kriptografi **open-source** yang mengimplementasikan SSL/TLS, *fork* dari SSLeay (akhir 1990-an), berlisensi **Apache 2.0**.
> >
> > | Komponen | Fungsi |
> > |---|---|
> > | `libcrypto` | implementasi AES, RSA, SHA, HMAC, dll. |
> > | `libssl` | lapisan protokol SSL/TLS |
> > | `openssl` (CLI) | kunci, CSR, sertifikat, konversi format, debugging TLS |
> >
> > ```bash
> > # buat private key
> > openssl genpkey -algorithm RSA -out key.pem -pkeyopt rsa_keygen_bits:2048
> > # buat CSR
> > openssl req -new -key key.pem -out req.csr
> > # lihat sertifikat
> > openssl x509 -in cert.pem -text -noout
> > ```

> [!cornell] #### Summary
>
> Dari **premaster secret** dan dua nilai acak diturunkan **master secret** (384 bit), lalu **key material** yang dipotong menjadi rahasia MAC, kunci cipher, dan IV untuk masing-masing arah. **SSL Record** memfragmentasi, mengompresi, memberi MAC, mengenkripsi, dan menambah header. Biaya terbesarnya ada pada operasi kunci publik saat handshake. **TLS** adalah versi standar IETF dari SSL, dan **OpenSSL** implementasinya yang paling banyak dipakai.

> [!ad-libitum]- Additional Information
>
> #### Mengapa Sebagian Desain Ini Ditinggalkan
>
> Kompresi sebelum enkripsi memungkinkan serangan **CRIME**; pola MAC-then-Encrypt dengan CBC membuka **padding oracle** (POODLE, Lucky13); MD5 dan SHA-1 sudah lemah. TLS 1.3 memakai **HKDF** untuk turunan kunci dan **AEAD** untuk record.
>
> #### Kunci Terpisah per Arah
>
> Memisahkan kunci client dan server mencegah serangan *reflection*, yaitu pesan sendiri dikirim balik dan diterima sebagai pesan lawan.
>
> #### Proyek Eksplorasi Mandiri
> 1. Jalankan `openssl speed rsa2048 aes-256-gcm` dan bandingkan biaya operasi kunci publik dengan simetris.
> 2. Buat server TLS lokal dengan `openssl s_server` dan hubungkan dengan `s_client`.
>
> #### Bacaan Lanjutan
> - Stephen Thomas, *SSL and TLS Essentials*.
> - RFC 6101 (SSL 3.0) dan RFC 5869 (HKDF).
