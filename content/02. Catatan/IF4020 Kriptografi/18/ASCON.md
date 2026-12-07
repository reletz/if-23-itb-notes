---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4020 Kriptografi]]

> [!cornell] ASCON
>
> > ## Questions/Cues
> >
> > - Apa saja anggota keluarga ASCON dan struktur dasarnya?
> > - Bagaimana empat tahap ASCON-128 (initialization sampai finalization)?
> > - Apa beda permutasi $p^a$ dan $p^b$?
> > - Apa isi satu *round* permutasi ASCON?
> >
> > ## Reference Points
> >
> > - IF4020 Kriptografi — Kriptografi Bobot Ringan (Slides 31-47)
>
> > ### Keluarga ASCON
> >
> > ASCON-128 (AEAD), ASCON-128a (AEAD, *throughput* lebih tinggi), ASCON-80pq (AEAD, resistansi pasca-kuantum ringan), serta ASCON-HASH dan ASCON-XOF. Dirancang kelompok peneliti Austria-Swiss dan menjadi standar NIST LWC pada 2023.
> >
> > ### Struktur
> >
> > ASCON memakai **konstruksi sponge** seperti SHA-3 ([[SHA-3 Keccak dan Konstruksi Spons]]) tetapi lebih kecil dan fokus pada AEAD. **State 320 bit** dibagi menjadi lima word 64 bit $x_0 \ldots x_4$. State terdiri dari bagian **rate** $S_r$ ($r$ bit) dan **capacity** $S_c$ ($c$ bit). Pada ASCON-128, $r = 64$ dan $c = 256$. Masukan: kunci $K$, nonce $N$ 128 bit, AD $A$, plainteks $P$; keluaran: $C$ (sepanjang $P$) dan **tag 128 bit**.
> >
> > ```mermaid
> > flowchart LR
> >     I["Initialization<br/>IV, K, N lalu p^a"] --> AD["Associated data<br/>XOR ke rate, p^b"]
> >     AD --> PT["Plaintext<br/>XOR ke rate, keluarkan C, p^b"]
> >     PT --> F["Finalization<br/>XOR K, p^a"]
> >     F --> T["Tag 128 bit"]
> > ```
> >
> > ### 1. Initialization
> >
> > $S \leftarrow \text{IV} \parallel K \parallel N$, dengan IV menyandikan $k, r, a, b$ (untuk ASCON-128: `80400c0600000000`). Lalu
> >
> > $$S \leftarrow p^a(S) \oplus (0^{320-k} \parallel K)$$
> >
> > ### 2. Associated Data
> >
> > Bila $|A| > 0$, tambahkan bit `1` dan `0` secukupnya, pecah menjadi blok $r$ bit, lalu untuk tiap blok $S \leftarrow p^b((S_r \oplus A_i) \parallel S_c)$. Setelahnya (juga bila $A$ kosong) lakukan **pemisahan domain**: $S \leftarrow S \oplus (0^{319} \parallel 1)$.
> >
> > ### 3. Enkripsi Plainteks
> >
> > Plainteks di-*padding* `10*` lalu dipecah menjadi $P_1 \ldots P_t$. Untuk tiap blok: $C_i = S_r \oplus P_i$, state menjadi $C_i \parallel S_c$, dan (kecuali blok terakhir) diterapkan $p^b$. Blok terakhir **dipotong** sehingga $|C| = |P|$.
> >
> > **Dekripsi**: $P_i = S_r \oplus C_i$, lalu $S_r$ **diganti** dengan $C_i$ sebelum $p^b$. Blok terakhir diperlakukan khusus karena terpotong.
> >
> > ### 4. Finalization
> >
> > $$S \leftarrow p^a\big(S \oplus (0^r \parallel K \parallel 0^{c-k})\big), \qquad T = \lceil S \rceil^{128} \oplus \lceil K \rceil^{128}$$
> >
> > ($\lceil \cdot \rceil^{128}$ = 128 bit terakhir.) Dekripsi hanya mengembalikan plainteks bila tag hitungan **sama** dengan tag diterima; jika tidak, keluarannya $\bot$.
> >
> > ### Permutasi
> >
> > $p^a$ = **12 round** (initialization dan finalization); $p^b$ = **6 round** (AD dan plainteks) pada ASCON-128. Slide lain menyebut jumlah round "hingga 16"; yang dipakai ASCON-128 adalah 12 dan 6. Tiap round adalah **SPN** dengan tiga langkah:
> >
> > 1. **Konstanta round**: $x_2 \leftarrow x_2 \oplus c_r$ (misalnya $c_0 = $ `0xf0` pada $p^{12}$, turun hingga `0x4b`; $p^6$ memakai enam konstanta terakhir).
> > 2. **Substitusi**: 64 S-box **5 bit** paralel, satu per irisan bit dari $x_0 \ldots x_4$ (umumnya diimplementasikan *bitsliced*).
> > 3. **Difusi linear**: tiap word di-XOR dengan dua rotasi dirinya.
> >
> > | Word | $\Sigma_i(x_i)$ |
> > |---|---|
> > | $x_0$ | $x_0 \oplus (x_0 \ggg 19) \oplus (x_0 \ggg 28)$ |
> > | $x_1$ | $x_1 \oplus (x_1 \ggg 61) \oplus (x_1 \ggg 39)$ |
> > | $x_2$ | $x_2 \oplus (x_2 \ggg 1) \oplus (x_2 \ggg 6)$ |
> > | $x_3$ | $x_3 \oplus (x_3 \ggg 10) \oplus (x_3 \ggg 17)$ |
> > | $x_4$ | $x_4 \oplus (x_4 \ggg 7) \oplus (x_4 \ggg 41)$ |

> [!cornell] #### Summary
>
> **ASCON** adalah AEAD dan hash berbasis **sponge** dengan state **320 bit** (lima word 64 bit). ASCON-128 ($r = 64$) bekerja dalam empat tahap: **initialization**, **associated data**, **plaintext**, dan **finalization** yang menghasilkan tag 128 bit. Permutasinya $p^{12}$ di awal dan akhir serta $p^6$ di tengah, masing-masing round berisi **konstanta, S-box 5 bit, dan difusi rotasi-XOR**.

> [!ad-libitum]- Additional Information
>
> #### Mengapa Cocok untuk Hardware Kecil
>
> Hanya memakai XOR, AND, NOT, dan rotasi; tanpa tabel besar sehingga tahan *cache-timing attack* dan mudah di-*masking* terhadap analisis daya.
>
> #### Versi Standar
>
> NIST SP 800-232 (2025) menstandarkan **Ascon-AEAD128**, yang diturunkan dari ASCON-128a ($r = 128$, $p^{12}$ dan $p^8$) dengan penyesuaian IV dan urutan byte. Angka pada slide mengacu pada **Ascon v1.2**.
>
> #### Proyek Eksplorasi Mandiri
> 1. Implementasikan satu round permutasi ASCON dan amati penyebaran satu bit masukan setelah 1, 3, dan 6 round.
>
> #### Bacaan Lanjutan
> - Dobraunig dkk. (2021), *Ascon v1.2: Lightweight Authenticated Encryption and Hashing*, Journal of Cryptology.
