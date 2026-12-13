---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4033 Keamanan Siber]]

> [!cornell] SCA, SBOM, dan SLSA
>
> > ## Questions/Cues
> >
> > - Apa beda SCA dan SBOM?
> > - Bagaimana keduanya tersambung di pipeline?
> > - Bagaimana SBOM dipakai saat CVE baru terbit?
> > - Apa level SLSA dan apa yang dibuktikan tiap level?
> >
> > ## Reference Points
> >
> > - IF4033 — Rangkuman Cyber Security (Pages 28-29)
>
> > ### SCA vs SBOM
> >
> > | Dimensi | SCA (Software Composition Analysis) | SBOM (Software Bill of Materials) |
> > |---|---|---|
> > | Apa | **Proses** / kategori tool scanning | **Dokumen** inventaris formal yang machine-readable |
> > | Kapan | Terus-menerus saat development (IDE, CI/CD) | Dihasilkan saat build/release |
> > | Pengguna | Developer, DevSecOps | Security, auditor, regulator, pelanggan |
> > | Output | Temuan vulnerability + alert lisensi | Komponen (nama, versi, supplier, hash, lisensi, relasi) |
> > | Format | Spesifik tool | **SPDX** (Linux Foundation), **CycloneDX** (OWASP) |
> > | Umur | Ephemeral, terikat kode saat ini | Persisten, terikat rilis tertentu |
> > | Sharing | Internal | Eksternal |
> > | Menjawab | *Is this code safe to ship now?* | *What was in version 3.2.1 released in March?* |
> > | Tools | Snyk, Black Duck, OWASP Dependency-Check, Semgrep | Syft, cdxgen, cyclonedx-python |
> > | Fokus | Shift-left, panduan remediasi | Transparansi, traceability, compliance |
> >
> > Di Indonesia, SCA adalah praktik secure SDLC, dan SBOM kemungkinan diwajibkan untuk procurement infrastruktur kritis.
> >
> > ### Alur Pipeline
> >
> > ```mermaid
> > flowchart LR
> >     S["Source / binary"] --> SCA["SCA tool"] --> F["Findings"]
> >     F --> FIX["Developer memperbaiki CVE"]
> >     F --> G["SBOM generator<br/>Syft, cdxgen"]
> >     G --> B["SBOM SPDX / CycloneDX"]
> >     B --> Q["Grype / OSV query kapan saja"]
> >     B --> T["Transparansi ke regulator<br/>dan pelanggan"]
> >     B --> IR["Incident response"]
> > ```
> >
> > ### SBOM dalam Praktik
> >
> > - **UniNus**: saat CVE XZ Utils terbit, cukup menjalankan `grype sbom:uninus-portal.spdx.json | grep xz-utils`. Hasil keluar dalam hitungan detik tanpa mengecek 47 paket manual.
> > - **PT Maju Energi**: saat CVE kritis library XML terbit, query yang sama ke SBOM ERP menunjukkan field site mana dari 40 yang terdampak.
> >
> > Software yang bebas celah saat build belum tentu bebas celah saat deploy: CVE baru terus muncul dan lingkungan (OS, mesin) berubah. Karena itu SBOM dipakai sebagai **input scanner setelah deploy**. SBOM juga mencakup OS, Kubernetes, Docker, dan firmware appliance.
> >
> > Analogi: daftar material proyek sipil (besi 8 mm dicek sebelum dicor karena setelah jadi gedung tidak bisa diverifikasi) atau daftar komposisi di kemasan makanan.
> >
> > ### SLSA (dibaca "salsa")
> >
> > Framework integritas **build**. Rangkuman kuliah memakai skema empat level:
> >
> > | Level (versi lama, draft v0.1) | Syarat |
> > |---|---|
> > | 1 | Proses build terdokumentasi |
> > | 2 | Build di-script, source di version control |
> > | 3 | Build service di-harden, developer tidak bisa merusaknya |
> > | 4 | Build hermetic dan reproducible, review dua pihak |
> >
> > **Koreksi:** sejak SLSA **v1.0** (2023), skema resminya adalah **Build L0–L3**, dan Level 4 tidak ada lagi:
> >
> > | Build track | Syarat | Melindungi dari |
> > |---|---|---|
> > | L0 | Tanpa jaminan | - |
> > | L1 | Ada **provenance** (cara paket dibangun) | Kesalahan dan dokumentasi buruk |
> > | L2 | Provenance **bertanda tangan** dari hosted build platform | Tampering setelah build |
> > | L3 | Build platform di-**harden** | Tampering saat build |
> >
> > | Organisasi | Sekarang | Target | Gap |
> > |---|---|---|---|
> > | Student portal UniNus | 1 (catatan deploy manual) | 2 | Migrasi ke GitHub Actions dengan action di-pin |
> > | ERP PT Maju Energi | 0 (vendor black box) | 2 | Minta vendor memberi build provenance |
> > | Firmware PT Maju Energi | 0 | 3 | Wajibkan firmware ber-signature dengan atestasi SBOM |

> [!cornell] #### Summary
>
> **SCA** adalah proses developer-facing yang menjawab "aman di-ship sekarang?", sedangkan **SBOM** adalah dokumen per rilis (**SPDX/CycloneDX**) yang menjawab "isi rilis itu apa?". SBOM mempercepat incident response saat CVE baru muncul. **SLSA** menjamin integritas build; versi resmi saat ini memakai **Build L0–L3** berbasis **provenance**.

> [!ad-libitum]- Additional Information
>
> #### VEX
> **Vulnerability Exploitability eXchange** menyatakan apakah CVE pada suatu komponen benar-benar bisa dieksploitasi di produk, mengurangi noise dari hasil scan SBOM.
>
> #### Signing dan Attestation
> **Sigstore/cosign** menandatangani image dan menempelkan SBOM sebagai attestation.
>
> #### Proyek Eksplorasi Mandiri
> 1. `syft <image> -o cyclonedx-json > sbom.json`, lalu `grype sbom:sbom.json`.
>
> #### Bacaan Lanjutan
> - slsa.dev; cyclonedx.org; spdx.dev.
