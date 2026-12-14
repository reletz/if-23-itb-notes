---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5161 Keamanan Data dan Perangkat Lunak]]

> [!cornell] Containment, Response, dan Studi Kasus Runtime
>
> > ## Questions/Cues
> >
> > - Apa pilihan containment dan trade-off-nya?
> > - Kapan boleh mengotomasi respons?
> > - Bagaimana mendesain kontrol berlapis untuk patient analytics?
> > - Apa limitasi tiap kontrol?
> > - Seperti apa continuous assurance loop?
> >
> > ## Reference Points
> >
> > - IF5161 — W11 Deployment and Runtime Security (Pages 37-44)
>
> > ### Pilihan Containment
> >
> > Containment harus mengurangi kapabilitas attacker **tanpa menimbulkan kerusakan tak terkendali**:
> >
> > - quarantine/stop workload (ingat controller membuat pengganti);
> > - tolak akses dan batalkan credential (ingat token expiry);
> > - blok egress atau isolasi namespace;
> > - **cordon** hanya membatasi scheduling baru, isolasi dan forensik dilakukan terpisah;
> > - rollback konfigurasi atau promosikan revisi known-good.
> >
> > **Hapus langsung bisa menghancurkan evidence; menunda bisa memperluas dampak.**
> >
> > ### Heuristik Keputusan
> >
> > | Kondisi | Tindakan |
> > |---|---|
> > | confidence tinggi, harm berat | containment proporsional dengan cepat |
> > | evidence belum pasti | enrich dan eskalasi cepat, pakai safeguard terbatas yang pre-authorized |
> > | sebelum aksi disruptif | nilai dampak layanan, reversibility, blast radius |
> >
> > Nilai confidence dan harm **terpisah** dari risiko aksi. Otoritas otomasi harus **lebih sempit** daripada visibilitas deteksi (ini heuristik pengajar, bukan matriks standar).
> >
> > ### Kasus: Patient Analytics di Shared Cluster
> >
> > | Claim | Enforcement |
> > |---|---|
> > | hanya digest disetujui dan konfigurasi hardened | admission verifier: artifact evidence, security context, coverage |
> > | hanya workload analytics boleh minta dataset | credential pendek umur ber-audience |
> > | hanya jalur data/telemetry disetujui | network dan service authorization sesuai call graph |
> > | secret minimum | policy secret store per workload |
> > | cegah aksi terlarang, deteksi shell/install | batasi execution path, korelasikan sinyal runtime, identity, network, audit |
> > | isolate dan tangani credential | containment proporsional, capture evidence, remediasi sebelum rebuild tepercaya |
> >
> > **Tidak ada satu lapisan yang dianggap bukti universal.**
> >
> > ### Evidence dan Residual Risk
> >
> > | Kontrol | Evidence | Limitasi |
> > |---|---|---|
> > | Admission | decision log | policy/webhook terkompromi |
> > | Identity | issuance dan authorization log | proses sah terkompromi |
> > | Network | policy terpasang, flow log | penyalahgunaan channel yang diizinkan |
> > | Isolation | runtime config, sensor event | zero-day kernel/runtime |
> > | Response | action record, timeline | evidence hilang, dampak bisnis |
> >
> > Selalu nyatakan **apa yang masih mungkin terjadi walau kontrol berhasil**.
> >
> > ### Continuous Assurance Loop
> >
> > ```mermaid
> > flowchart LR
> >     B["Build artifact tepercaya"] --> A["Authorize deployment state"] --> I["Issue identity &amp; secret terbatas"]
> >     I --> E["Enforce komunikasi &amp; isolasi"] --> O["Observe &amp; detect"] --> L["Contain, learn, update"]
> >     L --> B
> > ```
> >
> > Lima pernyataan penutup: signed artifact bukan bukti deployment aman; admission bukan pemantau perilaku; identity/secret/network/isolation membatasi authority; evidence runtime harus beratribusi dan terlindungi; **exception dan response action adalah keputusan keamanan**.

> [!cornell] #### Summary
>
> Containment dipilih dengan menimbang **confidence, harm, reversibility, dan evidence**. Desain patient analytics memakai kontrol berlapis yang masing-masing punya evidence dan limitasi, dan seluruhnya membentuk **loop** di mana temuan runtime memperbaiki keputusan release berikutnya.

> [!ad-libitum]- Additional Information
>
> #### Forensik Container
> Sebelum menghapus pod: simpan log, `kubectl debug` dengan ephemeral container, snapshot disk node, dan export audit log. Ubah label pod agar lepas dari Service dan controller tanpa mematikannya.
>
> #### Latihan Kelompok
> Pilih satu sistem, gambar transisi artifact ke runtime, tulis tiga claim, tempatkan kontrol preventif, detektif, responsif, sebut producer dan verifier evidence, serta satu bypass dan pemilik residual risk.
>
> #### Bacaan Lanjutan
> - NIST SP 800-61 Rev. 3
> - NIST SP 800-190 Secs. 4.4
