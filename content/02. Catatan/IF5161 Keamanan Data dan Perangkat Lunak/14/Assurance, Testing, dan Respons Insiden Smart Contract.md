---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5161 Keamanan Data dan Perangkat Lunak]]

> [!cornell] Assurance, Testing, dan Respons Insiden Smart Contract
>
> > ## Questions/Cues
> >
> > - Di mana kontrol preventif harus diletakkan?
> > - Apa beda unit test, fuzz, invariant, dan formal verification?
> > - Apa keterbatasan static analysis dan audit?
> > - Bagaimana monitoring dan recovery?
> > - Seperti apa assurance case protokol kritis?
> >
> > ## Reference Points
> >
> > - IF5161 — W14 DLT and dApp Security II (Pages 35-46)
>
> > ### Preventive Control per Boundary
> >
> > Kontrol efektif **hanya bila diletakkan sebelum attacker memperoleh kapabilitas** yang dibutuhkan: di contract (invariant, access control), di oracle (freshness), di bridge (verifikasi), di governance (timelock), di wallet/frontend (tampilan intent).
> >
> > ### Strategi Testing
> >
> > | Teknik | Kekuatan | Batas |
> > |---|---|---|
> > | Unit test | kasus yang dipikirkan developer | contoh saja tidak cukup |
> > | **Fuzzing** | input acak luas | butuh properti yang benar |
> > | **Invariant testing** | urutan panggilan panjang | bergantung handler dan asumsi |
> > | **Fork testing** | integrasi dengan state nyata | snapshot tertentu |
> > | Static analysis / symbolic execution | menemukan kelas pola mencurigakan | tak tahu maksud bisnis, false positive, path explosion |
> > | **Formal verification** | membuktikan properti presisi | hanya untuk model dan asumsi yang dinyatakan |
> >
> > Security test harus mencari **urutan dan state yang tidak terpikirkan** developer.
> >
> > ### Audit, Review, Bug Bounty
> >
> > Review independen menambah cara berpikir adversarial yang beragam, tetapi **tidak memindahkan ownership**. Audit terikat commit dan scope tertentu.
> >
> > ### Monitoring dan Incident Response
> >
> > Protokol ter-deploy butuh sinyal yang mendeteksi **tekanan terhadap invariant sebelum kerugian membesar** (arus keluar abnormal, harga menyimpang, aksi admin) dan **circuit breaker** (rate limit, pause). Desain recovery menentukan **siapa menanggung rugi** dan siapa boleh mengalahkan operasi normal: pause, upgrade, kompensasi, atau fork, masing-masing dengan trade-off.
> >
> > ### Assurance Case
> >
> > ```mermaid
> > flowchart TB
> >     C["Claim: protokol menjaga invariant X"] --> D["Desain"]
> >     C --> I["Implementasi &amp; test"]
> >     C --> P["Deployment terverifikasi"]
> >     C --> O["Operasi &amp; monitoring"]
> > ```
> >
> > ### Kasus Lending Exploit Chain
> >
> > Interaksi **donation** dan **liquidation** melewati pemeriksaan kesehatan (pola Euler): donasi membuat posisi tidak sehat secara sengaja, lalu dilikuidasi oleh akun attacker sendiri dengan diskon. Pertahanan: invariant "tak ada aksi user yang boleh membuat posisinya insolven" diuji pada semua fungsi.
> >
> > Latihan: lending dApp menerima **bridged token**, memakai harga spot DEX, dan bisa di-upgrade. Satu rantai jawaban: verifikasi bridge gagal → token unbacked sebagai collateral → pinjam aset asli. Kontrol pada bridge, rate limit collateral, oracle robust, dan timelock.
> >
> > ### Takeaways
> >
> > Keamanan smart contract adalah assurance atas **executable state, authority, data, dan ekonomi**, bukan sekadar daftar bug.

> [!cornell] #### Summary
>
> Assurance menggabungkan **preventive control, testing berlapis (fuzz, invariant, fork), analisis statis, formal verification, audit, dan bug bounty**, lalu **monitoring dan circuit breaker**. Masing-masing punya batas, dan recovery menentukan siapa menanggung rugi.

> [!ad-libitum]- Additional Information
>
> #### Toolchain
> **Foundry** (fuzz dan invariant), **Slither** (static), **Mythril** (symbolic), **Echidna** (fuzzing properti), **Certora** (formal).
>
> #### Proyek Eksplorasi Mandiri
> 1. Jalankan Slither pada contract kamu dan klasifikasikan tiap temuan.
> 2. Susun assurance case satu halaman untuk vault sederhana.
>
> #### Bacaan Lanjutan
> - Trail of Bits, *Building Secure Contracts*
> - Immunefi bug bounty reports
