---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5161 Keamanan Data dan Perangkat Lunak]]

> [!cornell] Artifact Signing, Provenance, dan SLSA
>
> > ## Questions/Cues
> >
> > - Apa yang dibuktikan artifact signing?
> > - Mengapa verifikasi butuh policy?
> > - Apa anatomi build provenance?
> > - Bagaimana source-to-artifact traceability?
> > - Apa beda SLSA Build L1, L2, dan L3?
> >
> > ## Reference Points
> >
> > - IF5161 — W10 Software Supply-Chain Security (Pages 22-27)
>
> > ### Artifact Signing
> >
> > Signing **mengikat identitas kriptografis ke digest artifact** yang persis (*artifact digest + signing identity → signature dan certificate*). Pisahkan otorisasi signing dari eksekusi build umum, utamakan identitas berumur pendek atau **keyless**, dan lindungi verification policy serta trusted root seketat signing key. **Signing mengautentikasi pernyataan, tidak membuatnya benar.**
> >
> > ### Verifikasi Butuh Policy
> >
> > | Pertanyaan verifikasi | Input policy |
> > |---|---|
> > | Siapa boleh menandatangani? | issuer, subject, workload identity, trusted root |
> > | Apa boleh ditandatangani? | repository, package, image name, subject digest |
> > | Build mana yang diterima? | builder identity, workflow, source revision, parameter |
> > | Di mana boleh jalan? | environment, tenant, risk tier, deployment window |
> > | Evidence tambahan? | provenance, SBOM, test result, approval, exception |
> >
> > "**Signature valid**" adalah hasil kriptografi, **bukan keputusan deployment**.
> >
> > ### Anatomi Provenance
> >
> > - **Subject**: output persis yang diidentifikasi dengan digest.
> > - **Build definition**: build type, parameter, resolved dependencies.
> > - **Run details**: builder identity dan metadata eksekusi.
> > - Provenance harus **terikat ke artifact** dan dilindungi dari tampering.
> >
> > ### Traceability Source ke Artifact
> >
> > ```mermaid
> > flowchart TB
> >     A["Revisi source &amp; protected workflow"] --> B["Resolve dependency, tool, base image, parameter"]
> >     B --> C["Eksekusi di build platform teridentifikasi"]
> >     C --> D["Catat output digest &amp; signed provenance"]
> >     D --> E["Verifikasi terhadap release &amp; deployment policy"]
> >     E --> F["Simpan record untuk rekonstruksi insiden"]
> > ```
> >
> > Pertanyaannya: bisakah digest yang ter-deploy dihubungkan ke source, input tercatat, dan builder terotorisasi, dan di mana **celah evidence**-nya?
> >
> > ### SLSA Build Track (v1.2)
> >
> > | Level | Ekspektasi inti | Interpretasi keamanan |
> > |---|---|---|
> > | **L1** | provenance ada | berguna untuk visibilitas; producer bisa memalsukan |
> > | **L2** | hosted build platform menghasilkan signed provenance | terikat lebih kuat ke build service |
> > | **L3** | platform diperkeras, isolasi dan tamper resistance lebih kuat | perlindungan lebih terhadap tampering build dan provenance |
> >
> > Level SLSA menggambarkan **jaminan build, bukan keamanan produk**. L3 tetap mempercayai build platform. SLSA **tidak menggantikan** secure design dan code review, analisis vulnerability/malware, runtime authorization dan monitoring, atau penerimaan risiko lokal.

> [!cornell] #### Summary
>
> **Signature** mengikat identitas ke digest, tetapi keputusan deployment butuh **policy** yang memeriksa signer, builder, source, dan environment. **Provenance** (subject, build definition, run details) memberi traceability, dan **SLSA L1–L3** menaikkan ketahanan terhadap pemalsuan tanpa menjamin produknya aman.

> [!ad-libitum]- Additional Information
>
> #### Sigstore Keyless
> **cosign** meminta sertifikat berumur pendek dari **Fulcio** berdasarkan identitas OIDC, lalu mencatat signature di transparency log **Rekor**. Tidak ada private key jangka panjang yang perlu dijaga.
>
> #### Proyek Eksplorasi Mandiri
> 1. Tanda tangani image dengan `cosign sign`, lalu verifikasi dengan `--certificate-identity` dan `--certificate-oidc-issuer`.
> 2. Hasilkan SLSA provenance lewat GitHub artifact attestations dan baca isi JSON-nya.
>
> #### Bacaan Lanjutan
> - slsa.dev/spec/v1.2
> - in-toto Attestation Framework
