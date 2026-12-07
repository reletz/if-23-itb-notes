---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4020 Kriptografi]]

> [!cornell] Klasifikasi Lightweight Cryptography dan Standar NIST
>
> > ## Questions/Cues
> >
> > - Apa saja empat kategori primitif LWC dan contohnya?
> > - Mengapa tidak ada LWC untuk kriptografi kunci publik?
> > - Bagaimana NIST memilih standar LWC?
> > - Mengapa ASCON terpilih?
> >
> > ## Reference Points
> >
> > - IF4020 Kriptografi — Kriptografi Bobot Ringan (Slides 17-30)
>
> > ### Klasifikasi
> >
> > ```mermaid
> > flowchart TD
> >     L["Primitif LWC"] --> B["Block cipher"]
> >     L --> S["Stream cipher"]
> >     L --> H["Hash function"]
> >     L --> A["AE / AEAD"]
> > ```
> >
> > | Kategori | Contoh | Keterangan |
> > |---|---|---|
> > | Block cipher | **PRESENT**, SIMON, SPECK, KATAN/KATANTAN, PRIDE, RECTANGLE, GIFT, versi kecil AES | PRESENT sangat populer (<2k GE); SIMON dan SPECK rancangan NSA (slide menyebut SPECK dihentikan penggunaannya) |
> > | Stream cipher | **Trivium**, **Grain**, Spritz, Enocoro | lebih kecil dan cepat; Trivium bagian eSTREAM, Grain cocok untuk RFID |
> > | Hash | **PHOTON**, **SPONGENT**, Lesamnta-LW | otentikasi dan integritas; SPONGENT mirip SHA-3 tetapi kecil |
> > | AEAD | **ASCON**, ACORN | kategori terpenting dalam standardisasi modern |
> >
> > Slide juga mendaftar "CAESAR candidates (AES-GCM-SIV, OCB)" pada kategori AEAD. Lihat [[Trivium, Salsa20, dan ChaCha20]] untuk Trivium.
> >
> > ### Mengapa Tidak Ada LWC Kunci Publik
> >
> > 1. Kunci publik **jauh lebih kompleks** di hardware maupun software.
> > 2. **Boros energi**: AES/PRESENT butuh orde mikrojoule, ECC orde **milijoule** (ribuan kali). RFID pasif tak berbaterai; energinya dari medan *reader*.
> > 3. **Lambat**: perkalian skalar ECC 256 bit memakan ratusan ribu hingga jutaan siklus, bisa lebih dari 1 detik pada mikrokontroler 8 bit; AES/LWC hanya ribuan siklus. RFID yang harus merespons dalam <10 ms tidak mungkin memakainya.
> > 4. **Use case tidak membutuhkannya**: otentikasi sederhana, enkripsi cepat, dan integritas cukup dengan kriptografi simetris. Kunci publik berguna untuk pertukaran kunci dan tanda tangan, tetapi perangkat ultra-terbatas biasanya sudah dibekali **pre-shared key**.
> > 5. Standar **NIST LWC (SP 800-232)** hanya mencakup primitif simetris (AEAD dan hash).
> >
> > ### Standardisasi NIST
> >
> > Pada **2018–2023** NIST mengadakan kompetisi mencari AEAD dan hash aman untuk IoT. **Pemenang (2023): keluarga ASCON**, terdiri dari ASCON-128, ASCON-128a, ASCON-80pq (AEAD), ASCON-HASH, dan ASCON-XOF.
> >
> > Alasan terpilih: **area kecil** (sekitar 2,5k GE), **aman** terhadap serangan klasik dan side-channel, **performa baik** di hardware dan software, serta **struktur sponge sederhana**.

> [!cornell] #### Summary
>
> Primitif LWC terbagi menjadi **block cipher** (PRESENT, SIMON, GIFT), **stream cipher** (Trivium, Grain), **hash** (PHOTON, SPONGENT), dan **AEAD** (ASCON, ACORN). **Kunci publik tidak punya versi ringan** karena terlalu kompleks, boros, lambat, dan sering tidak diperlukan bila ada *pre-shared key*. NIST memilih **ASCON** pada 2023.

> [!ad-libitum]- Additional Information
>
> #### Catatan atas Slide
>
> Slide menyebut ACORN "finalis NIST LWC". ACORN sebenarnya masuk portofolio akhir kompetisi **CAESAR** untuk kategori lightweight, di mana ASCON juga terpilih sebagai pilihan pertama; finalis NIST LWC antara lain GIFT-COFB, Grain-128AEAD, TinyJambu, Xoodyak, dan SPARKLE. AES-GCM-SIV juga bukan kandidat CAESAR.
>
> #### Pengaruh Pre-shared Key
>
> Tanpa kunci publik, distribusi dan pencabutan kunci menjadi masalah operasional: satu perangkat yang dibongkar membocorkan kuncinya, jadi gunakan kunci berbeda per perangkat.
>
> #### Proyek Eksplorasi Mandiri
> 1. Bandingkan ukuran kode implementasi AES-GCM dan ASCON pada mikrokontroler atau di Compiler Explorer.
>
> #### Bacaan Lanjutan
> - NIST SP 800-232 dan NIST IR 8454.
> - Bogdanov dkk. (2007), *PRESENT: An Ultra-Lightweight Block Cipher*.
