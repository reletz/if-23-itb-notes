---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5161 Keamanan Data dan Perangkat Lunak]]

> [!cornell] Multisig, Smart Account, Custody, dan Identitas Terdesentralisasi
>
> > ## Questions/Cues
> >
> > - Kapan threshold signature benar-benar aman?
> > - Policy apa yang bisa diterapkan smart account?
> > - Apa beda self-custody dan custodial?
> > - Bagaimana peran issuer, holder, verifier pada DID dan VC?
> > - Mengapa privasi identitas tetap bocor lewat korelasi?
> >
> > ## Reference Points
> >
> > - IF5161 — W13 DLT and dApp Security I (Pages 21-25)
>
> > ### Multisignature dan Threshold
> >
> > **m-of-n** mengurangi risiko kompromi satu key, tetapi: **independensi signer** menentukan toleransi nyata, peran dan konteks menentukan kualitas review, key hilang bisa memblokir aksi mendesak, **kolusi** bisa memenuhi threshold, dan perubahan keanggotaan butuh governance kuat. Threshold hanya sekuat independensi signer dan kualitas approval.
> >
> > ### Smart Account
> >
> > Policy yang bisa diprogram: approval berbasis role/nilai, **daily limit** dan destination allowlist, **session key** berscope dan berkedaluwarsa, social/guardian recovery, batched operation dan sponsor/relayer, logika upgrade dan fallback. Programmability **memindahkan risiko** dari semantik key tetap ke kode account dan governance.
> >
> > ### Model Custody
> >
> > | Model | Kelebihan | Konsekuensi |
> > |---|---|---|
> > | **Self-custody** | tanpa kustodian | risiko kehilangan key di user |
> > | **Custodial** | recovery lebih baik | otoritas dan kewajiban terkonsentrasi |
> > | **Hybrid / MPC** | kapabilitas signing terdistribusi | koordinasi lebih kompleks |
> > | **Institutional** | policy, audit, segregation, IR | operasional berat |
> >
> > Custody adalah **arsitektur otoritas**, bukan sekadar pilihan penyimpanan. Klaim aplikasi harus menyebut siapa yang bisa freeze, recover, atau override.
> >
> > ### DID dan Verifiable Credential
> >
> > ```mermaid
> > flowchart LR
> >     I["Issuer<br/>menegaskan claim"] -->|"credential"| H["Holder<br/>menyimpan &amp; membuat presentation"]
> >     H -->|"presentation"| V["Verifier<br/>cek proof, status, issuer, policy"]
> > ```
> >
> > Resolusi DID bergantung pada method; DID/VC **tidak harus memakai blockchain**; selective disclosure butuh mekanisme yang kompatibel; **verifiability tidak membuktikan claim-nya benar**. Verifier tetap memutuskan issuer dan claim mana yang diterima.
> >
> > ### Privasi dan Korelasi
> >
> > Reuse address menautkan transaksi; status query credential mengungkap minat verifier; DID stabil menghubungkan presentasi lintas konteks; metadata wallet, RPC, browser, jaringan menambah linkability; selective disclosure mengurangi atribut tetapi belum tentu unlinkable; revocation dan audit bisa bertentangan dengan privasi. **Analisis privasi harus mencakup metadata dan korelasi.**

> [!cornell] #### Summary
>
> **Multisig** dan **smart account** memperkaya policy tetapi aman hanya bila signer independen dan kodenya benar. **Custody** menentukan siapa berotoritas. **DID/VC** memisahkan penerbitan dan verifikasi, namun privasi bisa bocor lewat **korelasi** identifier dan metadata.

> [!ad-libitum]- Additional Information
>
> #### ERC-4337 Account Abstraction
> Memperkenalkan `UserOperation`, bundler, dan paymaster sehingga smart account bisa dipakai tanpa mengubah protokol inti, termasuk sponsor gas.
>
> #### Proyek Eksplorasi Mandiri
> 1. Rancang 3-of-5 untuk treasury: siapa signer, di mana key, bagaimana recovery?
> 2. Terbitkan dan verifikasi satu VC dengan library open source.
>
> #### Bacaan Lanjutan
> - W3C *Decentralized Identifiers* dan *Verifiable Credentials Data Model 2.0*
> - Dokumentasi Safe (multisig)
