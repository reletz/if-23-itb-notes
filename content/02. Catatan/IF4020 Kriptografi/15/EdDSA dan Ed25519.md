---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4020 Kriptografi]]

> [!cornell] EdDSA dan Ed25519
>
> > ## Questions/Cues
> >
> > - Apa itu EdDSA dan kurva apa yang dipakainya?
> > - Bagaimana pasangan kunci Ed25519 diturunkan dari 32 byte acak?
> > - Bagaimana tanda tangan $(R, S)$ dibentuk secara deterministik?
> > - Mengapa persamaan verifikasi $[S]B = R + [e]A$ berlaku?
> >
> > ## Reference Points
> >
> > - IF4020 Kriptografi — EdDSA (Slides 2-14)
>
> > ### Apa Itu EdDSA?
> >
> > **EdDSA (Edwards-curve Digital Signature Algorithm)** adalah varian **Schnorr** ([[ECDSA dan Schnorr Signature]]) yang memakai kurva eliptik berbentuk **Edwards** atau **twisted Edwards**:
> >
> > $$a x^2 + y^2 = 1 + d x^2 y^2$$
> >
> > dengan $a$ dan $d$ elemen tak nol pada medan $K$. Contoh: $10x^2 + y^2 = 1 + 6x^2y^2$. Layanannya sama dengan tanda tangan digital lain: **otentikasi**, **integritas data**, dan **nir-penyangkalan**. Varian umum: **Ed25519** (hash SHA-512) dan **Ed448** (SHAKE256, keluarga SHA-3 dengan panjang keluaran fleksibel). Spesifikasinya **RFC 8032**.
> >
> > ### Notasi Ed25519
> >
> > | Simbol | Arti |
> > |---|---|
> > | $k$ | kunci privat awal, 32 byte acak |
> > | $s$ | skalar rahasia turunan $k$ |
> > | $B$ | titik basis pada kurva Edwards25519 |
> > | $L$ | orde titik basis $B$ |
> > | $A$ | kunci publik $A = [s]B$ |
> > | $r, R$ | skalar sementara dan titik $R = [r]B$ |
> > | $e, S$ | tantangan hash dan skalar tanda tangan |
> >
> > $[s]B$ adalah **perkalian skalar** pada grup titik kurva, bukan perkalian bilangan biasa.
> >
> > ### Pembangkitan Kunci
> >
> > ```mermaid
> > flowchart LR
> >     K["k: 32 byte acak"] --> H["h = SHA-512(k)<br/>64 byte"]
> >     H --> P1["separuh pertama:<br/>pruning menjadi s"]
> >     H --> P2["separuh kedua:<br/>prefix"]
> >     P1 --> A["A = [s]B"]
> >     A --> E["Encode: kunci publik<br/>32 byte"]
> > ```
> >
> > Jadi **$k$ tidak sama dengan $s$**; $s$ diturunkan lewat hashing dan pengaturan bit (*pruning*).
> >
> > ### Signing
> >
> > 1. Dari $h = \text{SHA-512}(k)$ ambil skalar $s$ dan **prefix**.
> > 2. $r = \text{SHA-512}(\text{prefix} \parallel M) \bmod L$, lalu $R = [r]B$.
> > 3. $e = \text{SHA-512}(R \parallel A \parallel M) \bmod L$.
> > 4. $S = (r + es) \bmod L$.
> >
> > Tanda tangan $\sigma = \text{ENCODE}(R) \parallel \text{ENCODE}(S)$, panjang **64 byte**. Nilai $r$ diturunkan **deterministik** dari prefix rahasia dan pesan, sehingga **tidak butuh nonce acak** baru. Hash $e$ mengikat tanda tangan pada pesan dan kunci publik.
> >
> > ### Verifying
> >
> > Dari $M$, $(R, S)$, dan $A$: hitung $e = \text{SHA-512}(R \parallel A \parallel M) \bmod L$, lalu periksa
> >
> > $$[S]B = R + [e]A$$
> >
> > Valid hanya bila persamaan terpenuhi **dan** seluruh validasi RFC lolos.
> >
> > Mengapa benar: $S = (r + es) \bmod L$. Kalikan dengan $B$: $[S]B = [r]B + [es]B = R + [e]A$.
> >
> > ### Catatan Keamanan
> >
> > - **Validasi sesuai RFC**: encoding titik, rentang $S$, dan kondisi lain; jangan hanya memeriksa persamaan ringkas.
> > - **Lindungi kunci privat** beserta material turunannya; gunakan pustaka tepercaya.
> > - **Deterministik**: tidak bergantung pada pembangkit acak saat signing.
> > - **Bukan post-quantum**: berbasis ECC, rentan terhadap algoritma Shor pada komputer kuantum berskala cukup.

> [!cornell] #### Summary
>
> **EdDSA** adalah skema bergaya **Schnorr** di atas kurva **(twisted) Edwards**; varian utamanya **Ed25519** dan **Ed448**. Pada Ed25519, $k$ (32 byte) di-hash SHA-512 menjadi skalar $s$ dan **prefix**, kunci publik $A = [s]B$. Tanda tangan $(R, S)$ dibentuk **deterministik** dengan $R = [r]B$ dan $S = r + es \bmod L$, diverifikasi dengan $[S]B = R + [e]A$. Kunci publik 32 byte, tanda tangan 64 byte, dan **tidak tahan komputer kuantum**.

> [!ad-libitum]- Additional Information
>
> #### Parameter Edwards25519
>
> Medan $p = 2^{255} - 19$, kurva $-x^2 + y^2 = 1 + d x^2 y^2$ dengan $d = -121665/121666$, kofaktor 8, dan tingkat keamanan sekitar 128 bit.
>
> #### Mengapa Disukai
>
> Rumus penjumlahan titik Edwards bersifat **lengkap** (berlaku untuk semua pasangan titik), sehingga mudah diimplementasikan *constant-time* dan lebih tahan serangan side-channel ([[Serangan Pasif, Aktif, dan Side-Channel]]). EdDSA dipakai pada OpenSSH (`ssh-ed25519`), TLS 1.3, Signal, dan Git signing, serta masuk **FIPS 186-5**.
>
> #### Proyek Eksplorasi Mandiri
> 1. Jalankan `ssh-keygen -t ed25519` dan bandingkan panjang kunci publiknya dengan RSA 3072 bit.
> 2. Tandatangani pesan yang sama dua kali dengan pustaka Ed25519 dan ECDSA, bandingkan apakah hasilnya identik.
>
> #### Bacaan Lanjutan
> - RFC 8032, *Edwards-Curve Digital Signature Algorithm (EdDSA)*.
> - Bernstein dkk., *High-speed high-security signatures* (2011).
