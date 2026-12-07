---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4020 Kriptografi]]

> [!cornell] ElGamal Signature dan DSA
>
> > ## Questions/Cues
> >
> > - Bagaimana skema tanda tangan ElGamal membangkitkan dan memverifikasi tanda tangan?
> > - Apa itu DSS dan DSA, dan apa hubungannya dengan ElGamal?
> > - Apa parameter publik dan privat DSA?
> > - Bagaimana rumus signing dan verifying DSA beserta contoh angkanya?
> > - Apa beda pendekatan DSA dengan RSA?
> >
> > ## Reference Points
> >
> > - IF4020 Kriptografi — ElGamal Signature, DSA, ECDSA, dan Schnorr (Slides 2-20)
>
> > ### Skema Tanda Tangan ElGamal
> >
> > ElGamal enkripsi memakai kunci publik untuk mengenkripsi; **ElGamal signature** membaliknya: **kunci privat membuat** tanda tangan, **kunci publik memverifikasi**. Parameter global: bilangan prima $q$ dan $\alpha$ yang merupakan **akar primitif** dari $q$.
> >
> > - **Kunci**: privat $X_A$ dengan $1 < X_A < q-1$; publik $\{q, \alpha, Y_A\}$ dengan $Y_A = \alpha^{X_A} \bmod q$.
> > - **Signing** untuk $m = H(M)$, $0 \le m \le q-1$:
> >     1. Pilih $K$ acak, $1 \le K \le q-1$, dengan $\gcd(K, q-1) = 1$.
> >     2. $S_1 = \alpha^{K} \bmod q$.
> >     3. $S_2 = K^{-1}(m - X_A S_1) \bmod (q-1)$.
> >     4. Tanda tangan: $(S_1, S_2)$.
> > - **Verifying**: $V_1 = \alpha^{m} \bmod q$ dan $V_2 = Y_A^{S_1} S_1^{S_2} \bmod q$. Valid bila $V_1 = V_2$.
> >
> > Dasarnya: untuk akar primitif, $\alpha^i \equiv \alpha^j \pmod q$ jika dan hanya jika $i \equiv j \pmod{q-1}$. Karena itu aritmetika pada eksponen dilakukan **modulo $q-1$**.
> >
> > ### Contoh ElGamal
> >
> > $q = 19$, $\alpha = 10$, $X_A = 16$, maka $Y_A = 10^{16} \bmod 19 = 4$. Hash pesan $m = 14$, pilih $K = 5$.
> >
> > - $S_1 = 10^5 \bmod 19 = 3$, $K^{-1} = 5^{-1} \bmod 18 = 11$.
> > - $S_2 = 11(14 - 16 \cdot 3) \bmod 18 = -374 \bmod 18 = 4$.
> > - $V_1 = 10^{14} \bmod 19 = 16$ dan $V_2 = 4^3 \cdot 3^4 \bmod 19 = 5184 \bmod 19 = 16$. **Valid**.
> >
> > ### DSS dan DSA
> >
> > **DSS (Digital Signature Standard)** adalah standar tanda tangan digital dari **NIST** (Agustus 1991, FIPS 186). Komponennya: algoritma **DSA (Digital Signature Algorithm)** dan fungsi hash **SHA-1**. DSA adalah algoritma kunci publik yang dikembangkan dari ElGamal signature, **khusus tanda tangan** (tidak bisa mengenkripsi). Digest SHA-1 berukuran 160 bit.
> >
> > ### Parameter dan Pembangkitan Kunci DSA
> >
> > | Parameter | Keterangan | Sifat |
> > |---|---|---|
> > | $p$ | prima $L$ bit, $512 \le L \le 1024$, kelipatan 64 | publik |
> > | $q$ | prima 160 bit, faktor dari $p-1$ | publik |
> > | $g$ | $h^{(p-1)/q} \bmod p > 1$, dengan $1 < h < p-1$ | publik |
> > | $x$ | $0 < x < q$ | **privat** |
> > | $y$ | $g^x \bmod p$ | publik |
> > | $k$ | acak per pesan, $0 < k < q$ | **rahasia** |
> >
> > ### Signing dan Verifying DSA
> >
> > **Signing**: $r = (g^k \bmod p) \bmod q$ dan $s = k^{-1}(H(m) + x r) \bmod q$. Kirim $m$ beserta $(r, s)$.
> >
> > **Verifying**:
> >
> > $$w = s^{-1} \bmod q,\quad u_1 = H(m)\,w \bmod q,\quad u_2 = r\,w \bmod q$$
> >
> > $$v = \big((g^{u_1} y^{u_2}) \bmod p\big) \bmod q$$
> >
> > Tanda tangan sah bila $v = r$.
> >
> > ```mermaid
> > flowchart LR
> >     M["Pesan m"] --> H["H(m)"]
> >     K["k acak"] --> R["r = (g^k mod p) mod q"]
> >     H --> S["s = k^-1 (H(m) + x r) mod q"]
> >     R --> S
> >     X["kunci privat x"] --> S
> >     R --> OUT["Tanda tangan (r, s)"]
> >     S --> OUT
> > ```
> >
> > ### Contoh Perhitungan DSA
> >
> > - **Kunci**: $p = 59419$, $q = 3301$ (karena $59418 \bmod 3301 = 0$), $h = 100$, $g = 18870$, $x = 3223$, $y = 29245$.
> > - **Signing**: $H(m) = 4321$, $k = 997$, $k^{-1} = 2907$. Maka $r = 848$ dan $s = 2907(4321 + 3223 \cdot 848) \bmod 3301 = 183$.
> > - **Verifying**: $w = 183^{-1} \bmod 3301 = 469$, $u_1 = 3036$, $u_2 = 1592$, $v = 848$. Karena $v = r$, **sah**.
> >
> > ### DSA vs RSA
> >
> > Pada **RSA**, digest dienkripsi dengan kunci privat lalu penerima mendekripsinya dan membandingkan dua digest ([[Tanda-tangan Digital dengan Hash dan RSA]]). Pada **DSS**, fungsi *Sig* menerima hash, $k$, parameter global, dan kunci privat lalu menghasilkan $(r, s)$; fungsi *Ver* tidak memulihkan digest, melainkan menghitung nilai $v$ yang dibandingkan dengan $r$.

> [!cornell] #### Summary
>
> **ElGamal signature** memakai $(q, \alpha, Y_A)$ publik dan $X_A$ privat; tanda tangan $(S_1, S_2)$ diverifikasi dengan $\alpha^m = Y_A^{S_1} S_1^{S_2} \bmod q$. **DSA** (bagian dari **DSS** milik NIST) diturunkan darinya, khusus tanda tangan: $r = (g^k \bmod p) \bmod q$, $s = k^{-1}(H(m)+xr) \bmod q$, dan sah bila $v = r$. Berbeda dari **RSA**, DSA tidak "mendekripsi" digest, serta butuh bilangan acak **$k$** yang rahasia untuk tiap pesan.

> [!ad-libitum]- Additional Information
>
> #### Mengapa Verifikasi DSA Benar
>
> Dari $s = k^{-1}(H + xr)$ diperoleh $k = s^{-1}(H + xr) = u_1 + x u_2 \pmod q$. Maka $g^{u_1} y^{u_2} = g^{u_1 + x u_2} = g^k \pmod p$, sehingga $v = r$.
>
> #### Bahaya Nonce yang Diulang
>
> Jika dua pesan ditandatangani dengan $k$ sama, nilai $r$ sama dan $k = (H_1 - H_2)(s_1 - s_2)^{-1} \bmod q$, lalu $x = (s_1 k - H_1) r^{-1} \bmod q$. Kunci privat bocor total. Kasus nyata: pembobolan kunci penandatanganan Sony PlayStation 3 (2010) pada ECDSA.
>
> #### Status Standar
>
> Parameter 512–1024 bit dan SHA-1 pada slide sudah usang. FIPS 186-4 mendukung $(L, N)$ = (2048, 224), (2048, 256), (3072, 256), dan **FIPS 186-5 (2023)** tidak lagi mengizinkan DSA untuk membuat tanda tangan baru.
>
> #### Proyek Eksplorasi Mandiri
> 1. Implementasikan DSA dengan angka contoh di atas, lalu tandatangani dua pesan dengan $k$ sama dan pulihkan $x$.
> 2. Cek semua akar primitif dari 19 dengan program kecil dan bandingkan dengan daftar $\{2, 3, 10, 13, 14, 15\}$.
>
> #### Bacaan Lanjutan
> - FIPS 186-4 dan FIPS 186-5, *Digital Signature Standard*.
> - RFC 6979, pembangkitan $k$ deterministik untuk DSA dan ECDSA.
