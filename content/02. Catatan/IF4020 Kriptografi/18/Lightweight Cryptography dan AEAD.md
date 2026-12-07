---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4020 Kriptografi]]

> [!cornell] Lightweight Cryptography dan AEAD
>
> > ## Questions/Cues
> >
> > - Apa itu *lightweight cryptography* dan perangkat apa yang membutuhkannya?
> > - Mengapa algoritma konvensional terlalu berat?
> > - Apa itu *authenticated encryption* (AE) dan mengapa enkripsi saja tidak cukup?
> > - Apa tambahan AEAD dibanding AE?
> > - Apa saja skema AEAD yang umum, dan bagaimana komponen AES-GCM?
> >
> > ## Reference Points
> >
> > - IF4020 Kriptografi — Kriptografi Bobot Ringan (Slides 2-16)
>
> > ### Lightweight Cryptography
> >
> > **LWC** adalah cabang kriptografi untuk perangkat **bersumber daya sangat terbatas**: perangkat IoT (sensor, tag), smart card, RFID, implan medis, jaringan sensor nirkabel, dan mikrokontroler 8/16 bit. Perangkat ini bermemori kecil, berdaya rendah, berprosesor sederhana, dan berkoneksi lambat. LWC harus **ringan** (memori dan komputasi), **hemat energi**, namun **tetap aman**.
> >
> > ### Mengapa Dibutuhkan
> >
> > - AES biasa butuh sekitar **20–30k GE (gate equivalent)**, sedangkan RFID hanya punya 4–8k GE.
> > - RSA/ElGamal terlalu lambat dan boros memori.
> > - Banyak perangkat IoT **tidak bisa diperbarui** dan berada di tempat publik sehingga mudah diserang secara fisik.
> >
> > Karena itu algoritma harus sangkil, mudah diimplementasikan di hardware kecil, dan **mendeteksi manipulasi pesan**.
> >
> > **Karakteristik**: area kecil (di bawah 10k GE, bahkan di bawah 2k GE untuk RFID), RAM hanya beberapa ratus byte, keamanan setara kriptografi modern, dan mendukung **AEAD**.
> >
> > ### Authenticated Encryption (AE)
> >
> > **AE** adalah skema simetris yang menyatukan **enkripsi** (kerahasiaan) dan **MAC** (integritas serta keaslian) secara aman. Input plainteks $P$ dan kunci $K$, keluaran cipherteks $C$ dan **tag otentikasi** $T$.
> >
> > Alasannya: **kerahasiaan tidak membuktikan cipherteks asli**. Cipherteks tanpa otentikasi dapat diubah tanpa terdeteksi andal oleh aplikasi. Dekripsi terotentikasi **baru melepas plainteks setelah verifikasi berhasil**.
> >
> > Slide memperlihatkan tiga skema komposisi: **Encrypt-then-MAC**, **Encrypt-and-MAC**, dan **MAC-then-Encrypt** ([[Algoritma MAC dan HMAC]]).
> >
> > ### AEAD
> >
> > **AEAD (Authenticated Encryption with Associated Data)** memperluas AE dengan **associated data (AD)**: data yang **tidak dienkripsi tetapi dilindungi integritasnya**, misalnya header IP/TLS, metadata paket, alamat, nomor urut, atau device ID. Bila AD berubah sedikit saja, tag gagal dan dekripsi ditolak.
> >
> > ```mermaid
> > flowchart LR
> >     K["Kunci K"] --> E["AEAD encrypt"]
> >     N["Nonce N"] --> E
> >     P["Plainteks P"] --> E
> >     A["Associated data A"] --> E
> >     E --> C["Cipherteks C"]
> >     E --> T["Tag T"]
> > ```
> >
> > Saat dekripsi, tag diperiksa; bila tidak cocok, **data tidak diberikan**.
> >
> > ### Skema yang Umum
> >
> > NIST menyarankan enkripsi terotentikasi terintegrasi sebagai pilihan default bila memungkinkan.
> >
> > | Skema | Komposisi | Catatan |
> > |---|---|---|
> > | **AES-GCM** | counter mode + otentikasi polinomial | didukung luas; **nonce wajib unik** per kunci |
> > | **AES-CCM** | counter mode + CBC-MAC | lingkungan terbatas dan nirkabel; nonce dan panjang pesan harus ditangani benar |
> > | **ChaCha20-Poly1305** | stream cipher + authenticator | baik tanpa akselerasi AES; Poly1305 sendiri bukan enkripsi |
> > | **Ascon-AEAD128** | berbasis sponge | standar NIST untuk perangkat terbatas |
> >
> > ### Komponen AES-GCM
> >
> > - **AES**: blok 128 bit, kunci 128/192/256 bit ([[AES Rijndael]]).
> > - **Mode Counter (CTR)** menjadikan AES seperti stream cipher sehingga bisa paralel.
> > - **Perkalian di medan Galois** menghasilkan tag.
> > - **Nonce/IV** (biasanya 96 bit) **wajib sekali pakai**.
> > - **AAD**: tidak dienkripsi, tetapi masuk perhitungan tag.

> [!cornell] #### Summary
>
> **LWC** melayani perangkat dengan area, memori, dan daya sangat kecil, tempat AES penuh atau RSA terlalu berat. Karena enkripsi saja tidak menjamin keaslian, dibutuhkan **AE** (enkripsi plus tag), dan **AEAD** yang juga melindungi **associated data** tanpa mengenkripsinya. Contoh: **AES-GCM, AES-CCM, ChaCha20-Poly1305, Ascon-AEAD128**.

> [!ad-libitum]- Additional Information
>
> #### Bahaya Nonce Berulang pada GCM
>
> Dua pesan dengan kunci dan nonce sama memakai keystream sama (XOR cipherteks = XOR plainteks), dan kunci otentikasi GHASH dapat dipulihkan sehingga tag bisa dipalsukan. Alternatif tahan salah pakai: **AES-GCM-SIV** (RFC 8452).
>
> #### AD Tidak Rahasia
>
> Jangan menaruh data sensitif di AD; ia dikirim terang. Gunanya mengikat konteks, misalnya agar paket untuk perangkat A tidak bisa dipakai ulang pada perangkat B.
>
> #### Proyek Eksplorasi Mandiri
> 1. Pakai `AESGCM` dari pustaka `cryptography` Python, ubah satu byte AD, dan amati `InvalidTag`.
>
> #### Bacaan Lanjutan
> - NIST SP 800-38D (GCM) dan SP 800-38C (CCM).
> - RFC 8439 (ChaCha20-Poly1305).
