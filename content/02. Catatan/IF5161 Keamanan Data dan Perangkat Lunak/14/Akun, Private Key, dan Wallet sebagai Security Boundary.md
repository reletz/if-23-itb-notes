---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5161 Keamanan Data dan Perangkat Lunak]]

> [!cornell] Akun, Private Key, dan Wallet sebagai Security Boundary
>
> > ## Questions/Cues
> >
> > - Apa yang dibuktikan signature yang valid?
> > - Apa beda EOA dan contract account?
> > - Bagaimana lifecycle private key?
> > - Mengapa wallet adalah security boundary?
> > - Data apa yang harus terikat pada authorization?
> >
> > ## Reference Points
> >
> > - IF5161 — W13 DLT and dApp Security I (Pages 16-20)
>
> > ### Otorisasi Berbasis Key
> >
> > Otorisasi DLT bertumpu pada aksi yang dikendalikan key dan policy di sekitarnya: model account, generation/storage/backup/recovery key, UI wallet, single/multisig/threshold/smart account, delegasi dan session authority. **Signature valid membuktikan kendali key, bukan niat manusia yang sadar.**
> >
> > ### Account, Address, Identity
> >
> > - **EOA** (externally owned account) berotoritas dari private key.
> > - **Contract account** berperilaku sesuai kode dan state; **EIP-7702** memungkinkan delegasi kode untuk EOA.
> > - Address pseudonim tetapi **graf transaksi teramati**.
> > - Pengikatan identity off-chain butuh evidence dan governance tambahan.
> > - Bedakan **key control** dari **business entitlement**.
> >
> > Pseudonimitas bukan anonimitas; memiliki key bukan identitas organisasi.
> >
> > ### Lifecycle Private Key
> >
> > Generate dengan entropy tepercaya → simpan di boundary hardware/software yang tepat → otorisasi pemakaian lewat policy dan konfirmasi user → backup/distribusi recovery material aman → ganti key. Pada EOA dasar, **mengganti key berarti pindah ke address baru** dan migrasi aset serta permission; contract account bisa merotasi signer bila diimplementasikan; **mencabut role tidak mencabut key EOA**. Key non-exportable pun bisa mengotorisasi transaksi berbahaya bila jalur pemakaiannya terkompromi.
> >
> > ### Wallet sebagai Boundary
> >
> > Wallet menggabungkan kriptografi, policy, UI, konektivitas, dan recovery: menyusun dan menafsirkan transaksi, melindungi key, menampilkan destination/value/network/intent, terhubung ke dApp dan RPC, mengelola permission/approval/session, backup dan migrasi. **User menandatangani apa yang ditampilkan wallet**, bukan transaksi abstrak yang dimaksud developer.
> >
> > ### Signing dan Intent
> >
> > ```mermaid
> > flowchart LR
> >     I["Intent manusia"] --> D["Tampilan wallet"] --> S["Signature atas data ter-encode"] --> C["Eksekusi on-chain"]
> > ```
> >
> > - ikat request ke **chain, verifying contract, action, parameter**;
> > - **nonce** terpakai sekali (replay protection) dan cek expiry terpisah;
> > - destination dan calldata menentukan panggilan; proxy dan fallback ikut memengaruhi eksekusi;
> > - **EIP-712** memperbaiki structured signing tetapi **tidak sendiri memberi replay protection**;
> > - simulasi hanya estimasi; state saat inclusion bisa berbeda.
> >
> > Authorization harus mengikat **signer, domain, action, parameter, freshness**.

> [!cornell] #### Summary
>
> Signature membuktikan **kendali key**, bukan niat atau identitas. Private key punya lifecycle yang sulit dicabut pada EOA, dan **wallet** adalah boundary karena user menandatangani apa yang ia tampilkan. Otorisasi harus mengikat **signer, domain, aksi, parameter, dan freshness**.

> [!ad-libitum]- Additional Information
>
> #### Blind Signing
> Menandatangani hex yang tidak terbaca adalah akar banyak pencurian, termasuk insiden **Bybit 2025** di mana antarmuka menampilkan transaksi berbeda dari yang ditandatangani. Verifikasi di layar hardware wallet dan decode calldata secara independen.
>
> #### Proyek Eksplorasi Mandiri
> 1. Tulis domain separator EIP-712 dan coba replay signature di chain lain tanpa chainId.
> 2. Gunakan `cast 4byte-decode` untuk membaca calldata sebuah transaksi.
>
> #### Bacaan Lanjutan
> - EIP-712 dan EIP-7702
> - NIST SP 800-57 Part 1
