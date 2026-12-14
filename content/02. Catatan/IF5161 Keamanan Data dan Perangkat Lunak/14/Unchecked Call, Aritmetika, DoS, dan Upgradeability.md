---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5161 Keamanan Data dan Perangkat Lunak]]

> [!cornell] Unchecked Call, Aritmetika, DoS, dan Upgradeability
>
> > ## Questions/Cues
> >
> > - Mengapa external call dan token tidak boleh diasumsikan?
> > - Bagaimana precision menimbulkan accounting drift?
> > - Apa itu liveness dan bagaimana DoS terjadi?
> > - Bagaimana proxy mengubah klaim contract?
> > - Bagaimana upgrade dan emergency control yang aman?
> >
> > ## Reference Points
> >
> > - IF5161 — W14 DLT and dApp Security II (Pages 13-17)
>
> > ### Unchecked Call dan Kejutan Token
> >
> > Sukses panggilan eksternal dan perilaku token **tidak boleh diasumsikan**: low-level `call` mengembalikan boolean yang harus dicek; sebagian token tidak mengembalikan nilai, memotong fee saat transfer, **rebasing**, atau punya callback. Gunakan **SafeERC20**, ukur selisih saldo aktual, dan allowlist token.
> >
> > ### Aritmetika, Precision, Accounting Drift
> >
> > Integer bound yang aman (Solidity ≥0.8 revert pada overflow) **tidak menghapus error aritmetika ekonomi**: urutan bagi sebelum kali, arah pembulatan yang menguntungkan attacker, perbedaan desimal token, dan **share inflation** pada vault kosong. Bulatkan selalu menguntungkan protokol dan uji nilai ekstrem.
> >
> > ### DoS dan Liveness
> >
> > Protokol aman harus menentukan **progres apa yang wajib** dan di bawah asumsi resource apa. Penyebab DoS: loop tak terbatas melebihi gas limit, satu penerima yang selalu revert memblokir semua, griefing dengan banyak entri. Solusinya pull over push, batch, dan batas ukuran.
> >
> > ### Upgradeability Mengubah Klaim
> >
> > ```mermaid
> > flowchart LR
> >     U["User"] --> P["Proxy<br/>(state persisten)"]
> >     P -->|"delegatecall"| I["Implementation v1<br/>(logika)"]
> >     Adm["Upgrade authority"] -->|"ganti"| P
> >     P -.-> I2["Implementation v2"]
> > ```
> >
> > **Proxy** memisahkan state dari logika yang bisa diganti, sehingga klaim "kode tidak berubah" tidak berlaku. Risiko: **storage layout collision**, initializer belum dipanggil atau bisa dipanggil ulang, dan authority upgrade yang lemah. Pengguna mempercayai **siapa yang bisa upgrade**.
> >
> > ### Upgrade dan Emergency Control
> >
> > - upgrade lewat **multisig + timelock**, dengan review diff dan cek storage layout;
> > - simulasi/fork test sebelum eksekusi;
> > - **pause** berscope sempit dan terpisah dari upgrade;
> > - definisikan siapa mengaktifkan, siapa membuka, dan kapan kedaluwarsa.
> >
> > **Recovery power harus dibatasi karena ia juga attack power.**

> [!cornell] #### Summary
>
> Jangan asumsikan panggilan eksternal atau token berperilaku standar; aritmetika aman dari overflow belum tentu aman secara ekonomi; DoS menyerang **liveness**. **Upgradeable proxy** memindahkan trust ke otoritas upgrade, sehingga perlu multisig, timelock, dan emergency control yang terbatas.

> [!ad-libitum]- Additional Information
>
> #### Standar Proxy
> **EIP-1967** menetapkan slot storage khusus untuk alamat implementation. Pola **UUPS** dan **Transparent Proxy** berbeda pada letak logika upgrade.
>
> #### Proyek Eksplorasi Mandiri
> 1. Reproduksi storage collision antara dua versi implementation.
> 2. Jalankan `forge inspect storage-layout` dan OpenZeppelin Upgrades plugin.
>
> #### Bacaan Lanjutan
> - SWC Registry
> - OpenZeppelin, *Proxy Upgrade Pattern*
