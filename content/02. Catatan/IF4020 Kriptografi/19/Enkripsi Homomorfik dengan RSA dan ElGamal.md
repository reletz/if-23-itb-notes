---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4020 Kriptografi]]

> [!cornell] Enkripsi Homomorfik dengan RSA dan ElGamal
>
> > ## Questions/Cues
> >
> > - Masalah apa yang diselesaikan enkripsi homomorfik?
> > - Apa beda homomorfik aditif dan multiplikatif, serta sebagian dan penuh?
> > - Mengapa RSA dan ElGamal bersifat multiplikatif?
> > - Bagaimana membuktikannya dan contoh angkanya?
> >
> > ## Reference Points
> >
> > - IF4020 Kriptografi — Enkripsi Homomorfik (Slides 3-14)
>
> > ### Masalah
> >
> > Bagaimana mengolah data yang tetap terenkripsi, misalnya saldo rekening? Cara konvensional: **dekripsi, ubah, enkripsi ulang**. Ini tidak aman bila plainteks hasil perubahan disadap (contoh: e-voting).
> >
> > ### Enkripsi Homomorfik
> >
> > **EH** melakukan komputasi pada cipherteks tanpa mendekripsinya, dan hasil dekripsinya sama dengan komputasi serupa pada plainteks. Fungsi $E$ homomorfik bila dari $E(x)$ dan $E(y)$ dapat diperoleh $E(x \circ y)$ tanpa mendekripsi (Rivest, 2002).
> >
> > - **Aditif**: $E(x + y) = E(x) \otimes E(y)$.
> > - **Multiplikatif**: $E(x \times y) = E(x) \otimes E(y)$.
> >
> > Operasi $\otimes$ pada cipherteks bergantung pada cipher.
> >
> > | Jenis | Operasi yang didukung |
> > |---|---|
> > | **Partially homomorphic (PHE)** | hanya penjumlahan **atau** hanya perkalian: RSA, ElGamal, Paillier |
> > | **Fully homomorphic (FHE)** | penjumlahan **dan** perkalian |
> >
> > ```mermaid
> > flowchart LR
> >     M1["m1"] --> C1["c1 = E(m1)"]
> >     M2["m2"] --> C2["c2 = E(m2)"]
> >     C1 --> OP["operasi pada cipherteks"]
> >     C2 --> OP
> >     OP --> D["dekripsi"] --> R["hasil operasi pada m1, m2"]
> > ```
> >
> > ### RSA: Multiplikatif
> >
> > Dengan $c = m^e \bmod n$ ([[Algoritma RSA]]):
> >
> > $$E(m_1) \cdot E(m_2) = (m_1^e)(m_2^e) = (m_1 m_2)^e = E(m_1 m_2) \pmod n$$
> >
> > Bukti dekripsi: $(c_1 c_2)^d = (m_1 m_2)^{ed} = (m_1 m_2)^{k\phi(n)+1} \equiv m_1 m_2 \pmod n$, karena $a^{k\phi(n)} \equiv 1$.
> >
> > **Contoh**: $n = 3337$, $e = 79$, $d = 1019$, $m_1 = 2671$, $m_2 = 1800$.
> >
> > - $c_1 = 2081$, $c_2 = 338$, $c_1 c_2 = 703378$.
> > - $D(c_1 c_2) = 703378^{1019} \bmod 3337 = 2520 = (2671 \cdot 1800) \bmod 3337$.
> > - Juga $E(2520) = 2608 = (2081 \cdot 338) \bmod 3337$.
> >
> > ### ElGamal: Multiplikatif
> >
> > Enkripsi $(a, b) = (g^k, y^k m) \bmod p$, dekripsi $m = b / a^x \bmod p$ ([[Algoritma ElGamal]]). Perkalian dilakukan per komponen:
> >
> > $$(a_1 a_2,\; b_1 b_2) = \big(g^{k_1+k_2},\; y^{k_1+k_2} m_1 m_2\big) \bmod p$$
> >
> > Ini adalah enkripsi sah dari $m_1 m_2$ dengan $k = k_1 + k_2$. Dekripsi:
> >
> > $$\frac{m_1 m_2\, y^{k_1+k_2}}{(g^{k_1+k_2})^x} = \frac{m_1 m_2\, (g^{k_1+k_2})^x}{(g^{k_1+k_2})^x} = m_1 m_2 \pmod p$$
> >
> > karena $y = g^x$.

> [!cornell] #### Summary
>
> **Enkripsi homomorfik** memungkinkan komputasi pada cipherteks tanpa dekripsi. **PHE** mendukung satu jenis operasi, **FHE** keduanya. **RSA** dan **ElGamal** bersifat **multiplikatif**: mengalikan cipherteks (pada ElGamal per komponen) setara dengan mengalikan plainteks, terbukti dari sifat pangkat. Contoh RSA: $D(2081 \cdot 338) = 2520$.

> [!ad-libitum]- Additional Information
>
> #### Pedang Bermata Dua: Malleability
>
> Sifat homomorfik berarti penyerang dapat mengubah cipherteks secara bermakna, misalnya mengalikan dengan $E(2)$ untuk menggandakan nilai. Karena itu RSA nyata memakai padding **OAEP**, yang sengaja menghilangkan sifat ini.
>
> #### Rentang Hasil
>
> Hasil operasi selalu modulo $n$ atau $p$. Agar bermakna sebagai bilangan biasa, hasil sebenarnya harus lebih kecil dari modulus.
>
> #### Proyek Eksplorasi Mandiri
> 1. Verifikasi contoh RSA di Python dengan `pow(m, e, n)`.
> 2. Tunjukkan perkalian homomorfik ElGamal dengan $p$ kecil.
>
> #### Bacaan Lanjutan
> - Rivest, Adleman, Dertouzous (1978), *On Data Banks and Privacy Homomorphisms*.
