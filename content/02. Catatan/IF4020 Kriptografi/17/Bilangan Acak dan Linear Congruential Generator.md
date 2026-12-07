---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4020 Kriptografi]]

> [!cornell] Bilangan Acak dan Linear Congruential Generator
>
> > ## Questions/Cues
> >
> > - Mengapa bilangan acak penting dalam kriptografi?
> > - Apa beda *true random* dan *pseudo-random*?
> > - Bagaimana LCG bekerja dan kapan periodenya penuh?
> > - Mengapa LCG tidak aman untuk kriptografi?
> > - Apa syarat sebuah CSPRNG?
> >
> > ## Reference Points
> >
> > - IF4020 Kriptografi — Pembangkit Bilangan Acak (Slides 2-9)
>
> > ### Bilangan Acak dalam Kriptografi
> >
> > **Bilangan acak** adalah bilangan yang nilai dan kemunculannya tidak dapat diprediksi; bisa berupa integer, bilangan riil 0 sampai 1, atau string biner. Kriptografi membutuhkannya untuk:
> >
> > 1. Parameter kunci publik, misalnya kunci privat $a$ pada Diffie-Hellman.
> > 2. Nilai $k$ pada enkripsi ElGamal ($1 \le k \le p-1$).
> > 3. **Initialization vector (IV)** pada cipher blok.
> > 4. **Nonce** pada *challenge and response*.
> > 5. Nilai acak pada handshake SSL/TLS.
> > 6. **Salt** pada otentikasi password.
> >
> > ### True Random vs PRNG
> >
> > Tidak ada prosedur komputasi yang menghasilkan barisan yang benar-benar acak. Hasil komputasi adalah **pseudo-random** karena bisa diulang. **PRNG (pseudo-random number generator)** bersifat **deterministik**: dengan **umpan (seed)** yang sama, barisannya sama.
> >
> > ### Linear Congruential Generator
> >
> > $$x_{n+1} = (a x_n + b) \bmod m$$
> >
> > dengan pengali $0 < a < m$, *increment* $0 < b < m$, modulus $m > 0$, dan $x_0$ **seed** yang harus dirahasiakan. Nilainya selalu $0 \le x_i < m$.
> >
> > **Contoh**: $x_{n+1} = (7x_n + 11) \bmod 17$, $x_0 = 0$ menghasilkan $11, 3, 15, 14, 7, 9, 6, 2, 8, 16, 4, 5, 12, 10, 13, 0, 11, 3, \ldots$ sehingga kembali berulang setelah 16 langkah.
> >
> > ### Periode
> >
> > Periode LCG tidak lebih besar dari $m$, dan sering jauh lebih kecil. Syarat periode penuh menurut slide:
> >
> > 1. $b$ relatif prima terhadap $m$.
> > 2. $a - 1$ habis dibagi semua faktor prima $m$.
> > 3. $a - 1$ kelipatan 4 bila $m$ kelipatan 4.
> > 4. $m > \max(a, b, x_0)$.
> > 5. $a > 0$, $b > 0$.
> >
> > **Catatan koreksi**: slide menulis periode penuh sebagai $m - 1$. Syarat di atas (teorema **Hull-Dobell**) sebenarnya menjamin periode **$m$**. Contoh di slide tidak memenuhi syarat 2 ($a - 1 = 6$ tidak habis dibagi 17), sehingga periodenya 16, bukan 17.
> >
> > ### Kelebihan dan Kelemahan
> >
> > LCG sederhana, cepat, dan statistiknya bagus, cocok untuk **simulasi** dan uji empiris. Namun barisannya **dapat diprediksi** dan berulang secara periodik, sehingga **tidak aman untuk kriptografi**.
> >
> > ### CSPRNG
> >
> > **CSPRNG (cryptographically secure pseudorandom generator)** harus:
> >
> > 1. Lolos **uji keacakan** secara statistik.
> > 2. **Tahan serangan** serius, yaitu upaya memprediksi bilangan berikutnya dari nilai sebelumnya.
> >
> > CSPRNG tetap tergolong pembangkit semu.
> >
> > ```mermaid
> > flowchart TD
> >     R["Pembangkit bilangan acak"] --> T["True random<br/>sumber fisik"]
> >     R --> P["PRNG<br/>deterministik dari seed"]
> >     P --> L["PRNG biasa: LCG<br/>untuk simulasi"]
> >     P --> C["CSPRNG: BBS, berbasis RSA<br/>untuk kriptografi"]
> > ```

> [!cornell] #### Summary
>
> Kriptografi memakai bilangan acak untuk kunci, IV, nonce, dan salt. Algoritma hanya menghasilkan **pseudo-random** yang deterministik terhadap **seed**. **LCG** $x_{n+1} = (ax_n + b) \bmod m$ cepat dan bagus untuk simulasi tetapi **dapat diprediksi**. Untuk kriptografi dibutuhkan **CSPRNG**, yang lolos uji statistik sekaligus tahan prediksi.

> [!ad-libitum]- Additional Information
>
> #### Memecahkan LCG
>
> Bila $m$ diketahui, tiga keluaran berurutan cukup: $a = (x_3 - x_2)(x_2 - x_1)^{-1} \bmod m$ (bila inversnya ada), lalu $b = x_2 - a x_1 \bmod m$.
>
> #### Sumber Acak di Sistem Operasi
>
> Gunakan `/dev/urandom`, `getrandom()`, atau modul `secrets` di Python. Modul `random` Python (Mersenne Twister) dan `Math.random()` **bukan** CSPRNG.
>
> #### Proyek Eksplorasi Mandiri
> 1. Implementasikan LCG contoh slide, lalu pulihkan $a$ dan $b$ dari keluarannya.
> 2. Cari parameter dengan $m = 16$ yang memenuhi Hull-Dobell dan buktikan periodenya 16.
>
> #### Bacaan Lanjutan
> - Knuth, *The Art of Computer Programming*, Vol. 2, Bab 3.
> - NIST SP 800-90A.
