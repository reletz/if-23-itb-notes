---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4020 Kriptografi]]

> [!cornell] SSL-TLS dan Sub-protokol Handshake
>
> > ## Questions/Cues
> >
> > - Apa itu protokol kriptografi, dan mengapa TCP/IP perlu diamankan?
> > - Bagaimana sejarah SSL dan TLS, serta di lapisan mana ia bekerja?
> > - Pesan apa saja yang dipertukarkan pada handshake?
> > - Apa isi ClientHello dan ServerHello?
> >
> > ## Reference Points
> >
> > - IF4020 Kriptografi — SSL dan TLS (Slides 4-27)
>
> > ### Protokol Kriptografi
> >
> > **Protokol** adalah aturan berisi rangkaian langkah yang melibatkan dua pihak atau lebih untuk menyelesaikan suatu kegiatan. **Protokol kriptografi** memakai algoritma kriptografi, misalnya untuk berbagi komponen rahasia, membangkitkan bilangan acak, otentikasi, dan enkripsi. Contoh: **SSL, TLS, IPSec, Kerberos**, dan pertukaran kunci [[Hybrid Cryptography dan Diffie-Hellman|Diffie-Hellman]]. Kebanyakan untuk dua entitas, sebagian untuk lebih (misalnya telekonferensi).
> >
> > ### Mengapa Perlu TLS
> >
> > TCP/IP tidak mengamankan komunikasi: pesan dikirim sebagai **plainteks** (bisa disadap) dan perubahan oleh pihak ketiga (**man-in-the-middle**) tidak terdeteksi. **TLS** bekerja di **antara lapisan Application dan Transport**, seolah menjadi lapisan keamanan tambahan. Tujuannya memberi **privasi dan integritas data** antara dua aplikasi; ia standar de facto keamanan internet, terutama browser dan server web.
> >
> > ```mermaid
> > flowchart TD
> >     A["Application: HTTP, SMTP, FTP"] --> T["TLS (lapisan keamanan)"]
> >     T --> TR["Transport: TCP"]
> >     TR --> I["Internet: IP"]
> >     I --> N["Network access"]
> > ```
> >
> > ### Sejarah
> >
> > | Versi | Keterangan |
> > |---|---|
> > | SSL 1.0 | desain internal Netscape, sekitar 1994, tidak dirilis |
> > | SSL 2.0 | Netscape, November 1994; bermasalah keamanan |
> > | SSL 3.0 | Netscape dan Paul Kocher, November 1996 |
> > | TLS 1.0 | standar IETF (RFC 2246), Januari 1999; tidak interoperabel dengan SSL 3.0 |
> > | TLS 1.1, 1.2, 1.3 | 2006, 2008, 2018 |
> >
> > ### Komponen SSL
> >
> > SSL adalah protokol **client-server** (browser sebagai client, website sebagai server); client memulai. Dua sub-protokolnya:
> >
> > 1. **SSL Handshaking**: membangun kanal aman. Mencakup salam, otentikasi (opsional), pembentukan **kunci sesi** simetris memakai kunci publik, serta negosiasi enkripsi, hash, MAC, dan kompresi.
> > 2. **SSL Record**: memakai kanal itu untuk membungkus seluruh data ([[SSL Record, Pembentukan Kunci, dan OpenSSL]]).
> >
> > ### Urutan Pesan Handshake
> >
> > ```mermaid
> > sequenceDiagram
> >     participant C as Client
> >     participant S as Server
> >     C->>S: ClientHello (versi, cipher suites, ekstensi, ClientRandom)
> >     S->>C: ServerHello (versi, cipher suite, ServerRandom)
> >     S->>C: Certificate, ServerKeyExchange (bila perlu)
> >     S->>C: CertificateRequest (opsional), ServerHelloDone
> >     C->>S: Certificate (opsional), ClientKeyExchange
> >     C->>S: CertificateVerify (bila diminta)
> >     C->>S: ChangeCipherSpec, Finished
> >     S->>C: ChangeCipherSpec, Finished
> > ```
> >
> > - **ServerKeyExchange**: parameter publik bila memakai Diffie-Hellman (DHE/ECDHE).
> > - **ClientKeyExchange**: kunci publik DH client, atau pada metode RSA, **premaster secret** yang dienkripsi dengan kunci publik server. Premaster terdiri atas 2 byte versi SSL dan 46 byte acak.
> > - **CertificateVerify**: client menandatangani transkrip handshake untuk membuktikan memegang kunci privat.
> > - **ChangeCipherSpec**: pesan selanjutnya terenkripsi dengan kunci baru. **Finished** adalah pesan terenkripsi pertama, memverifikasi integritas seluruh handshake.
> >
> > ### Isi Hello
> >
> > | Field ClientHello | Keterangan |
> > |---|---|
> > | Protocol version | SSLv3 = (3,0), TLS 1.0 = (3,1) |
> > | Random | 32 byte: 4 byte waktu dan 28 byte acak; **mencegah replay** |
> > | Session ID | untuk memakai ulang material kriptografi sesi lama |
> > | Cipher suites | daftar algoritma yang didukung |
> > | Compression method | metode kompresi |
> >
> > Ekstensi seperti **SNI, ALPN, supported groups** juga disertakan. **ServerHello** memilih versi, cipher suite (biasanya preferensi terbaik client, tetapi tidak wajib), random, dan session ID.
> >
> > Nama cipher suite menyebut algoritma kunci publik, simetris, dan hash, misalnya `SSL_RSA_WITH_3DES_EDE_CBC_SHA`. Suite awal `SSL_NULL_WITH_NULL_NULL` tidak mengamankan apa pun.
> >
> > ### Validasi Sertifikat
> >
> > Server mengirim rangkaian sertifikat X.509. Client harus mengenali CA tepercaya pada rantai (satu CA boleh menerbitkan sertifikat untuk CA lain) dan memastikan sertifikat belum dicabut lewat **CRL** ([[Validasi, Rantai, dan Daur Hidup Sertifikat]]).

> [!cornell] #### Summary
>
> **TLS**, penerus **SSL**, berada di antara lapisan aplikasi dan transport untuk memberi **privasi dan integritas** di atas TCP/IP yang polos. Sub-protokol **handshake** menegosiasikan algoritma (**cipher suite**), mengotentikasi server dengan **sertifikat X.509**, dan membentuk **kunci sesi** simetris dari premaster secret serta nilai acak kedua pihak, ditutup dengan **ChangeCipherSpec** dan **Finished**.

> [!ad-libitum]- Additional Information
>
> #### TLS 1.3 Berbeda
>
> Handshake pada slide mengikuti SSL/TLS 1.2. **TLS 1.3** cukup 1-RTT (bahkan 0-RTT untuk sesi lanjutan), menghapus pertukaran kunci RSA statis, kompresi, RC4, dan CBC; hanya (EC)DHE dengan cipher **AEAD**, sehingga ada *forward secrecy*.
>
> #### Catatan Koreksi
>
> Slide menyebut SSL didefinisikan di RFC 2246. RFC 2246 sebenarnya mendefinisikan **TLS 1.0**; SSL 3.0 didokumentasikan belakangan sebagai RFC 6101.
>
> #### Proyek Eksplorasi Mandiri
> 1. Tangkap handshake dengan Wireshark dan identifikasi setiap pesan di diagram.
> 2. Jalankan `openssl s_client -connect example.com:443 -tls1_2 -msg` lalu bandingkan dengan `-tls1_3`.
>
> #### Bacaan Lanjutan
> - RFC 8446 (TLS 1.3) dan RFC 5246 (TLS 1.2).
