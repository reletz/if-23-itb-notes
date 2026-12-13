---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4033 Keamanan Siber]]

> [!cornell] Governance, Assurance, dan Three Lines Model
>
> > ## Questions/Cues
> >
> > - Mengapa engineering saja tidak cukup?
> > - Apa yang gagal pada kasus Target dan kasus sejenis?
> > - Apa beda security, resilience, assurance, management, dan governance?
> > - Apa lima pertanyaan governance?
> > - Apa isi three lines model?
> >
> > ## Reference Points
> >
> > - IF4033 — Rangkuman Cyber Security (Pages 36-37)
>
> > ### Engineering Saja Tidak Cukup
> >
> > - **Development**: proses besar membangun software.
> > - **Construction**: tahap membangun/ngoding di dalam development.
> > - **Implementation**: menaruh software ke konteks organisasi setelah development.
> >
> > Pertemuan awal fokus pada **plan** dan **do** (desain kontrol). Pertanyaan berikutnya: apakah kontrol benar-benar **berjalan, dan terus berjalan**?
> >
> > ### Kasus Target (2013)
> >
> > ```mermaid
> > flowchart LR
> >     A["Pasang malware<br/>detection tool"] --> B["Lulus PCI DSS"]
> >     B --> C["Masuk lewat<br/>vendor HVAC"]
> >     C --> D["Alert muncul<br/>tidak direspons"]
> >     D --> E["Data kartu bocor<br/>diberi tahu pihak luar"]
> > ```
> >
> > Yang memberi tahu justru pihak luar (Department of Justice). Tool jalan, orang ada, proses (karena PCI DSS) seharusnya ada, tetapi **eksekusi proses tidak diawasi**: kegagalan **governance**. Masalah tambahan: akses vendor dan flat network.
> >
> > | Kasus | Yang gagal |
> > |---|---|
> > | Target 2013 | Alert tidak direspons, flat network, akses vendor |
> > | Equifax 2017 | Ada scanning dan patch policy, tetapi patch terlewat dan ada blind spot monitoring |
> > | GitLab 2017 | Lima mekanisme backup, tidak ada yang diverifikasi |
> > | Change Healthcare 2024 | Sudah pakai MFA, tetapi remote access legacy tidak |
> >
> > Pola bersama: **kontrolnya ada di atas kertas**, tidak ada yang memastikan ia bekerja di semua tempat.
> >
> > ### Management vs Governance
> >
> > - **Management**: *plan and control* ("you cannot control what you cannot measure").
> > - **Governance**: *managing the management*, memastikan manajemen menjalankan yang ditetapkan.
> >
> > Analogi kelas: mencapai takhta urusan manajemen, mempertahankannya urusan governance.
> >
> > | Konsep | Pertanyaan |
> > |---|---|
> > | **Security** | Bagaimana melindungi informasi? |
> > | **Resilience** | Kalau kena, seberapa cepat bangkit? |
> > | **Assurance** | Bagaimana menjamin aman itu bukan sekali saja tetapi terus-menerus, dan kalau jeblok segera kembali? |
> >
> > ### Lima Pertanyaan Governance / Assurance
> >
> > 1. **Who decides and who is accountable?** Bisa orang berbeda; pimpinan yang dipanggil polisi duluan.
> > 2. **Risk apa yang diterima dan siapa mencatatnya** (*risk decision on record*)? Contoh: tim butuh budget 25, diberi 20, lalu kebobolan. Siapa bertanggung jawab tergantung struktur (dalam konteks PDP bisa **pengendali data**).
> > 3. **Compliance**: patuh kepada siapa? Regulator, user, supplier, induk/anak perusahaan.
> > 4. **Assurance**: siapa yang mengonfirmasi secara **independen**?
> > 5. **Improvement**: siapa memastikan perbaikan benar-benar terjadi?
> >
> > **Evidence harus konklusif.** Diagram network hanya bukti **desain** (misalnya bernilai 60/100). Agar konklusif perlu bukti **operasi**: konfigurasi aktual, hasil uji, access matrix, sampling akses nyata.
> >
> > ### Three Lines Model
> >
> > | Line | Peran | Contoh |
> > |---|---|---|
> > | **First** | Pelaksana dan pemilik kontrol | IT Ops, DevOps, SOC |
> > | **Second** | Policy dan pemantauan risiko | CISO, risk, compliance |
> > | **Third** | Assurance **independen** atas compliance, risk, governance | Internal audit |
> >
> > Lulusan teknik yang bisa **menerjemahkan risiko teknis ke bahasa bisnis (uang)** sangat dibutuhkan di line 2 dan 3. ITB dan BSI sama-sama kena LockBit, tetapi kerugian bisnisnya sangat berbeda.

> [!cornell] #### Summary
>
> Kontrol yang dipasang belum tentu **bekerja**, seperti pada **Target 2013**. **Governance** mengelola manajemen: menetapkan pengambil keputusan, akuntabilitas, risiko yang diterima, compliance, assurance, dan improvement. **Evidence operasi** lebih kuat daripada diagram desain. **Three lines model** memisahkan pelaksana, pengawas risiko, dan auditor independen.

> [!ad-libitum]- Additional Information
>
> #### Akuntabel vs Responsible
> Matriks **RACI** membedakan *Responsible* (mengerjakan) dan *Accountable* (menanggung hasil, hanya satu orang).
>
> #### COBIT
> Kerangka tata kelola TI yang secara eksplisit memisahkan domain governance (*Evaluate, Direct, Monitor*) dari management.
>
> #### Proyek Eksplorasi Mandiri
> 1. Untuk insiden Change Healthcare, jawab kelima pertanyaan governance.
>
> #### Bacaan Lanjutan
> - The IIA, *Three Lines Model* (2020).
