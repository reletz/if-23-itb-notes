---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5161 Keamanan Data dan Perangkat Lunak]]

> [!cornell] Ancaman pada Dependency, Identity, Runner, dan Repository
>
> > ## Questions/Cues
> >
> > - Bagaimana dependency atau maintainer jahat menyerang?
> > - Kontrol apa untuk akun dan source control terkompromi?
> > - Apa beda runner compromise dan workflow tampering?
> > - Bagaimana mencegah secret bocor di CI/CD?
> > - Bagaimana artifact substitution terjadi?
> >
> > ## Reference Points
> >
> > - IF5161 — W10 Software Supply-Chain Security (Pages 12-16)
>
> > ### Dependency dan Maintainer Jahat
> >
> > | Attack path | Kontrol dan evidence |
> > |---|---|
> > | typosquatting atau **dependency confusion** | trusted registry dan namespace policy |
> > | akun maintainer terkompromi | lockfile, digest pinning, review |
> > | update atau install script jahat | install dan build terisolasi |
> > | mutable tag atau upstream release diganti | provenance, signature, update history |
> >
> > Vulnerability scan yang bersih **tidak membuktikan niat maintainer atau integritas package**.
> >
> > ### Akun dan Source Control
> >
> > | Risiko | Preventive control | Evidence |
> > |---|---|---|
> > | identitas developer dicuri | MFA phishing-resistant, session pendek | record autentikasi dan session |
> > | merge tak sah | protected branch, required review, separation of duties | keputusan review dan policy |
> > | modifikasi workflow | approval CODEOWNER, workflow dan file CODEOWNERS diproteksi | riwayat perubahan dan approval |
> > | penyalahgunaan token | scoped token, audience binding, rotation | token claims, access log |
> >
> > Pertanyaan kunci: **siapa yang bisa mengubah instruksi yang menghasilkan release?**
> >
> > ### Poisoned Runner dan Build Script
> >
> > - **Runner compromise**: state persisten antar build, privileged host access mengubah output, cached tool/dependency diganti, log dan attestation dipalsukan secara lokal.
> > - **Workflow tampering**: build command berbeda dari yang direview, pull request tak tepercaya mengubah logika pipeline, script mengunduh konten eksternal mutable, post-build step mengubah artifact **sebelum** signing.
> >
> > **Builder adalah bagian dari trusted computing base.**
> >
> > ### Secret Leakage di CI/CD
> >
> > ```mermaid
> > flowchart LR
> >     J["Build job"] -->|"request"| B["Secret store /<br/>identity broker"]
> >     B -->|"short-lived scope"| T["Registry atau<br/>signing service"]
> > ```
> >
> > - jangan ekspos key deployment/signing berumur panjang ke build step umum;
> > - ikat credential ke workload identity, audience, action, dan lifetime;
> > - cegah secret masuk log, cache, artifact, dan job pull request;
> > - **revoke dan investigasi** bila step tak tepercaya bisa membaca secret.
> >
> > ### Artifact Substitution
> >
> > 1. Build menghasilkan artifact digest **A**.
> > 2. Attacker mengunggah digest **B** dengan **mutable tag** yang sama.
> > 3. Deployment me-resolve tag belakangan dan menerima **B**.
> > 4. Release record masih merujuk ke **A**.
> >
> > Kontrol: repository record immutable, **referensi berbasis digest**, verifikasi signature dan provenance. Evidence: identitas dan waktu upload, subject digest terverifikasi, admission decision.

> [!cornell] #### Summary
>
> Ancaman supply chain menyerang **dependency, akun, runner, workflow, secret, dan repository**. Pertahanannya: pinning dan lockfile, MFA phishing-resistant, protected branch dan CODEOWNERS, credential berumur pendek, serta **deploy by digest** dengan verifikasi provenance, bukan mutable tag.

> [!ad-libitum]- Additional Information
>
> #### Pin Action dengan SHA
> Di GitHub Actions, `uses: org/action@v3` adalah tag mutable. Pin dengan commit SHA penuh agar isi tidak bisa diganti diam-diam. Hati-hati dengan trigger `pull_request_target` yang menjalankan workflow dengan secret.
>
> #### Proyek Eksplorasi Mandiri
> 1. Audit workflow CI kamu: secret apa yang bisa dibaca job dari pull request?
> 2. Demonstrasikan tag overwrite di registry lokal, lalu perbaiki dengan digest pinning.
>
> #### Bacaan Lanjutan
> - OWASP Top 10 CI/CD Security Risks
> - Alex Birsan, *Dependency Confusion*
