---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4020 Kriptografi]]

> [!cornell] ECDSA dan Schnorr Signature
>
> > ## Questions/Cues
> >
> > - Apa yang berubah ketika DSA dipindahkan ke kurva eliptik?
> > - Bagaimana signing dan verifying pada ECDSA?
> > - Apa keunggulan skema Schnorr, terutama soal komputasi di awal?
> > - Bagaimana membuktikan verifikasi Schnorr bekerja?
> >
> > ## Reference Points
> >
> > - IF4020 Kriptografi — ElGamal Signature, DSA, ECDSA, dan Schnorr (Slides 21-28)
>
> > ### ECDSA
> >
> > **ECDSA (Elliptic Curve Digital Signature Algorithm)** adalah varian DSA yang komputasinya dilakukan pada **kurva eliptik** ([[Kurva Eliptik pada Medan Berhingga]]). Besaran yang dipakai:
> >
> > - Kurva $y^2 = x^3 + ax + b \pmod p$.
> > - **Titik basis** $G$ pada kurva, dan bilangan $n$ dengan $nG = O$ (titik di tak hingga).
> > - Kunci privat $d$, kunci publik **titik** $Q = dG$.
> > - Pesan $m$.
> >
> > ### Signing ECDSA
> >
> > 1. Pilih $k$ acak, $1 \le k \le n-1$.
> > 2. Hitung $kG = (x_1, y_1)$.
> > 3. $r = x_1 \bmod n$.
> > 4. Hitung $k^{-1} \bmod n$.
> > 5. $e = \text{HASH}(m)$ (SHA-1, SHA-2, dst.).
> > 6. $s = k^{-1}(e + dr) \bmod n$.
> > 7. Tanda tangan: $(r, s)$.
> >
> > **Catatan koreksi**: slide menulis $r = x_1 \bmod p$, $k^{-1} \bmod q$, dan $s \bmod p$. Sesuai standar dan agar cocok dengan langkah verifikasi di slide berikutnya, ketiganya harus **mod $n$** (orde titik $G$).
> >
> > ### Verifying ECDSA
> >
> > 1. Periksa $r, s \in [1, n-1]$.
> > 2. $e = \text{HASH}(m)$, $w = s^{-1} \bmod n$.
> > 3. $u_1 = ew \bmod n$ dan $u_2 = rw \bmod n$.
> > 4. Hitung titik $(x_1, y_1) = u_1 G + u_2 Q$.
> > 5. Valid jika $r = x_1 \bmod n$.
> >
> > Verifikasi benar karena $u_1 G + u_2 Q = (u_1 + u_2 d)G = s^{-1}(e + rd)G = kG$.
> >
> > ### Skema Schnorr
> >
> > Seperti ElGamal, Schnorr berbasis **logaritma diskrit**, tetapi **meminimalkan komputasi saat penandatanganan**: pekerjaan utama **tidak bergantung pada pesan** sehingga bisa dilakukan saat prosesor *idle*. Digunakan prima $p$ (sekitar 1024 bit) dengan $p \equiv 1 \pmod q$, dengan $q$ prima 160 bit (sepanjang hash SHA-1).
> >
> > **Kunci**: pilih $\alpha$ dengan $\alpha^q \equiv 1 \pmod p$; $(\alpha, p, q)$ boleh dipakai bersama satu kelompok. Kunci privat $s$ ($0 < s < q$), kunci publik $v = \alpha^{-s} \bmod p$.
> >
> > **Signing**:
> >
> > 1. Pilih $r$ acak ($0 < r < q$), hitung $x = \alpha^r \bmod p$ (**pre-processing**, tidak butuh pesan).
> > 2. $e = H(M \parallel x)$.
> > 3. $y = (r + se) \bmod q$. Tanda tangan: $(e, y)$.
> >
> > **Verifying**: hitung $x' = \alpha^{y} v^{e} \bmod p$ lalu periksa $e = H(M \parallel x')$. Ini bekerja karena $\alpha^y v^e = \alpha^y \alpha^{-se} = \alpha^{y - se} = \alpha^r = x \pmod p$.
> >
> > ```mermaid
> > sequenceDiagram
> >     participant A as Penanda tangan
> >     participant B as Verifikator
> >     A->>A: pre-processing x = α^r mod p
> >     A->>A: e = H(M gabung x), y = r + s·e mod q
> >     A->>B: M, (e, y)
> >     B->>B: x' = α^y · v^e mod p
> >     B->>B: cek e = H(M gabung x')
> > ```

> [!cornell] #### Summary
>
> **ECDSA** memindahkan DSA ke kurva eliptik: kunci publik $Q = dG$, tanda tangan $r = x_1 \bmod n$ dan $s = k^{-1}(e + dr) \bmod n$, valid bila titik $u_1G + u_2Q$ menghasilkan $r$ yang sama. **Schnorr** juga berbasis logaritma diskrit tetapi bagian mahalnya, $x = \alpha^r \bmod p$, dapat **dihitung sebelum pesan ada**; tanda tangan $(e, y)$ diverifikasi dengan membangun ulang $x' = \alpha^y v^e$.

> [!ad-libitum]- Additional Information
>
> #### Perbandingan Ringkas
>
> | Skema | Basis masalah sulit | Isi tanda tangan | Catatan |
> |---|---|---|---|
> | DSA | logaritma diskrit | $(r, s)$ | standar lama NIST |
> | ECDSA | ECDLP | $(r, s)$ | TLS, Bitcoin, Ethereum |
> | Schnorr | logaritma diskrit | $(e, y)$ | sederhana, linear |
> | EdDSA | ECDLP (kurva Edwards) | $(R, S)$ | lihat [[EdDSA dan Ed25519]] |
>
> #### Mengapa Schnorr Baru Populer Belakangan
>
> Schnorr dipatenkan hingga sekitar 2008, sehingga standar memilih DSA. Sifat **linear**-nya memungkinkan *signature aggregation* (MuSig) dan dipakai pada Bitcoin Taproot (BIP-340).
>
> #### Proyek Eksplorasi Mandiri
> 1. Buat parameter Schnorr kecil (misalnya $q = 11$, $p = 23$) dan jalankan satu putaran signing dan verifying dengan tangan.
> 2. Coba demo ECDSA di `8gwifi.org/ecsignverify.jsp`, ubah satu karakter pesan, dan amati hasilnya.
>
> #### Bacaan Lanjutan
> - SEC 1, *Elliptic Curve Cryptography* (Certicom).
> - BIP-340, *Schnorr Signatures for secp256k1*.
