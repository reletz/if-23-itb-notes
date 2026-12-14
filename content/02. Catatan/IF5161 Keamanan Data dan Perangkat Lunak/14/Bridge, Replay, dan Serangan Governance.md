---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5161 Keamanan Data dan Perangkat Lunak]]

> [!cornell] Bridge, Replay, dan Serangan Governance
>
> > ## Questions/Cues
> >
> > - Apa yang harus dibuktikan bridge?
> > - Apa akibat verifikasi bridge gagal?
> > - Bagaimana mencegah replay lintas chain?
> > - Apa yang terjadi pada kasus Nomad?
> > - Bagaimana governance menjadi jalur serangan?
> >
> > ## Reference Points
> >
> > - IF5161 — W14 DLT and dApp Security II (Pages 28-33)
>
> > ### Klaim Bridge
> >
> > Bridge harus memutuskan **kapan event di source chain cukup** untuk memicu aksi di destination: finality sumber, bukti/attestation yang valid, dan kesesuaian aksi. Bila **pesan palsu diterima**, destination bisa membuat aset tanpa jaminan (*unbacked*) sehingga seluruh pemegang menanggung rugi.
> >
> > ```mermaid
> > flowchart LR
> >     S["Event source chain"] --> V{"Verifikasi<br/>bukti &amp; finality"}
> >     V -->|"valid"| M["Mint / release di tujuan"]
> >     V -->|"palsu lolos"| X["Aset unbacked"]
> > ```
> >
> > ### Replay, Domain Separation, Message Lifecycle
> >
> > Pesan valid hanya boleh **berlaku sekali** dan untuk **chain, contract, dan tujuan** yang dimaksud. Ikat source chain ID, destination chain ID, contract, nonce/message ID, dan tandai pesan yang sudah diproses; tangani pending, executed, failed, expired.
> >
> > ### Kasus Nomad
> >
> > Sebuah **upgrade menginisialisasi trusted root** sedemikian rupa sehingga pesan yang belum pernah dibuktikan (nilai default) dianggap valid. Akibatnya siapa pun bisa menyalin transaksi eksploit dan mengganti alamat tujuan. **Satu inisialisasi salah meruntuhkan seluruh verifier.** Pelajaran: invariant "pesan tak dikenal harus ditolak" wajib diuji setelah setiap upgrade.
> >
> > ### Frontend, RPC, dan Signing Interface
> >
> > User mengotorisasi lewat komponen yang bisa **salah menampilkan** transaksi: frontend dikompromi, RPC palsu, wallet UI yang menyembunyikan detail. Kontrol on-chain tidak membantu bila user sendiri menandatangani aksi berbahaya; butuh tampilan independen dan simulasi.
> >
> > ### Governance Attack dan Malicious Upgrade
> >
> > Governance adalah **control plane yang bisa dieksekusi** atas aturan dan aset protokol. Serangan: akumulasi/pinjam voting power (termasuk flash loan), proposal menyamar, apatisme quorum, key admin dicuri. Kontrol: **snapshot voting** sebelum proposal, **timelock**, quorum dan batas parameter, review calldata proposal, dan hak veto darurat yang dibatasi.

> [!cornell] #### Summary
>
> Bridge adalah titik paling rawan karena mempercayai event domain lain; wajib **domain separation, sekali pakai, dan penolakan pesan tak dikenal** (pelajaran **Nomad**). Antarmuka penandatanganan dan **governance** juga jalur serangan yang butuh timelock, snapshot, dan verifikasi independen.

> [!ad-libitum]- Additional Information
>
> #### Kasus Lain
> **Ronin (2022)**: threshold validator dikompromi. **Wormhole (2022)**: verifikasi signature dapat dilewati. **Beanstalk (2022)**: flash loan voting untuk meloloskan proposal jahat.
>
> #### Proyek Eksplorasi Mandiri
> 1. Implementasikan penerima pesan lintas chain dengan mapping `processed` dan uji replay.
> 2. Rancang parameter governance yang tahan flash-loan voting.
>
> #### Bacaan Lanjutan
> - ethereum.org, *Bridges*
> - Post-mortem Nomad (2022)
