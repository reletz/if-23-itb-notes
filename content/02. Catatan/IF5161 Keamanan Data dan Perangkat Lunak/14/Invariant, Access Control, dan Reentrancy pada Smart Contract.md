---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5161 Keamanan Data dan Perangkat Lunak]]

> [!cornell] Invariant, Access Control, dan Reentrancy pada Smart Contract
>
> > ## Questions/Cues
> >
> > - Mengapa eksekusi benar bisa berakibat bencana?
> > - Apa itu invariant dan mengapa dimulai dari situ?
> > - Bagaimana threat model smart contract?
> > - Mengapa access control adalah desain otoritas?
> > - Bagaimana reentrancy terjadi dan diputus?
> >
> > ## Reference Points
> >
> > - IF5161 — W14 DLT and dApp Security II (Pages 2-12)
>
> > ### Kasus Pembuka: Euler V1 (Maret 2023)
> >
> > Kode yang ter-deploy berjalan sebagaimana ditulis, tetapi fungsi donasi dan logika likuidasi berinteraksi sehingga pemeriksaan kesehatan posisi terlewati dan dana terkuras. **Eksekusi benar, hasil bencana.** Karena itu mulai dari **apa yang harus selalu benar**, bukan dari daftar nama bug.
> >
> > ### Threat Model Executable Value
> >
> > Smart contract menggabungkan eksekusi yang **publik**, state persisten, penyerang **adaptif**, dan value yang bisa dipindahkan langsung. Penyerang bisa membaca kode, menyusun urutan panggilan, memakai flash loan, dan mengatur ordering.
> >
> > ### Dari Requirement ke Invariant
> >
> > **Invariant** mengubah janji informal menjadi properti yang bisa direview dan diuji, misalnya: total saham vault selalu didukung aset; posisi tidak boleh insolven setelah aksi user; hanya role tertentu yang bisa mint. Contract adalah **state machine**: kumpulan transisi yang diizinkan atas state persisten, dan setiap transisi harus mempertahankan invariant.
> >
> > ```mermaid
> > stateDiagram-v2
> >     [*] --> Aktif
> >     Aktif --> Paused: pause (guardian)
> >     Paused --> Aktif: unpause (governance)
> >     Aktif --> Aktif: deposit / withdraw (jaga invariant)
> > ```
> >
> > ### Access Control sebagai Desain Otoritas
> >
> > Pertanyaannya bukan hanya **siapa yang boleh memanggil**, tetapi **kapabilitas apa** yang diterima role: mint, pause, upgrade, ganti oracle, tarik dana. Pisahkan role, batasi scope, gunakan timelock/multisig untuk aksi berbahaya, dan hindari `tx.origin` untuk otorisasi.
> >
> > ### Reentrancy
> >
> > Pada withdrawal klasik, **external call** dilakukan sebelum saldo diperbarui, sehingga penerima memanggil balik (*reenter*) dan menarik berulang karena state masih lama.
> >
> > ```mermaid
> > sequenceDiagram
> >     participant A as Attacker
> >     participant V as Vault
> >     A->>V: withdraw()
> >     V->>A: kirim ether (saldo belum di-nol-kan)
> >     A->>V: withdraw() lagi
> >     V->>A: kirim ether lagi
> > ```
> >
> > ### Memutus Reentrancy
> >
> > - **Checks-Effects-Interactions**: validasi, ubah state, baru panggil eksternal;
> > - **reentrancy guard** (mutex), termasuk lintas fungsi;
> > - **pull payment**: penerima menarik sendiri;
> > - perhatikan **cross-function** dan **read-only reentrancy** yang membaca state antara.
> >
> > Tujuannya membuat **intermediate state yang tidak aman tidak bisa dijangkau atau tidak berbahaya**.

> [!cornell] #### Summary
>
> Keamanan contract dimulai dari **invariant**, bukan daftar bug, karena penyerang adaptif bisa merangkai fungsi yang sah. Access control adalah desain **kapabilitas** tiap role, dan **reentrancy** dicegah dengan Checks-Effects-Interactions, guard, dan menghindari state antara yang rentan.

> [!ad-libitum]- Additional Information
>
> #### The DAO (2016)
> Reentrancy pada The DAO menguras sekitar 3,6 juta ETH dan memicu hard fork Ethereum.
>
> #### Proyek Eksplorasi Mandiri
> 1. Selesaikan level *Reentrancy* di Ethernaut.
> 2. Tulis invariant test Foundry: `address(vault).balance >= totalDeposits`.
>
> #### Bacaan Lanjutan
> - ethereum.org, *Smart Contract Security*
> - OpenZeppelin `ReentrancyGuard` dan `AccessControl`
