---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4020 Kriptografi]]

> [!cornell] CSPRNG - Blum Blum Shub dan Berbasis RSA
>
> > ## Questions/Cues
> >
> > - Bagaimana algoritma Blum Blum Shub (BBS) membangkitkan bit acak?
> > - Apa arti lulus *next-bit test*?
> > - Mengapa keamanan BBS bergantung pada faktorisasi $n$?
> > - Bagaimana penyerang yang tahu $p$ dan $q$ memundurkan state?
> > - Bagaimana CSPRNG berbasis RSA bekerja?
> >
> > ## Reference Points
> >
> > - IF4020 Kriptografi — Pembangkit Bilangan Acak (Slides 10-22)
>
> > ### Blum Blum Shub
> >
> > Dibuat 1986 oleh Lenore Blum, Manuel Blum, dan Michael Shub. BBS adalah CSPRNG paling sederhana dan sangkil secara teoretis, berbasis teori bilangan, dengan bentuk $x_i = x_{i-1}^2 \bmod n$.
> >
> > 1. Pilih prima rahasia $p, q$ dengan $p \equiv q \equiv 3 \pmod 4$.
> > 2. $n = pq$ (**bilangan bulat Blum**).
> > 3. Pilih seed $s$, $2 \le s < n$, relatif prima dengan $n$; hitung $x_0 = s^2 \bmod n$.
> > 4. Iterasi: $x_i = x_{i-1}^2 \bmod n$ dan keluarkan $z_i =$ **LSB** dari $x_i$.
> >
> > **Contoh**: $p = 11$, $q = 23$, $n = 253$, $s = 3$, $x_0 = 9$. Diperoleh $x_1..x_5 = 81, 236, 36, 31, 202$, sehingga bit acaknya $1\,0\,0\,1\,0$.
> >
> > ### Mengeluarkan $j$ Bit
> >
> > Boleh diambil $j$ bit LSB, dengan $j \le \log_2(\log_2 n)$. Contoh: $p = 11351$, $q = 11987$, $n = 136064437$, $s = 80331757$, $j = 4$, $x_0 = 131273718$.
> >
> > | $i$ | $x_i$ | $z_i = x_i \bmod 2^4$ |
> > |---|---|---|
> > | 1 | 47497112 | 1000 |
> > | 2 | 69993144 | 1000 |
> > | 3 | 13810821 | 0101 |
> >
> > Barisan blok: $1000\ 1000\ 0101 \ldots$ (angka $x_0$ pada slide salah ketik; nilai di atas sudah dihitung ulang).
> >
> > ### Sifat
> >
> > - Lulus **next-bit test**: diberi $k$ bit, bit berikutnya tidak bisa ditebak dengan peluang lebih besar dari $\tfrac{1}{2}$.
> > - ***Unpredictable to the left* dan *to the right***: bit sebelum maupun sesudah tidak dapat diprediksi.
> > - $x_i$ dapat dihitung langsung: $x_i = x_0^{\,2^i \bmod \lambda(n)} \bmod n$ dengan $\lambda(n) = \text{KPK}(p-1, q-1)$.
> >
> > ### Keamanan: Memundurkan State
> >
> > Memundurkan BBS berarti menghitung **akar kuadrat modulo $n$**: sangat sulit tanpa faktor $n$, mudah bila $p, q$ diketahui lewat **CRT**. Langkahnya: pecah $x^2 \equiv y \pmod n$ menjadi modulo $p$ dan modulo $q$, cari akarnya, gabungkan dengan CRT menjadi **empat kandidat**, pilih yang benar, lalu ulangi mundur.
> >
> > **Contoh**: $n = 253$, $x_4 = 31$. Maka $x_3^2 \equiv 9 \pmod{11}$ sehingga $x_3 \equiv 3$ atau $8$; dan $x_3^2 \equiv 8 \pmod{23}$ sehingga $x_3 \equiv 10$ atau $13$. CRT memberi $\{102, 36, 217, 151\}$. Misalnya kasus $(3, 10)$: $3 + 11k \equiv 10 \pmod{23}$, $k = 9$, $x_3 = 102$.
> >
> > State sebelumnya haruslah **residu kuadrat** (ia sendiri hasil pengkuadratan):
> >
> > | Kandidat | mod 11 | mod 23 | Residu di keduanya? |
> > |---|---|---|---|
> > | 102 | 3 | 10 | tidak |
> > | **36** | 3 | 13 | **ya** |
> > | 151 | 8 | 13 | tidak |
> > | 217 | 8 | 10 | tidak |
> >
> > Residu kuadrat mod 11: $\{0,1,3,4,5,9\}$; mod 23: $\{0,1,2,3,4,6,8,9,12,13,16,18\}$. Jadi $x_3 = 36$, cocok dengan contoh. Karena itu $n$ harus **besar** agar tidak dapat difaktorkan.
> >
> > ### CSPRNG Berbasis RSA
> >
> > 1. Pilih prima rahasia $p, q$ dan $e$ relatif prima dengan $(p-1)(q-1)$.
> > 2. $n = pq$.
> > 3. Pilih seed $s$ sebagai $x_0$ ($2 \le s \le n$).
> > 4. Iterasi $x_i = x_{i-1}^{\,e} \bmod n$, keluarkan $z_i = $ LSB dari $x_i$.
> >
> > ```mermaid
> > flowchart LR
> >     S["seed"] --> X["x_i = x_(i-1)^e mod n<br/>BBS: e = 2"]
> >     X --> Z["z_i = LSB(x_i)"]
> >     X -->|"state berikutnya"| X
> > ```

> [!cornell] #### Summary
>
> **BBS** mengiterasi $x_i = x_{i-1}^2 \bmod n$ dengan $n = pq$ (bilangan Blum, $p,q \equiv 3 \bmod 4$) dan mengeluarkan LSB. Ia lulus **next-bit test**. Keamanannya bertumpu pada **sulitnya faktorisasi $n$**: dengan $p$ dan $q$, akar kuadrat modular lewat **CRT** dan syarat **residu kuadrat** memungkinkan state dimundurkan. **CSPRNG berbasis RSA** serupa, memakai pangkat $e$.

> [!ad-libitum]- Additional Information
>
> #### Mengapa $p \equiv 3 \pmod 4$
>
> Pada prima jenis ini akar kuadrat residu $y$ mudah: $y^{(p+1)/4} \bmod p$. Selain itu $-1$ bukan residu kuadrat, sehingga dari empat akar tepat satu yang juga residu kuadrat. Itulah mengapa mundurnya BBS tunggal.
>
> #### Mengapa Jarang Dipakai
>
> Satu kuadrat modular 2048 bit hanya menghasilkan beberapa bit, jauh lebih lambat daripada DRBG berbasis AES atau ChaCha20 yang dipakai sistem nyata.
>
> #### Proyek Eksplorasi Mandiri
> 1. Lanjutkan contoh: dari $x_3 = 36$ pulihkan $x_2$ dan $x_1$.
> 2. Implementasikan BBS dan jalankan uji frekuensi bit.
>
> #### Bacaan Lanjutan
> - Blum, Blum, Shub (1986), *A Simple Unpredictable Pseudo-Random Number Generator*.
