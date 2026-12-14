---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5161 Keamanan Data dan Perangkat Lunak]]

> [!cornell] Differential Privacy dan Federated Learning
>
> > ## Questions/Cues
> >
> > - Jalur kebocoran apa yang ditutup tiap PET?
> > - Apa yang dijamin differential privacy?
> > - Bahaya apa pada implementasi DP?
> > - Mengapa federated learning belum tentu privat?
> > - Apa beda perlindungan TEE dan DP?
> >
> > ## Reference Points
> >
> > - IF5161 — W08 Confidential Computing Part 1 (Pages 27-31); Part 2 (Page 9)
>
> > ### PET Menutup Jalur Kebocoran Berbeda
> >
> > **Privacy-Enhancing Technologies (PET)** mencakup TEE (eksekusi), differential privacy (statistik yang dirilis), federated learning (data training tetap lokal), MPC (antar pihak), FHE (di atas ciphertext), dan ZKP (pembuktian tanpa pengungkapan). **Tidak ada satu PET** yang menyelesaikan confidentiality, integrity, privacy, correctness, dan availability sekaligus.
> >
> > ### Differential Privacy
> >
> > **Differential privacy (DP)** membatasi seberapa besar distribusi output bisa berubah ketika record satu orang ditambah atau dihapus. Mekanismenya menambahkan **noise** terukur.
> >
> > - melindungi statistik yang dirilis atau model update;
> > - privacy loss terukur lewat parameter (**privacy budget**, ε);
> > - butuh **accounting** cermat pada rilis berulang;
> > - menukar utility analitik dengan jaminan privasi lebih kuat.
> >
> > ### Hazard Implementasi DP
> >
> > - klaim DP tanpa **adjacency definition** yang terdokumentasi;
> > - privacy budget mengabaikan rilis berulang atau berkorelasi;
> > - clipping bound membocorkan domain knowledge atau menurunkan utility;
> > - preprocessing memakai data sensitif di luar mekanisme DP;
> > - subgroup kecil tetap teridentifikasi lewat auxiliary information;
> > - hanya melaporkan accuracy tanpa privacy parameter.
> >
> > **Evidence yang perlu diminta**: threat model, adjacency definition, mekanisme, privacy parameter, metode accounting, evaluasi utility, dan test implementasi.
> >
> > ### Federated Learning
> >
> > ```mermaid
> > flowchart LR
> >     A["Hospital A<br/>training lokal"] -->|"update"| G["Aggregator"]
> >     B["Hospital B<br/>training lokal"] -->|"update"| G
> >     C["Hospital C<br/>training lokal"] -->|"update"| G
> >     G --> M["Global model"]
> > ```
> >
> > Data mentah tetap lokal, **tetapi update model bisa membocorkan informasi** dan participant bisa meracuni training. Secure aggregation, clipping, DP, dan autentikasi participant masing-masing menangani risiko yang berbeda.
> >
> > ### TEE vs DP
> >
> > Skenario: analyst boleh belajar statistik populasi, tetapi tidak boleh menyimpulkan apakah pasien tertentu ikut berkontribusi. **TEE** melindungi kode dan data **selama eksekusi** dari adversary level host; **DP** membatasi kebocoran **lewat output**. TEE menjaga execution boundary, DP membatasi output channel.

> [!cornell] #### Summary
>
> **Differential privacy** membatasi pengaruh satu record terhadap output dengan noise dan privacy budget, tetapi mudah salah tanpa adjacency definition dan accounting. **Federated learning** menjaga data mentah tetap lokal namun update masih bisa bocor atau diracuni. **TEE** melindungi eksekusi, **DP** melindungi output; keduanya saling melengkapi.

> [!ad-libitum]- Additional Information
>
> #### Laplace Mechanism
> Untuk query numerik, tambahkan noise Laplace dengan skala sensitivity/ε. ε kecil berarti noise besar dan privasi lebih kuat. Contoh: count query punya sensitivity 1.
>
> #### Proyek Eksplorasi Mandiri
> 1. Pakai OpenDP atau Google DP library untuk count query, plot error terhadap ε.
> 2. Jalankan federated averaging sederhana dengan Flower dan amati pengaruh satu client beracun.
>
> #### Bacaan Lanjutan
> - Dwork & Roth, *The Algorithmic Foundations of Differential Privacy*
> - NIST SP 800-226, *Guidelines for Evaluating Differential Privacy Guarantees*
