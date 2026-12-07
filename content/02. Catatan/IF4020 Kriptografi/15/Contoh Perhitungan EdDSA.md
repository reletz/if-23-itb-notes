---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4020 Kriptografi]]

> [!cornell] Contoh Perhitungan EdDSA
>
> > ## Questions/Cues
> >
> > - Bagaimana hubungan kunci privat, kunci publik, tanda tangan, dan verifikasi pada grup kecil?
> > - Bagaimana menghitung $S$ dan memeriksa kedua sisi persamaan?
> > - Apa yang terjadi bila pesan diubah?
> > - Apa yang disederhanakan dibanding Ed25519 asli?
> >
> > ## Reference Points
> >
> > - IF4020 Kriptografi — EdDSA (Slides 15-27)
>
> > ### Penyederhanaan
> >
> > Contoh ini **pedagogis**: memakai grup abstrak berorde $L = 11$, bukan parameter Ed25519. Notasi $[k]B$ berarti $B$ dijumlahkan sebanyak $k$ kali, dan semua perhitungan skalar dilakukan **modulo $L$**.
> >
> > ### Kunci
> >
> > Kunci privat $s = 3$, kunci publik $A = [s]B = [3]B$.
> >
> > ### Membentuk Tanda Tangan
> >
> > - Nonce rahasia $r = \text{SHA-512}(\text{prefix} \parallel M) \bmod L$; misalkan $r = 4$, maka $R = [4]B$.
> > - Tantangan $e = \text{SHA-512}(R \parallel A \parallel M) \bmod L$; misalkan $e = 2$.
> > - $S = (r + es) \bmod L = (4 + 2 \cdot 3) \bmod 11 = 10$.
> >
> > Tanda tangan: $(R, S) = ([4]B, 10)$.
> >
> > ### Verifikasi
> >
> > Verifikator memiliki pesan, $(R, S)$, dan $A$, lalu menghitung ulang $e$ dan memeriksa $[S]B = R + [e]A$.
> >
> > | Sisi | Perhitungan | Hasil |
> > |---|---|---|
> > | Kiri | $[S]B$ | $[10]B$ |
> > | Kanan | $[4]B + [2]([3]B) = [4]B + [6]B$ | $[10]B$ |
> >
> > Kedua sisi sama, tanda tangan **lolos verifikasi**.
> >
> > ### Jika Pesan Berubah
> >
> > Misalkan perubahan pesan membuat tantangan menjadi $e' = 5$. Sisi kiri tetap $[10]B$. Sisi kanan: $[4]B + [5]([3]B) = [4]B + [15]B = [19]B = [8]B$ (mod 11). Karena $[10]B \neq [8]B$, **verifikasi gagal**.
> >
> > ```mermaid
> > flowchart TD
> >     A["Terima M, (R, S), A"] --> B["Hitung e dari R, A, M"]
> >     B --> C{"[S]B = R + [e]A ?"}
> >     C -->|"e = 2: [10]B = [10]B"| V["Valid"]
> >     C -->|"e = 5: [10]B vs [8]B"| X["Tidak valid"]
> > ```
> >
> > ### Yang Dipelajari
> >
> > Kunci publik diturunkan lewat perkalian skalar; tanda tangan memuat **titik** $R$ dan **skalar** $S$; verifikasi memeriksa persamaan grup; perubahan pesan mengubah tantangan sehingga umumnya gagal. Implementasi produksi harus mengikuti seluruh detail **RFC 8032**.

> [!cornell] #### Summary
>
> Pada grup berorde $L = 11$ dengan $s = 3$, $r = 4$, dan $e = 2$, diperoleh $S = 10$ dan tanda tangan $([4]B, 10)$. Verifikasi berhasil karena $[10]B = [4]B + [6]B$. Bila pesan berubah sehingga $e' = 5$, sisi kanan menjadi $[8]B \neq [10]B$ dan tanda tangan **ditolak**.

> [!ad-libitum]- Additional Information
>
> #### Kenapa "Umumnya" Gagal
>
> Pada grup berorde 11 hanya ada 11 kemungkinan $e$, jadi pesan lain bisa saja menghasilkan $e = 2$ lagi. Pada Ed25519, $L \approx 2^{252}$ sehingga peluang tersebut dapat diabaikan.
>
> #### Kebocoran Kunci dari Contoh Kecil
>
> Dari $S = r + es$, siapa pun yang mengetahui $r$ dapat menghitung $s = (S - r) e^{-1} \bmod L$. Dengan angka di atas: $(10 - 4) \cdot 2^{-1} = 6 \cdot 6 = 36 \equiv 3 \pmod{11}$. Karena itu $r$ harus rahasia dan berbeda untuk pesan berbeda.
>
> #### Proyek Eksplorasi Mandiri
> 1. Ulangi contoh dengan $s = 7$, $r = 5$, $e = 4$ dan verifikasi hasilnya.
> 2. Simulasikan dua tanda tangan dengan $r$ sama tetapi $e$ berbeda, lalu pulihkan $s$.
>
> #### Bacaan Lanjutan
> - RFC 8032, bagian *test vectors* untuk Ed25519.
