---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4020 Kriptografi]]

> [!cornell] Validasi, Rantai, dan Daur Hidup Sertifikat
>
> > ## Questions/Cues
> >
> > - Bagaimana sertifikat diterbitkan dan apa peran RA?
> > - Apa saja yang diperiksa penerima ketika memvalidasi sertifikat?
> > - Apa itu rantai sertifikat dan *trust anchor*?
> > - Mengapa sertifikat kedaluwarsa atau dicabut, dan apa itu CRL?
> > - Di mana sertifikat digital dipakai?
> >
> > ## Reference Points
> >
> > - IF4020 Kriptografi — Sertifikat Digital (Slides 18-43)
>
> > ### Penerbitan
> >
> > Alurnya: **pemohon** membuat pasangan kunci, **RA (Registration Authority)** memverifikasi identitas, **CA** menerbitkan dan menandatangani, lalu **relying party** memeriksa. Pasangan kunci dapat dibuat oleh pemohon atau perangkat aman; **kunci privat tidak pernah dikirim ke CA**, hanya kunci publik.
> >
> > ### Validasi oleh Penerima
> >
> > 1. Periksa **tanda tangan CA** dengan kunci publik CA.
> > 2. Periksa **masa berlaku** dan kecocokan nama dengan layanan yang diakses.
> > 3. Pastikan **Key Usage** sesuai.
> > 4. Validasi **rantai sertifikat** hingga *trust anchor*.
> > 5. Periksa status pencabutan lewat **CRL** atau **OCSP**.
> >
> > Verifikasi tanda tangan CA secara konkret: cari kunci publik CA penerbit, dekripsi tanda tangan di dalam sertifikat dengan kunci itu, lalu **bandingkan dengan hash sertifikat**. Sama berarti asli.
> >
> > **Studi kasus Bank Mandiri**: klik gembok di bilah alamat, lalu *Connection is secure*, ikon sertifikat, dan *Details*. Kunci publiknya RSA dengan modulus $n$ 2048 bit dan eksponen $e = $ `010001` (65537). Penerbitnya *DigiCert EV RSA CA G2*, yang kunci publiknya juga RSA 2048 bit dengan $e = 65537$.
> >
> > ### Rantai Sertifikat
> >
> > ```mermaid
> > flowchart TD
> >     R["Root CA<br/>trust anchor"] -->|"menandatangani"| I["Intermediate CA"]
> >     I -->|"menandatangani"| E["End-entity certificate<br/>server, pengguna, perangkat"]
> > ```
> >
> > Setiap sertifikat diverifikasi terhadap penerbitnya, dan validasi berakhir pada **trust anchor** yang sudah dikonfigurasi.
> >
> > ### Memastikan Pemilik Sertifikat
> >
> > Sertifikat bersifat publik sehingga situs palsu bisa menyalinnya. Maka pemilik harus dibuktikan dengan **challenge-response**: hanya server asli yang punya kunci privat untuk menjawab tantangan. Penggunaan umumnya: pemilik menandatangani pesan, penerima memverifikasi dengan kunci publik di sertifikat, dan dapat menanyakan status ke repositori CA.
> >
> > **Jenis sertifikat**: *server*, *personal*, *organization*, dan *developer certificate*.
> >
> > ### Kedaluwarsa dan Pencabutan
> >
> > Masa berlaku memaksa pengguna **mengganti pasangan kunci secara periodik**, karena makin lama dipakai makin besar peluang dikriptanalisis. Bila kunci privat bocor sebelum kedaluwarsa, sertifikat harus **dicabut (revoked)** dan kunci diganti.
> >
> > **CRL (Certificate Revocation List)** adalah daftar nomor seri sertifikat yang dicabut, diterbitkan periodik dan **ditandatangani** CA. Klien mengunduhnya lalu memeriksa nomor seri.
> >
> > ### Siklus Hidup
> >
> > Registrasi, pembuatan kunci, penerbitan, penggunaan, lalu perpanjangan atau pencabutan, didukung pencatatan, audit, pengelolaan kunci, dan prosedur pemulihan.
> >
> > ```mermaid
> > flowchart TD
> >     G["Pasangan kunci dibuat"] --> C["Sertifikat diterbitkan"]
> >     C --> U["Kunci digunakan"]
> >     U -->|"kunci privat bocor"| V["Sertifikat dicabut"]
> >     U -->|"masa berlaku habis"| X["Sertifikat kedaluwarsa"]
> >     X -->|"umur kunci belum terlampaui"| C
> >     X -->|"umur kunci terlampaui"| G
> >     V --> G
> > ```
> >
> > ### Pemakaian
> >
> > **TLS/HTTPS** (identitas domain dan negosiasi koneksi), **S/MIME** (email bertanda tangan atau terenkripsi), **tanda tangan dokumen**, **IPsec** dan identitas perangkat, serta **SET** (*Secure Electronic Transactions*). Slide juga menunjukkan peringatan browser pada server web tanpa sertifikat digital.

> [!cornell] #### Summary
>
> Sertifikat diterbitkan setelah **RA** memverifikasi identitas dan **CA** menandatangani. Penerima harus memeriksa **tanda tangan CA, masa berlaku, nama, Key Usage, rantai sampai trust anchor**, serta status pencabutan (**CRL/OCSP**). Sertifikat saja tidak membuktikan lawan bicara adalah pemiliknya, sehingga perlu **challenge-response**. Daur hidupnya berakhir lewat kedaluwarsa atau **pencabutan** lalu pembaruan.

> [!ad-libitum]- Additional Information
>
> #### OCSP vs CRL
>
> CRL berisi seluruh daftar pencabutan sehingga bisa besar dan basi. **OCSP** menanyakan status satu sertifikat secara daring, tetapi membocorkan situs yang dikunjungi; **OCSP stapling** membuat server melampirkan jawaban bertanda tangan. Tren terbaru: sejumlah CA seperti Let's Encrypt menghentikan OCSP dan kembali ke CRL, disertai masa berlaku sertifikat yang makin pendek.
>
> #### Certificate Transparency
>
> Semua sertifikat TLS publik dicatat pada log *append-only* sehingga penerbitan yang salah dapat terdeteksi. Cari domain di `crt.sh`.
>
> #### Proyek Eksplorasi Mandiri
> 1. Buat Root CA dan Intermediate CA sendiri dengan OpenSSL, terbitkan sertifikat server, lalu verifikasi rantainya dengan `openssl verify`.
> 2. Cabut sertifikat tersebut dan hasilkan CRL.
>
> #### Bacaan Lanjutan
> - RFC 5280 (validasi jalur sertifikat) dan RFC 6960 (OCSP).
