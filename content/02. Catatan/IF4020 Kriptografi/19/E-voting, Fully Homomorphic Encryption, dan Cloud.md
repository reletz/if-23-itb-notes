---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4020 Kriptografi]]

> [!cornell] E-voting, Fully Homomorphic Encryption, dan Cloud
>
> > ## Questions/Cues
> >
> > - Bagaimana Paillier dipakai untuk menghitung suara e-voting?
> > - Mengapa RSA tidak cocok untuk e-voting?
> > - Bagaimana perkembangan *fully homomorphic encryption* dan apa itu CKKS?
> > - Apa peran enkripsi homomorfik di cloud?
> >
> > ## Reference Points
> >
> > - IF4020 Kriptografi — Enkripsi Homomorfik (Slides 29-44)
>
> > ### E-voting dengan Paillier
> >
> > Misalkan tiga kandidat X, Y, Z dan pemilih V1, V2, V3. Tiap suara (0 atau 1 per kandidat) **dienkripsi dengan kunci publik panitia**; kunci privat hanya dipegang panitia. Total tiap kandidat diperoleh dengan **mengalikan cipherteks satu kolom**:
> >
> > $$C_X = C_{1X} C_{2X} C_{3X} \;\Rightarrow\; D(C_X) = M_{1X} + M_{2X} + M_{3X}$$
> >
> > ```mermaid
> > flowchart TD
> >     V1["Suara V1 terenkripsi"] --> P["Kalikan per kandidat"]
> >     V2["Suara V2 terenkripsi"] --> P
> >     V3["Suara V3 terenkripsi"] --> P
> >     P --> C["Total terenkripsi C_X, C_Y, C_Z"]
> >     C --> D["Panitia mendekripsi total"]
> > ```
> >
> > - **Kerahasiaan pemilih**: Paillier memakai $r$ acak sehingga angka 0 yang sama menghasilkan cipherteks berbeda; lawan tidak bisa menyimpulkan dua pemilih memilih sama.
> > - **Hasil sementara** juga tetap rahasia karena komputasi hanya pada cipherteks.
> > - **RSA tidak cocok** (Rivest): $c = m^e \bmod n$ deterministik, sehingga 0 dan 1 selalu menjadi cipherteks yang sama.
> >
> > ### Fully Homomorphic Encryption
> >
> > **FHE** bersifat aditif **dan** multiplikatif. RSA, ElGamal, dan Paillier bukan FHE.
> >
> > | Tahun | Perkembangan |
> > |---|---|
> > | 1978 | Rivest, Adleman, Dertouzous mengajukan tantangan FHE; tak terpecahkan 30 tahun |
> > | 2005 | Boneh, Goh, Nissim: mendukung banyak penjumlahan tetapi **hanya satu perkalian** |
> > | 2009 | **Gentry**: banyak penjumlahan dan perkalian, berbasis **lattice** (di luar bahasan) |
> > | 2017 | Cheon, Kim, Kim, Song: skema **CKKS** |
> >
> > **CKKS** (*approximate homomorphic encryption*) mendukung penjumlahan dan perkalian dengan prosedur **rescaling**: cipherteks dipotong ke modulus lebih kecil sehingga plainteks mendekati nilai aslinya (hasilnya **aproksimasi**).
> >
> > ### Cloud Cryptography
> >
> > Penerapan kriptografi untuk melindungi data, komunikasi, dan layanan cloud dengan tujuan **kerahasiaan, integritas, autentikasi, dan non-repudiation**. Diperlukan karena data berada di server penyedia dan diakses lewat internet. Contoh layanan: **cloud storage** (Google Drive, Dropbox) dan **platform komputasi** (AWS, GCP, Azure, Oracle Cloud).
> >
> > Agar cloud dapat mengolah data **tanpa pernah melihat isinya**, dipakai enkripsi homomorfik:
> >
> > | Penggunaan | Gambaran |
> > |---|---|
> > | Data processing | analisis, pencarian, statistik pada data terenkripsi |
> > | Healthcare | statistik medis; cloud tidak melihat nama, hasil tes, riwayat |
> > | Machine learning | *privacy-preserving ML*: latih dan prediksi tanpa membuka data |
> > | Secure voting | suara dijumlahkan terenkripsi, hanya hasil akhir didekripsi otoritas |
> > | Financial | risiko, analisis kredit, deteksi fraud tanpa membocorkan saldo |

> [!cornell] #### Summary
>
> Pada **e-voting**, sifat aditif **Paillier** menjumlahkan suara terenkripsi dengan mengalikan cipherteks, sementara keacakan $r$ menjaga kerahasiaan (RSA yang deterministik tidak cocok). **FHE** yang mendukung kedua operasi baru terwujud lewat **Gentry (2009)**, disusul **CKKS (2017)** untuk komputasi aproksimatif. Di **cloud**, enkripsi homomorfik memungkinkan komputasi atas data sensitif tanpa membukanya.

> [!ad-libitum]- Additional Information
>
> #### E-voting Nyata Butuh Lebih
>
> Penjumlahan terenkripsi tidak mencegah pemilih mengirim $E(1000)$. Diperlukan **zero-knowledge proof** bahwa suara bernilai 0 atau 1, otentikasi pemilih, serta **threshold decryption** agar satu panitia tidak bisa mendekripsi suara individual. Helios adalah contoh sistem yang menerapkan ini.
>
> #### Biaya FHE
>
> FHE masih jauh lebih lambat (sering ribuan kali atau lebih) daripada komputasi biasa karena *noise* pada cipherteks harus dikelola lewat **bootstrapping**. Pustaka: Microsoft SEAL, OpenFHE, TFHE-rs.
>
> #### Proyek Eksplorasi Mandiri
> 1. Simulasikan e-voting 3 kandidat dengan Paillier.
> 2. Coba CKKS dengan TenSEAL dan amati galat aproksimasinya.
>
> #### Bacaan Lanjutan
> - Gentry (2009), *A Fully Homomorphic Encryption Scheme* (disertasi Stanford).
> - `blog.openmined.org/ckks-explained-part-1-simple-encoding-and-decoding/`.
