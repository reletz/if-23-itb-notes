---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5101 Manajemen Data]]

> [!cornell] Enkripsi, Obfuscation, dan Data Masking
>
> > ## Questions/Cues
> >
> > - Untuk apa **enkripsi**?
> > - Apa beda hash, **private-key**, dan **public-key**?
> > - Apa beda masking **persistent** dan **dynamic**?
> > - Apa saja **metode masking**?
> >
> > ## Reference Points
> >
> > - IF5101 — Data Security (Pages 22-23)
> > - DAMA-DMBOK 2nd Edition, 2017, Chapter 7
>
> > ### Enkripsi
> >
> > Menerjemahkan plaintext menjadi kode kompleks untuk **menyembunyikan** informasi, **memverifikasi keutuhan** transmisi, atau **memverifikasi identitas** pengirim.
> >
> > | Metode | Cara kerja | Algoritma |
> > | --- | --- | --- |
> > | **Hash** | Mengubah data menjadi representasi matematis | MD5, SHA |
> > | **Private-key (simetris)** | Satu kunci dimiliki pengirim dan penerima | DES, 3DES, AES, IDEA |
> > | **Public-key (asimetris)** | Pengirim memakai **public key** yang tersedia bebas, penerima membuka dengan **private key** | RSA, Diffie-Hellman key agreement, PGP |
> >
> > ```mermaid
> > flowchart LR
> >     P["Plaintext"] -- "public key penerima" --> C["Ciphertext"]
> >     C -- "private key penerima" --> D["Plaintext"]
> > ```
> >
> > ### Obfuscation dan Masking
> >
> > **Obfuscation** membuat data kabur; **masking** menghapus, mengacak, atau mengubah tampilannya **tanpa kehilangan makna** dan relasinya dengan dataset lain.
> >
> > - **Persistent masking**: mengubah data **permanen dan tak dapat dibalik**, tetapi hasilnya tetap layak untuk menguji proses, aplikasi, dan laporan.
> > - **Dynamic masking**: mengubah **tampilan** ke pengguna atau sistem **tanpa mengubah data asli**.
> >
> > | Metode | Contoh |
> > | --- | --- |
> > | **Substitution** | Nama asli diganti dari daftar nama fiktif |
> > | **Shuffling** | Nilai ditukar antar baris |
> > | **Temporal variance** | Tanggal digeser acak dalam rentang |
> > | **Value variance** | Angka diubah sekian persen |
> > | **Nulling / deleting** | Nilai dikosongkan |
> > | **Randomization** | Karakter diganti acak |
> > | **Encryption** | Nilai dienkripsi |
> > | **Expression masking** | Nilai diganti hasil ekspresi |
> > | **Key masking** | Key dimasking secara konsisten agar relasi tetap utuh |

> [!cornell] #### Summary
>
> **Enkripsi** mencakup hash (MD5, SHA), **private-key** satu kunci (AES), dan **public-key** dua kunci (RSA). **Masking** menyamarkan data tanpa merusak makna dan relasi: **persistent** mengubah permanen, **dynamic** hanya mengubah tampilan.

> [!ad-libitum]- Additional Information
>
> #### Catatan Akurasi
>
> Hash bersifat **satu arah**, jadi bukan enkripsi dalam arti ketat. **MD5, SHA-1, DES, dan 3DES sudah tidak aman**. Untuk menyimpan password gunakan **Argon2, scrypt, atau bcrypt** dengan salt. Diffie-Hellman adalah protokol kesepakatan kunci, bukan algoritma enkripsi. Kaitan mata kuliah: [[IF4020 Kriptografi]].
>
> #### Dynamic Masking di Praktik
>
> SQL Server dan Snowflake menyediakan *masking policy* bawaan; di PostgreSQL bisa lewat view atau ekstensi `anon`.
>
> #### Proyek Eksplorasi Mandiri
>
> 1. Buat script Python yang melakukan key masking konsisten dengan HMAC pada dua tabel berelasi.
>
> #### Bacaan Lanjutan
>
> - OWASP Password Storage Cheat Sheet.
