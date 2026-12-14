---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5161 Keamanan Data dan Perangkat Lunak]]

> [!cornell] Continuous Assurance, Exception, dan Otoritas Pemulihan
>
> > ## Questions/Cues
> >
> > - Metrik apa yang mengukur claim, bukan aktivitas?
> > - Perubahan apa yang memicu penilaian ulang?
> > - Bagaimana assurance untuk pihak ketiga?
> > - Bagaimana insiden menguji assurance case?
> > - Mengapa recovery authority juga attack authority?
> >
> > ## Reference Points
> >
> > - IF5161 — W15 Integrated Security Assurance and Governance (Pages 31-39)
>
> > ### Metrik yang Mengukur Claim
> >
> > | Jenis | Pertanyaan |
> > |---|---|
> > | coverage | berapa jalur kritis yang benar-benar terkontrol? |
> > | health | kontrol dan dependency berfungsi? |
> > | outcome | loss event dan near miss berubah? |
> > | response | bisa bertindak sebelum harm material? |
> > | risk | exposure mendekati limit? |
> >
> > Hitungan tool, scan, atau alert lemah tanpa kaitan ke outcome. **Leading**: perubahan privileged tanpa review, evidence basi, umur key, % aksi agent berdampak tinggi dengan approval. **Lagging**: insiden, transaksi tak sah, kebocoran, downtime. **Near miss** diselidiki; tren dan threshold lebih penting daripada nilai tunggal.
> >
> > ### Continuous Assurance
> >
> > ```mermaid
> > flowchart LR
> >     C["Evidence machine-verifiable"] --> M["Pantau umur, coverage,<br/>exception, kontrol gagal"]
> >     M --> T{"Material change?"}
> >     T -->|"ya"| I["Impact analysis &amp;<br/>perbarui argumen"]
> >     T -->|"tidak"| M
> >     I --> C
> > ```
> >
> > **Material change**: boundary/dependency baru, role atau kapabilitas otonom baru, update model/kode/infra/policy, perubahan sensitivitas data atau populasi, insiden, near miss, asumsi gagal. Otomasi mendukung policy; **pejabat akuntabel tetap memegang penerimaan risiko**.
> >
> > ### Pihak Ketiga dan Exception
> >
> > Outsourcing **tidak mengalihkan konsekuensi kegagalan**: nyatakan klaim yang diwarisi, pembagian tanggung jawab, evidence sebanding kekritisan, pantau konsentrasi dan exit risk, siapkan fallback. Kontrak/sertifikasi adalah evidence, bukan pengganti analisis arsitektur.
> >
> > Exception: requirement tak terpenuhi dan alasan, exposure dan claim terdampak, compensating control dan batas operasi, owner, expiry, milestone, lalu **tutup, perpanjang dengan evidence baru, atau eskalasi** sebelum kedaluwarsa. Exception tanpa owner diam-diam menjadi arsitektur keamanan yang sebenarnya.
> >
> > ### Insiden dan Recovery
> >
> > Insiden mengungkap claim, asumsi, evidence, dan otoritas yang keliru: detect, contain dengan kapabilitas pre-authorized, preserve evidence, recover tanpa masuk kembali secara tak aman, perbarui claim dan risk decision.
> >
> > Kekuasaan **pause, override, restore, rotate, migrate** bisa menjaga atau menghancurkan trust: scope minimum, pisahkan initiation/approval/execution, lindungi identity break-glass, definisikan dampak, komunikasi, rollback, dan exit, lalu nilai ulang sebelum kembali normal.
> >
> > ### Dashboard Pengambil Keputusan
> >
> > Top claim dan status confidence; evidence gap dan umurnya; exception, asumsi gagal, residual risk; exposure vs limit; **decision owner, review berikutnya, aksi yang dibutuhkan**.

> [!cornell] #### Summary
>
> Assurance bersifat **berkelanjutan**: metrik mengukur claim, **material change** memicu analisis ulang, pihak ketiga dan exception tetap dipertanggungjawabkan, dan insiden menguji assurance case. **Recovery authority** juga attack authority sehingga harus masuk threat model sejak awal.

> [!ad-libitum]- Additional Information
>
> #### ISCM
> NIST SP 800-137 (*Information Security Continuous Monitoring*) dan pendekatan **cATO** memakai evidence otomatis untuk otorisasi berkelanjutan.
>
> #### Proyek Eksplorasi Mandiri
> 1. Daftar lima material change trigger untuk sistemmu dan claim yang terdampak.
> 2. Desain satu halaman dashboard yang berujung pada keputusan.
>
> #### Bacaan Lanjutan
> - NIST SP 800-137
> - NIST SP 800-61 Rev. 3
