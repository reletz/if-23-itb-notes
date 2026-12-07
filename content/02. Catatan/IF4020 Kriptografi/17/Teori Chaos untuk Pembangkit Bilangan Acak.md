---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4020 Kriptografi]]

> [!cornell] Teori Chaos untuk Pembangkit Bilangan Acak
>
> > ## Questions/Cues
> >
> > - Apa karakteristik utama sistem chaos?
> > - Bagaimana *logistic map* menghasilkan barisan acak?
> > - Bagaimana mengubah nilai riil chaos menjadi bilangan bulat?
> > - Apa saja chaos map lain?
> >
> > ## Reference Points
> >
> > - IF4020 Kriptografi — Pembangkit Bilangan Acak (Slides 23-31)
>
> > ### Teori Chaos
> >
> > Teori chaos menggambarkan perilaku **sistem dinamis nirlanjar**. Salah satu cirinya: **peka terhadap nilai awal** (*sensitive dependence on initial condition*).
> >
> > ### Logistic Map
> >
> > $$x_{i+1} = r\,x_i(1 - x_i)$$
> >
> > dengan $r$ laju pertumbuhan ($0 \le r \le 4$) dan $0 \le x \le 1$. Slide menampilkan **diagram bifurkasi**: nilai jangka panjang $x$ berubah dari satu titik, bercabang dua, empat, hingga chaos ketika $r$ mendekati 4.
> >
> > Dengan $r = 4$ dan $x_0 = 0{,}456$: $x_1 = 0{,}992256$ dan $x_2 = 0{,}030736$, dan seterusnya. Slide menyatakan barisan logistic map **tidak punya periode**.
> >
> > ### Mengambil Bilangan Bulat
> >
> > Ambil $n$ digit signifikan dari tiap nilai. Untuk $n = 4$: $0{,}992256 \to 9922$ dan $0{,}030736 \to 3073$.
> >
> > ```c
> > r = 4.0;
> > for (i = 1; i <= n; i++) {
> >     x = r * x * (1 - x);
> >     printf("x = %lf ", x);
> > }
> > ```
> >
> > ### Kepekaan terhadap Nilai Awal
> >
> > Slide membandingkan $x_0 = 0{,}456$ dengan $x_0 = 0{,}456001$: perbedaan sepersejuta membuat barisan berikutnya **berbeda signifikan**. Sifat ini mirip *avalanche effect* dan membuat $x_0$ dapat berperan sebagai kunci.
> >
> > ```mermaid
> > flowchart LR
> >     A["x0 = 0.456"] --> I["iterasi logistic map"] --> S1["barisan A"]
> >     B["x0 = 0.456001"] --> J["iterasi logistic map"] --> S2["barisan B<br/>jauh berbeda"]
> > ```
> >
> > ### Chaos Map Lain
> >
> > | Map | Rumus |
> > |---|---|
> > | Hénon map | $x_n = 1 + b(x_{n-2} - x_{n-3}) + c\,x_{n-2}^2$ |
> > | Tent map | $x_i = \mu x_{i-1}$ bila $x_{i-1} < \tfrac12$, selain itu $\mu(1 - x_{i-1})$ |
> > | Arnold's cat map | $\begin{pmatrix} x_{i+1} \\ y_{i+1} \end{pmatrix} = \begin{pmatrix} 1 & b \\ c & bc+1 \end{pmatrix} \begin{pmatrix} x_i \\ y_i \end{pmatrix} \bmod N$ |
> >
> > Pada Arnold's cat map, $b$ dan $c$ bilangan bulat positif dan **determinan matriks harus 1**. Slide menunjukkan hasil lelarannya pada gambar: piksel diacak.

> [!cornell] #### Summary
>
> Sistem **chaos** sangat **peka terhadap nilai awal**. **Logistic map** $x_{i+1} = r x_i (1 - x_i)$ dengan $r = 4$ menghasilkan barisan tampak acak, yang dapat dijadikan integer dengan mengambil beberapa digit signifikan. Contoh map lain: **Hénon**, **tent**, dan **Arnold's cat map** (sering untuk mengacak piksel citra).

> [!ad-libitum]- Additional Information
>
> #### Batasan Presisi Berhingga
>
> Secara matematis barisan chaos tidak periodik, tetapi pada komputer jumlah nilai *floating-point* berhingga sehingga barisan **pasti akhirnya berulang**. Pembulatan juga membuat hasil iterasi jauh (misalnya $x_{100}$) bisa berbeda antar mesin atau urutan operasi, sehingga angka $x_{99}$ dan $x_{100}$ pada slide belum tentu sama saat dihitung ulang. Ini masalah bila pengirim dan penerima harus menghasilkan keystream identik.
>
> #### Arnold Cat Map Bersifat Periodik
>
> Karena determinannya 1, pemetaan ini bijektif; setelah sejumlah lelaran gambar kembali semula. Jadi ia pengacak posisi, bukan enkripsi nilai piksel.
>
> #### Proyek Eksplorasi Mandiri
> 1. Plot diagram bifurkasi logistic map dengan Python.
> 2. Terapkan cat map pada gambar persegi dan hitung periodenya.
>
> #### Bacaan Lanjutan
> - Alvarez dan Li (2006), *Some Basic Cryptographic Requirements for Chaos-Based Cryptosystems*.
