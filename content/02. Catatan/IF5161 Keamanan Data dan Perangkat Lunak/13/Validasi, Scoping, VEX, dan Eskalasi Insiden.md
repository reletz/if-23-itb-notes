---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5161 Keamanan Data dan Perangkat Lunak]]

> [!cornell] Validasi, Scoping, VEX, dan Eskalasi Insiden
>
> > ## Questions/Cues
> >
> > - Bagaimana memvalidasi laporan menjadi evidence?
> > - Pertanyaan apa untuk scoping produk terdampak?
> > - Apa arti status VEX?
> > - Mengapa SBOM saja tidak cukup?
> > - Kapan vulnerability response berubah menjadi incident response?
> >
> > ## Reference Points
> >
> > - IF5161 — W12 Product Security Response (Pages 11-14)
>
> > ### Validasi: dari Tuduhan ke Evidence
> >
> > Validasi menjawab apakah perilaku yang dilaporkan **ada** dan **melanggar security requirement**:
> >
> > - reproduksi di lingkungan representatif yang terisolasi;
> > - konfirmasi precondition dan privilege attacker;
> > - bedakan **vulnerability, hardening gap, intended behavior, dan duplicate**;
> > - catat versi, konfigurasi, log, test artifact persis;
> > - jangan uji langsung terhadap data pelanggan/produksi.
> >
> > **Gagal mereproduksi bukan bukti vulnerability tidak ada.**
> >
> > ### Scoping
> >
> > Buka case saat laporan kredibel diterima, lalu selidiki:
> >
> > 1. Versi komponen mana yang berisi kode rentan?
> > 2. Produk dan release mana yang menanam atau memanggilnya?
> > 3. Konfigurasi mana yang membuat jalurnya **reachable**?
> > 4. Mode deployment dan segmen pelanggan mana yang terekspos?
> > 5. Versi unsupported mana yang masih menimbulkan harm yang bisa diperkirakan?
> >
> > **SBOM mengidentifikasi kandidat; applicability analysis menentukan produk terdampak.**
> >
> > ### VEX
> >
> > **Vulnerability Exploitability eXchange (VEX)** menyatakan status produk tertentu terhadap suatu vulnerability:
> >
> > | Status | Arti |
> > |---|---|
> > | **not affected** | evidence mendukung, disertai justifikasi/impact statement |
> > | **affected** | ada aksi yang direkomendasikan |
> > | **fixed** | versi tersebut berisi perbaikan |
> > | **under investigation** | belum ada status final |
> >
> > Ikat pernyataan ke identitas produk, vulnerability, dan analisis pendukung. **Mitigasi eksternal tidak otomatis berarti "not affected"**; nilai ulang bila kondisi berubah.
> >
> > ### Vulnerability atau Insiden Aktif?
> >
> > ```mermaid
> > flowchart TB
> >     V["Vulnerability case"] --> Q{"Ada tanda eksploitasi<br/>atau kompromi?"}
> >     Q -->|"tidak"| P["Vulnerability response"]
> >     Q -->|"ya"| I["Incident response<br/>containment dulu"]
> >     I --> S["Bagikan versi terdampak &amp; indikator"]
> >     S --> P
> > ```
> >
> > Sinyalnya: percobaan exploit, akses anomali, web shell, credential dicuri. **Containment boleh mendahului kepastian root cause.** Jangan biarkan kasus yang sedang dieksploitasi antre di patch queue lambat.

> [!cornell] #### Summary
>
> Validasi mengubah laporan menjadi **evidence yang bisa direproduksi**, scoping memakai SBOM sebagai titik awal lalu applicability analysis, **VEX** mengomunikasikan status per produk, dan tanda eksploitasi memindahkan kasus ke **incident response**.

> [!ad-libitum]- Additional Information
>
> #### Format VEX
> VEX tersedia dalam **CSAF**, **CycloneDX**, dan **OpenVEX**. Status *not affected* biasanya butuh justifikasi seperti `vulnerable_code_not_in_execute_path`.
>
> #### Proyek Eksplorasi Mandiri
> 1. Ambil satu CVE pada dependency proyek kamu, lakukan reachability analysis, lalu tulis statement OpenVEX.
> 2. Gunakan `govulncheck` untuk melihat beda "ada di dependency" dan "dipanggil".
>
> #### Bacaan Lanjutan
> - CISA, *VEX Minimum Requirements*
> - NIST SP 800-61 Rev. 3
