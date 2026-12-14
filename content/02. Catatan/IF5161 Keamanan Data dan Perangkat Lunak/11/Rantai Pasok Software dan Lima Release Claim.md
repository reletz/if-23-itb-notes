---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5161 Keamanan Data dan Perangkat Lunak]]

> [!cornell] Rantai Pasok Software dan Lima Release Claim
>
> > ## Questions/Cues
> >
> > - Mengapa source yang benar masih bisa menghasilkan release yang jahat?
> > - Apa yang tidak dijawab SCA, SBOM, signature, dan provenance?
> > - Apa saja titik pada supply chain end-to-end?
> > - Apa lima release claim yang berbeda?
> > - Bagaimana attack chain dari commit tepercaya ke artifact tak tepercaya?
> >
> > ## Reference Points
> >
> > - IF5161 — W10 Software Supply-Chain Security (Pages 2-10)
>
> > ### Kasus Pembuka
> >
> > Commit release sudah direview dan disetujui, repository utuh, tetapi **privileged CI runner terkompromi**: attacker menyisipkan kode saat build, pipeline menandatangani image-nya, dan platform deployment menerima signed image itu. Klaim mana yang gagal? Bukan source integrity, melainkan **build integrity**.
> >
> > ### Tidak Ada Satu Record yang Cukup
> >
> > | Kapabilitas | Menjawab | Tidak menjawab |
> > |---|---|---|
> > | **SCA** | known vulnerability apa di komponen teridentifikasi | apakah build hanya memakai input yang dideklarasikan |
> > | **SBOM** | komponen apa yang dilaporkan ada | apakah artifact berasal dari source yang direview dan builder disetujui |
> > | **Signature** | berubahkah artifact sejak ditandatangani, oleh siapa | apakah proses build tepercaya dan patuh policy |
> > | **Provenance** | di mana, bagaimana, dari input apa dibangun | apakah perilaku hasilnya bebas vulnerability |
> >
> > ### Supply Chain End-to-End
> >
> > ```mermaid
> > flowchart LR
> >     D["Developer"] --> S["Source repository"] --> C["CI orchestrator"] --> R["Build runner"] --> A["Artifact repository"] --> P["Deployment environment"]
> >     X["Dependencies, tools,<br/>base images"] --> R
> > ```
> >
> > Setiap panah membawa **content, identity, dan authority**; setiap service bisa membuat atau mengubah evidence; setiap input eksternal memperluas attack surface; komponen yang diandalkan untuk menjaga build integrity membentuk **trusted computing base**.
> >
> > ### Lima Release Claim
> >
> > | Claim | Makna | Contoh evidence |
> > |---|---|---|
> > | **Source integrity** | revisi yang direview tidak berubah | protected branch, signed commit, review record |
> > | **Build integrity** | proses disetujui memakai input terkontrol | isolated builder, build log, builder identity |
> > | **Artifact authenticity** | artifact cocok dengan signer dan digest dikenal | signature, certificate, transparency entry |
> > | **Provenance** | artifact terlacak ke source, input, builder | SLSA/in-toto attestation bertanda tangan |
> > | **Deployment authorization** | artifact ini boleh masuk environment ini | admission decision, policy result, release approval |
> >
> > **Signature yang valid tidak melebur kelima klaim ini menjadi satu.**
> >
> > ### Threat Model Pipeline
> >
> > - **Assets**: source revision, dependency, secret, builder, artifact, signing identity, provenance.
> > - **Adversaries**: maintainer jahat, developer terkompromi, CI admin, publisher dependency, penyerang registry.
> > - **Capabilities**: submit kode, ubah workflow, kontrol runner, baca secret, ganti artifact, minta signing.
> >
> > Aturan: **modelkan siapa yang bisa mengubah tiap input dan siapa yang bisa menerbitkan tiap evidence**.
> >
> > ### Attack Chain
> >
> > Approved commit → workflow diubah → runner terkompromi menyisipkan payload → signing step over-privileged menandatangani → deployment memverifikasi signature **tetapi tidak expected provenance**. Verifikasi signature sukses, release claim gagal.

> [!cornell] #### Summary
>
> Source yang benar **tidak menjamin** artifact tepercaya. SCA, SBOM, signature, dan provenance masing-masing menjawab pertanyaan berbeda, sehingga ada lima klaim terpisah: **source integrity, build integrity, artifact authenticity, provenance, deployment authorization**. Threat model harus memuat siapa yang bisa mengubah input dan menerbitkan evidence.

> [!ad-libitum]- Additional Information
>
> #### Kasus SolarWinds (2020)
> Malware SUNSPOT di build server menyisipkan backdoor saat kompilasi, lalu update ditandatangani secara sah. Source repository tidak menunjukkan perubahan; persis skenario kasus pembuka.
>
> #### Proyek Eksplorasi Mandiri
> 1. Gambar supply chain proyek kamu dan daftar siapa yang bisa mengubah tiap input.
> 2. Generate SBOM dengan **Syft** lalu pindai dengan **Grype**.
>
> #### Bacaan Lanjutan
> - NIST SP 800-204D
> - NIST SP 800-218 (SSDF)
