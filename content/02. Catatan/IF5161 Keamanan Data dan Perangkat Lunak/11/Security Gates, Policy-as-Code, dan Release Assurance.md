---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5161 Keamanan Data dan Perangkat Lunak]]

> [!cornell] Security Gates, Policy-as-Code, dan Release Assurance
>
> > ## Questions/Cues
> >
> > - Gate apa saja di CI/CD dan apa aturannya?
> > - Apa input dan sifat policy-as-code?
> > - Apa keterbatasan automated gate?
> > - Mengapa release dan deployment authorization dipisah?
> > - Bagaimana menganalisis signed malicious image?
> >
> > ## Reference Points
> >
> > - IF5161 — W10 Software Supply-Chain Security (Pages 29-39)
>
> > ### CI/CD Security Gates
> >
> > ```mermaid
> > flowchart LR
> >     A["Source gate"] --> B["Dependency gate"] --> C["Build gate"] --> D["Release gate"] --> E["Deployment gate"]
> > ```
> >
> > Tiap gate memverifikasi klaim tertentu dan mencatat keputusannya; kegagalan menghentikan, mengarantina, atau butuh **exception berbatas waktu**; release evidence **ikut bersama artifact**, bukan hanya di log CI; admission produksi **memverifikasi ulang** secara independen.
> >
> > ### Policy-as-Code
> >
> > - **Input**: artifact digest dan repository, signer dan builder identity, source revision dan workflow, attestation provenance/SBOM/test, target environment dan exception record.
> > - **Sifat operasional**: berversi dan peer-reviewed, diuji kasus allow **dan deny**, dievaluasi saat release dan deployment, keputusan dan versi policy di-log, rollback dan emergency path terkontrol.
> >
> > ### Claim, Evidence, Limitasi
> >
> > | Claim | Control | Evidence | Limitasi |
> > |---|---|---|---|
> > | source yang direview dipakai | protected source dan workflow | revision, review, resolvedDependencies | reviewer/akun terkompromi |
> > | builder yang disetujui dipakai | isolated hosted build | builder identity, run attestation | platform terkompromi |
> > | artifact tak berubah | verifikasi digest dan signature | signature dan subject digest terverifikasi | signer sah bisa menandatangani output buruk |
> > | deployment terotorisasi | admission policy | versi policy, decision log | error policy atau bypass darurat |
> >
> > ### Batas Automated Gate
> >
> > Scanner bisa melewatkan perilaku tak dikenal, kontekstual, atau sengaja jahat; test lulus hanya mendukung klaim, versi, konfigurasi, dan input space yang diuji; provenance bisa akurat menggambarkan proses yang seharusnya ditolak; identity penandatangan bisa terkompromi; exception bisa diam-diam menjadi jalur normal. **Otomasi menambah konsistensi, tidak menghapus judgment dan akuntabilitas.**
> >
> > ### Identity dan Pemisahan Otorisasi
> >
> > Pisahkan identity **build, signing, release, deployment**; pakai credential berumur pendek berscope environment; tegakkan digest lewat admission policy; lindungi signing root; log approver, acting identity, dan digest.
> >
> > | Aspek | Release authorization | Deployment authorization |
> > |---|---|---|
> > | Pertanyaan | bolehkah artifact ini dipublikasikan sebagai release? | bolehkah masuk environment ini sekarang? |
> > | Input | source, build, test, signature, provenance | release evidence, environment policy, risk tier, change window |
> > | Identity | release manager/service | workload deployment dan otoritas environment |
> > | Evidence | release record, immutable digest | admission decision, audit trail |
> >
> > ### Kasus: Signed Malicious Image
> >
> > Entry point: privileged build runner terkompromi. **Asumsi yang gagal**: signature dianggap bukti build tepercaya. Kontrol: isolated ephemeral builder, signer dan provenance control plane terproteksi **dari build step**, digest pinning, admission policy. Residual risk: kompromi build platform tepercaya, perubahan jahat yang terotorisasi, error policy verifikasi.
> >
> > ### Integrated Release Assurance
> >
> > *Reviewed source → pinned inputs → isolated builder → digest dan signature → signed provenance → policy admission*, dengan evidence terikat ke digest, identity dan policy eksplisit di tiap authority boundary, verifikasi independen dekat keputusan deployment, dan exception serta residual risk yang punya pemilik dan masa berlaku.

> [!cornell] #### Summary
>
> **Security gate** dan **policy-as-code** membuat keputusan release konsisten dan ter-audit, tetapi punya batas: tidak menggantikan judgment. **Release** dan **deployment authorization** dipisah agar satu identitas terkompromi tidak menguasai seluruh jalur, dan setiap klaim dipasangkan dengan evidence serta residual risk ber-owner.

> [!ad-libitum]- Additional Information
>
> #### Tool Policy
> **OPA/Gatekeeper**, **Kyverno**, dan **Sigstore policy-controller** menegakkan policy di admission Kubernetes.
>
> #### Latihan Release Pipeline
> Payment service dengan shared self-hosted runner, public dependency, registry tag, dan deployment key berumur panjang: sebut tiga trust boundary, satu build-integrity claim, satu attack chain, kontrol pemutusnya, evidence, dan residual risk.
>
> #### Bacaan Lanjutan
> - Sigstore policy-controller documentation
> - NIST SP 800-204D
