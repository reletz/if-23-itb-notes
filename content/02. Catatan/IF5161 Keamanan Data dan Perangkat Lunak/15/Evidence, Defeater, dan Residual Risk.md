---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5161 Keamanan Data dan Perangkat Lunak]]

> [!cornell] Evidence, Defeater, dan Residual Risk
>
> > ## Questions/Cues
> >
> > - Mengapa assurance harus bertahan sepanjang lifecycle?
> > - Apa saja jenis evidence dan dimensi kualitasnya?
> > - Apa itu defeater dan jenisnya?
> > - Kapan evidence dianggap cukup?
> > - Apa isi pernyataan residual risk?
> >
> > ## Reference Points
> >
> > - IF5161 — W15 Integrated Security Assurance and Governance (Pages 17-23)
>
> > ### Lifecycle Assurance
> >
> > Claim harus bertahan melalui requirement/arsitektur → implementasi/build → deployment (ikat artifact ke environment) → operasi (pantau asumsi dan kontrol) → change, recovery, retirement. **Desain aman dengan lifecycle tak terkendali bukan sistem yang terjamin.**
> >
> > ### Taksonomi Evidence
> >
> > | Jenis | Contoh |
> > |---|---|
> > | Design | arsitektur, threat model, requirement, decision record |
> > | Implementation | review, test, analisis, proof, dependency record |
> > | Deployment | provenance, signature, attestation, snapshot konfigurasi |
> > | Operational | log, metrik, alert, exercise, insiden |
> > | Governance | approval, exception, ownership, risk decision |
> >
> > Pakai **beberapa jenis** agar confidence tak bertumpu pada satu sudut pandang.
> >
> > ### Kualitas Evidence
> >
> > **Relevance**, **scope/coverage**, **credibility dan independence** (konflik produsen/reviewer dipahami), **freshness**, **repeatability/traceability**. Kualitas harus sebanding dengan konsekuensi dan ketidakpastian.
> >
> > ### Menantang Claim
> >
> > Abuse case dan attack tree, red teaming, fuzzing/invariant testing, fault injection, tabletop exercise. Test tanpa temuan **hanya mendukung scope yang dinilai**, tidak membuktikan tak ada vulnerability.
> >
> > ### Defeater
> >
> > | Jenis | Arti |
> > |---|---|
> > | **Rebutting** | informasi membantah kesimpulan |
> > | **Undermining** | premis atau basis evidence tak andal/salah |
> > | **Undercutting** | inferensinya tidak sah walau premis benar |
> >
> > Catat apakah tiap defeater dieliminasi, ditangani, atau **dibiarkan terbuka**.
> >
> > ### Kecukupan dan Residual Risk
> >
> > Dampak lebih tinggi butuh evidence lebih kuat dan independen; arsitektur baru menambah ketidakpastian; authority luas menaikkan confidence yang dibutuhkan; aksi **irreversible** menurunkan toleransi celah; constraint menurunkan exposure saat confidence belum penuh.
> >
> > Pernyataan **residual risk** memuat: skenario tersisa, konsekuensi dan kondisi likelihood, asumsi/evidence yang membatasi confidence, **risk owner, acceptance authority, deadline**, indikator monitoring dan threshold eskalasi.
> >
> > ```mermaid
> > flowchart LR
> >     C["Claim"] --> E["Evidence"]
> >     D["Defeater"] -->|"menantang"| C
> >     E --> R["Selesaikan atau nyatakan<br/>residual risk"]
> >     D --> R
> >     R --> K["Keputusan"]
> > ```
> >
> > Mengumpulkan evidence **tidak otomatis mengurangi exposure** operasional.

> [!cornell] #### Summary
>
> Confidence dibangun dari **berbagai jenis evidence** yang relevan, independen, dan segar, lalu diuji dengan **defeater** (rebutting, undermining, undercutting). Yang tidak terselesaikan dinyatakan sebagai **residual risk** dengan owner, threshold, dan tenggat.

> [!ad-libitum]- Additional Information
>
> #### Confirmation Bias
> Assurance case rawan hanya mengumpulkan bukti pendukung. Teknik **assurance 2.0** dan *eliminative argumentation* mendorong pencarian bantahan secara sistematis.
>
> #### Proyek Eksplorasi Mandiri
> 1. Untuk klaim "hanya admin bisa menghapus data", tulis satu defeater tiap jenis.
> 2. Nilai satu laporan pentest dengan lima dimensi kualitas evidence.
>
> #### Bacaan Lanjutan
> - SEI, *Assurance Case Confidence* (2012)
> - NIST SP 800-53A Rev. 5 Appendix C
