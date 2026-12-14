---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5161 Keamanan Data dan Perangkat Lunak]]

> [!cornell] Capstone - Otorisasi Workflow Klinis Berbasis AI
>
> > ## Questions/Cues
> >
> > - Apa arsitektur dan trust boundary capstone?
> > - Invariant apa yang harus dibuktikan?
> > - Bagaimana tiga attack chain terjadi?
> > - Apa keputusan model answer?
> > - Apa satu metode yang bisa dipakai ulang?
> >
> > ## Reference Points
> >
> > - IF5161 — W15 Integrated Security Assurance and Governance (Pages 41-52)
>
> > ### Skenario
> >
> > RAG mengambil rekam pasien dan instruksi operasional; agent memanggil API scheduling, messaging, billing, clinical support; pemrosesan sensitif di **TEE** dengan attestation-based key release; container dari CI/CD ke Kubernetes; approval dan pembayaran dicatat di **smart contract**.
> >
> > ```mermaid
> > flowchart LR
> >     I["Input &amp; konten retrieval"] --> M["Model mengusulkan aksi"]
> >     M --> P["API policy:<br/>authority &amp; approval"]
> >     P --> B["Backend"]
> >     B --> DB["Database"]
> >     B --> L["Ledger"]
> >     A["Verifier TEE"] --> K["Key broker"] --> M
> > ```
> >
> > Database dan ledger **bukan satu transaksi atomik**; desain ordering, idempotency, finality, dan rekonsiliasi kegagalan parsial.
> >
> > ### Claim yang Harus Dibuktikan
> >
> > 1. Tak ada aksi klinis/finansial berdampak tinggi tanpa konfirmasi manusia berwenang.
> > 2. Akses dan output data pasien mengikuti batasan workload, user, purpose.
> > 3. Hanya artifact direview dan konfigurasi disetujui mencapai produksi.
> > 4. Instruksi eksternal tidak bisa memperluas delegated authority agent.
> > 5. Audit event memenuhi atribusi, kelengkapan, tamper resistance.
> >
> > Workload identity atau ledger saja **tidak cukup**.
> >
> > ### Tiga Attack Chain
> >
> > | Chain | Alur | Pelajaran |
> > |---|---|---|
> > | **Indirect prompt injection** | dokumen berisi instruksi → masuk context → model usul tool call → credential berlebih → aksi sebelum verifikasi | tool authority menambah risiko aksi eksternal |
> > | **Supply chain ke TEE** | workflow diubah → artifact jahat tapi patuh policy → reference measurement disetujui → attestation "benar" → key dilepas | cocok dengan reference **bukan** berarti kode jinak |
> > | **API ke DLT** | token terlalu luas → API tak cek approval per tugas → backend submit → contract terima → tercatat | signature valid bukan business intent; cek audience, resource, action |
> >
> > ### Model Answer: Conditional Pilot
> >
> > Keputusan ilustratif: **pilot draft-only** setelah evidence gate lolos. Larang eksekusi klinis/pembayaran otonom; claim "agent tak bisa membayar" dengan evidence policy API/signer dan bypass test; defeater: jalur backend berprivilege tak langsung yang harus diselesaikan dulu; validasi klinis independen; batas data/populasi, trigger pencabutan, review maksimum 90 hari (contoh).
> >
> > ### Peer Challenge dan Decision Record
> >
> > Reviewer menantang: apakah claim cocok dengan loss nyata, semua boundary ada, evidence segar/independen, asumsi optimis, dan apakah owner benar berwenang. **Decision record**: sistem, versi, scope, tanggal; claim dan evidence baseline; kondisi, limit, exception, residual risk; owner, threshold, otoritas insiden; trigger reassessment dan kriteria pencabutan.
> >
> > ### Satu Metode
> >
> > **Outcome dan loss → aset, boundary, lifecycle, authority → claim dan attack path → control dan evidence → limitasi, residual risk, monitoring, recovery.** Engineer terkuat bukan yang menjanjikan nol risiko, melainkan yang jujur soal claim, evidence, ketidakpastian, dan ownership.

> [!cornell] #### Summary
>
> Capstone menggabungkan **AI, TEE, supply chain, Kubernetes, dan DLT**; serangan menembus lewat otoritas berlebih, reference yang terkompromi, dan intent yang tak diverifikasi. Keputusan yang defensible adalah **constrained pilot** dengan evidence gate, owner, trigger, dan decision record.

> [!ad-libitum]- Additional Information
>
> #### Latihan Kelompok
> Nyatakan satu unacceptable loss dan claim, gambar minimal lima boundary, pecah ke lima subclaim, pasang evidence dan defeater, lalu putuskan operate, constrain, remediate, atau stop. Dinilai dari **kelengkapan kausal**, bukan jumlah kontrol.
>
> #### Proyek Eksplorasi Mandiri
> 1. Temukan satu jalur backend yang membuat claim pembayaran palsu, lalu rancang penutupnya.
> 2. Desain idempotency key untuk kasus database sukses tetapi submit ledger gagal.
>
> #### Bacaan Lanjutan
> - RFC 9700, *OAuth 2.0 Security Best Current Practice*
> - RFC 9334 (RATS)
