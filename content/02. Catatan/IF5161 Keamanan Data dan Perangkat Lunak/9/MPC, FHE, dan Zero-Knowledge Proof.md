---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5161 Keamanan Data dan Perangkat Lunak]]

> [!cornell] MPC, FHE, dan Zero-Knowledge Proof
>
> > ## Questions/Cues
> >
> > - Bagaimana MPC menghitung tanpa membuka input?
> > - Apa kelebihan dan biaya FHE?
> > - Apa yang dibuktikan zero-knowledge proof?
> > - Apa dasar trust dan residual risk tiap PET?
> > - Apa konsekuensi mengomposisikan PET?
> >
> > ## Reference Points
> >
> > - IF5161 — W08 Confidential Computing Part 1 (Pages 32-36)
>
> > ### Secure Multiparty Computation
> >
> > **MPC** memungkinkan beberapa pihak menghitung fungsi bersama tanpa mengungkap input privat masing-masing selain dari output yang disepakati.
> >
> > - trust tersebar di antara participant;
> > - keamanan bergantung pada **adversary model** dan **corruption threshold**;
> > - komunikasi sering menjadi bottleneck;
> > - komposisi protokol dan kebocoran output tetap harus diperhatikan.
> >
> > ### Fully Homomorphic Encryption
> >
> > **FHE** mendukung komputasi **di atas data terenkripsi** tanpa memberi evaluator secret key: *encrypt → evaluate ciphertext → decrypt result*.
> >
> > - pemisahan kuat antara data owner dan compute provider;
> > - biaya komputasi dan memory tinggi;
> > - pemilihan parameter dan desain circuit memengaruhi keamanan dan kelayakan;
> > - access pattern, metadata, dan output akhir masih bisa bocor.
> >
> > ### Zero-Knowledge Proof
> >
> > **ZKP** meyakinkan verifier bahwa sebuah pernyataan benar tanpa mengungkap **witness** rahasianya. Contoh: verifikasi usia/eligibility tanpa membuka credential penuh, bukti komputasi mengikuti aturan, bukti kepemilikan secret, dan audit publik dengan pengungkapan terbatas.
> >
> > ### Perbandingan PET
> >
> > | Teknik | Tujuan | Dasar trust | Biaya utama | Residual risk |
> > |---|---|---|---|---|
> > | **TEE** | data in use | hardware, firmware, attestation | integrasi platform | side channel, cacat TCB |
> > | **DP** | batasi kebocoran individu di output | mekanisme dan accounting benar | utility turun | parameter buruk, auxiliary data |
> > | **FL** | data training tetap lokal | participant dan aggregation protocol | koordinasi, heterogenitas | update leakage, poisoning |
> > | **MPC** | komputasi bersama antar pihak | protokol dan threshold | komunikasi | collusion, output leakage |
> > | **FHE** | hitung di ciphertext | asumsi kriptografi dan parameter | komputasi, memory | metadata, output leakage |
> > | **ZKP** | buktikan klaim tanpa witness | proof system sound, circuit benar | pembuatan proof | cacat circuit atau setup |
> >
> > ### Komposisi PET
> >
> > ```mermaid
> > flowchart LR
> >     F["Federated learning<br/>data tetap lokal"] --> S["Secure aggregation<br/>(mis. TEE aggregator)"]
> >     S --> D["Differential privacy<br/>kebocoran dibatasi"]
> > ```
> >
> > Komposisi menutup beberapa boundary sekaligus, tetapi menambah kompleksitas implementasi, dependency baru, dan **asumsi tambahan** yang harus dilacak dalam assurance case.

> [!cornell] #### Summary
>
> **MPC** membagi trust antar pihak dengan biaya komunikasi, **FHE** menghitung di ciphertext dengan biaya komputasi besar, dan **ZKP** membuktikan pernyataan tanpa membuka witness. Tiap PET punya dasar trust dan residual risk sendiri, dan komposisi menambah asumsi yang harus dipertanggungjawabkan.

> [!ad-libitum]- Additional Information
>
> #### Secret Sharing Sederhana
> Pada *additive secret sharing*, angka x dipecah menjadi x = a + b + c (mod p). Setiap pihak bisa menjumlahkan share-nya tanpa mengetahui x, dan hanya gabungan semua share yang membuka hasil. Ini blok dasar MPC.
>
> #### Proyek Eksplorasi Mandiri
> 1. Implementasikan penjumlahan rata-rata gaji tiga pihak dengan additive secret sharing.
> 2. Coba Microsoft SEAL atau OpenFHE dan ukur waktu perkalian terenkripsi dibanding plaintext.
>
> #### Bacaan Lanjutan
> - NIST Privacy-Enhancing Cryptography Project (MPC, FHE, PSI, ZKP)
> - Goldwasser, Micali & Rackoff, *The Knowledge Complexity of Interactive Proof Systems*
