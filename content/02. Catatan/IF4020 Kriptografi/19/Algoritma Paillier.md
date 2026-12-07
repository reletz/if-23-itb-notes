---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4020 Kriptografi]]

> [!cornell] Algoritma Paillier
>
> > ## Questions/Cues
> >
> > - Apa dasar keamanan Paillier?
> > - Bagaimana membangkitkan kunci, mengenkripsi, dan mendekripsi?
> > - Mengapa perkalian cipherteks setara penjumlahan plainteks?
> > - Bagaimana contoh numeriknya?
> >
> > ## Reference Points
> >
> > - IF4020 Kriptografi — Enkripsi Homomorfik (Slides 15-28)
>
> > ### Dasar Keamanan
> >
> > **Paillier** (Pascal Paillier, 1999) adalah kriptografi kunci publik yang bertumpu pada sulitnya **composite residuosity problem**: $z$ disebut **residu ke-$n$** modulo $n^2$ bila ada $y$ dengan $z \equiv y^n \pmod{n^2}$. Contoh: $n = 8$, $z = 33$, jawabannya $y = 5$ karena $5^8 \equiv 33 \pmod{64}$. Makin besar $n$ dan $z$, makin sulit.
> >
> > ### Pembangkitan Kunci
> >
> > 1. Pilih prima $p, q$ dengan $\gcd(pq, (p-1)(q-1)) = 1$.
> > 2. $n = pq$ dan $\lambda = \text{KPK}(p-1, q-1)$.
> > 3. Pilih $g < n^2$.
> > 4. $\mu = \big(L(g^\lambda \bmod n^2)\big)^{-1} \bmod n$, dengan $L(x) = (x-1)/n$.
> >
> > Kunci publik $(g, n)$; kunci privat $(\lambda, \mu)$.
> >
> > ### Enkripsi dan Dekripsi
> >
> > - **Enkripsi** $0 \le m < n$: pilih $r$ acak, $\gcd(r, n) = 1$; $c = g^m r^n \bmod n^2$.
> > - **Dekripsi**: $m = L(c^\lambda \bmod n^2) \cdot \mu \bmod n$, atau ekuivalen $m = \dfrac{L(c^\lambda \bmod n^2)}{L(g^\lambda \bmod n^2)} \bmod n$.
> >
> > ### Contoh
> >
> > - **Kunci**: $p = 7$, $q = 11$, $n = 77$, $\lambda = 30$, $g = 5652$. $g^{30} \bmod 5929 = 3928$, $L = 3927/77 = 51$, $\mu = 51^{-1} \bmod 77 = 74$.
> > - **Enkripsi** $m = 42$, $r = 23$: $c = 5652^{42} \cdot 23^{77} \bmod 5929 = 4019 \cdot 606 \bmod 5929 = 4624$.
> > - **Dekripsi**: $4624^{30} \bmod 5929 = 4852$, $L = 63$, $m = 63 \cdot 74 \bmod 77 = 42$.
> >
> > ### Sifat Aditif
> >
> > $$c_1 c_2 = g^{m_1} r_1^n \cdot g^{m_2} r_2^n = g^{m_1+m_2} (r_1 r_2)^n \pmod{n^2}$$
> >
> > yaitu enkripsi dari $m_1 + m_2$ dengan $r = r_1 r_2$.
> >
> > **Inti bukti dekripsi**: $(1+n)^q \equiv 1 + qn \pmod{n^2}$, karena suku berderajat lebih tinggi habis dibagi $n^2$. Dengan teorema Carmichael, faktor acak $(r_1 r_2)^{n\lambda} \equiv 1$ hilang. Menulis $g^\lambda \equiv (1+n)^{[g]}$, diperoleh $L((c_1 c_2)^\lambda) \equiv (m_1 + m_2)[g]$ dan $\mu = [g]^{-1}$, sehingga $D(c_1 c_2) = (m_1 + m_2) \bmod n$.
> >
> > **Contoh**: $m_1 = 42$ ($c_1 = 4624$), $m_2 = 29$, $r_2 = 30$ ($c_2 = 1539$). $c_1 c_2 \bmod 5929 = 1536$, sama dengan $E(71, 690)$. Dekripsi: $1536^{30} \bmod 5929 = 155$, $L = 2$, $m = 2 \cdot 74 \bmod 77 = 71 = 42 + 29$.
> >
> > ```mermaid
> > flowchart LR
> >     A["c1 = 4624<br/>m1 = 42"] --> X["c1 x c2 mod 5929<br/>= 1536"]
> >     B["c2 = 1539<br/>m2 = 29"] --> X
> >     X --> D["Dekripsi: 71"]
> > ```

> [!cornell] #### Summary
>
> **Paillier** bersandar pada **composite residuosity problem**. Kunci publik $(g, n)$, privat $(\lambda, \mu)$; enkripsi $c = g^m r^n \bmod n^2$ dan dekripsi $L(c^\lambda \bmod n^2)\,\mu \bmod n$. Sifat utamanya **aditif**: mengalikan cipherteks menjumlahkan plainteks modulo $n$. Karena $r$ acak, plainteks sama menghasilkan cipherteks berbeda.

> [!ad-libitum]- Additional Information
>
> #### Pilihan $g$ yang Praktis
>
> Tidak semua $g < n^2$ sah: $L(g^\lambda \bmod n^2)$ harus punya invers modulo $n$. Pilihan umum $g = n + 1$ selalu sah dan membuat $g^m = 1 + mn \pmod{n^2}$ sehingga enkripsi lebih cepat.
>
> #### Perkalian dengan Konstanta
>
> $E(m)^k = E(km)$, sehingga server dapat menghitung jumlah berbobot (misalnya rata-rata atau skor model linear) tanpa dekripsi, tetapi tidak bisa mengalikan dua nilai terenkripsi.
>
> #### Proyek Eksplorasi Mandiri
> 1. Implementasikan Paillier dengan angka contoh, lalu ganti $g = n + 1$.
> 2. Coba pustaka `phe` (python-paillier).
>
> #### Bacaan Lanjutan
> - Paillier (1999), *Public-Key Cryptosystems Based on Composite Degree Residuosity Classes*.
