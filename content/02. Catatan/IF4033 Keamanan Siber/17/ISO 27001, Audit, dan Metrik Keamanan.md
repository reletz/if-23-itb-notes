---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4033 Keamanan Siber]]

> [!cornell] ISO 27001, Audit, dan Metrik Keamanan
>
> > ## Questions/Cues
> >
> > - Apa itu ISMS dan klausul apa saja di ISO 27001?
> > - Mengapa compliance dan sertifikasi bukan jaminan keamanan?
> > - Apa tiga jenis audit?
> > - Apa beda metrik output dan outcome, dan apa definisi minimal sebuah metrik?
> > - Apa beda correction dan corrective action?
> >
> > ## Reference Points
> >
> > - IF4033 — Rangkuman Cyber Security (Pages 37-39)
>
> > ### ISO/IEC 27001 (ISMS)
> >
> > **ISMS** adalah Information Security Management System. "Sistem" di sini **socio-technical**, bukan sistem teknis.
> >
> > | Klausul | Isi |
> > |---|---|
> > | 4 | Context of the organization (konteks, pihak berkepentingan, scope) |
> > | 5 | Leadership |
> > | 6 | Planning (risk assessment, risk treatment, security objectives) |
> > | 7 | Support (resource, kompetensi, awareness, informasi terdokumentasi) |
> > | 8 | Operation |
> > | 9 | Performance evaluation (monitoring, audit internal, management review) |
> > | 10 | Improvement |
> >
> > Annex A berisi **93 kontrol**, dijelaskan rinci di [[ISO 27002 2022 - Struktur, Atribut, dan Kontrol Relevan]].
> >
> > ```mermaid
> > flowchart LR
> >     P["Plan<br/>scope, risk assessment"] --> D["Do<br/>treatment, jalankan, catat"]
> >     D --> C["Check<br/>monitor, audit, review"]
> >     C --> A["Act<br/>perbaiki"]
> >     A --> P
> > ```
> >
> > - Langkah: sepakati **scope** → risk assessment → risk treatment dan desain kontrol (pilih dari Annex A) → jalankan dan simpan **record** → check dan improve.
> > - **Security objective bisa berubah** tiap tahun karena risikonya berubah (ITB pindah sebagian ke Jatinangor; flexible working membuat IDS berbunyi saat orang bekerja jam 9 malam).
> > - Saat kena hack, yang pertama dilihat adalah **catatan dan bukti** bahwa tanggung jawab sudah dijalankan. Risk assessment diulang terjadwal, minimal setahun sekali.
> >
> > **Tiga hal yang harus diingat:**
> >
> > 1. **Compliance ≠ security**.
> > 2. **Certification ≠ guarantee**.
> > 3. Sertifikat hanya menutup **scope** yang dipilih. Organisasi besar "sudah ISO 27001" bisa saja scope-nya satu data center.
> >
> > Audit itu **sampling**, bukan inspeksi semua hal. Jika bobol setelah diaudit, tanyakan bagaimana sampling-nya.
> >
> > ### Jenis Audit
> >
> > | Jenis | Oleh |
> > |---|---|
> > | **First party** | Organisasi sendiri |
> > | **Second party** | Pihak yang berbisnis dengan kita (pelanggan mengaudit vendor) |
> > | **Third party** | Auditor independen. Provider besar (misalnya AWS) menerbitkan laporan audit yang bisa dibaca semua pelanggan agar tidak diaudit satu per satu |
> >
> > ### Metrik: Output vs Outcome
> >
> > | Output (aktivitas) | Outcome (hasil) |
> > |---|---|
> > | Jumlah alert direspons | Berapa alert ternyata insiden, berapa lama sampai dikonfirmasi |
> > | "Backup selesai" | Waktu restore aktual terhadap RTO (3 jam 59 menit dari RTO 4 jam = terlalu mepet) |
> > | Jumlah peserta training | Berapa orang kena phishing simulation |
> >
> > - **Leading indicator** (aktivitas/performance) vs **lagging indicator** (hasil).
> > - Cascade: **KRI → KPI → control metric → objective tercapai?**
> > - Jumlah deteksi IDS yang naik belum tentu baik atau buruk. Ukur rasio terhadap **baseline traffic**. Bandwidth normal tetapi deteksi turun drastis adalah **anomali** (alat mati atau penyerang canggih).
> > - Dari review muncul improvement: deteksi terlalu lambat (2 menit untuk men-tag serangan) → tambah kapasitas atau **tata ulang rule** (urutan rule mempengaruhi kinerja; tugas *detection engineer*).
> >
> > **Enam definisi minimal tiap metrik**: (1) **Owner**, (2) **Definisi**, (3) **Cara hitung** (pembilang dan penyebut menentukan arti; rata-rata harian, year-on-year), (4) **Target**, (5) **Threshold & trigger action**, (6) **Reviewer** (menilai apakah definisinya masih valid).
> >
> > Contoh: metrik "critical patch dalam N hari" untuk server ujian online. Rangkuman mencatat 3 dari 5 patch selesai dalam 40–67 hari sehingga target tidak tercapai (nilai N masih perlu dicek di slide).
> >
> > ### Dari Temuan ke Perbaikan
> >
> > ```mermaid
> > flowchart LR
> >     F["Finding"] --> C["Correction"] --> R["Root cause"] --> CA["Corrective action"] --> E["Cek efektivitas"] --> U["Update"]
> > ```
> >
> > - **Correction**: membereskan **kejadian ini** (tutup alert tertinggal, tulis mengapa terlewat).
> > - **Corrective action**: **mencegah terulang** lewat akar masalah.
> >
> > Contoh: high alert dibiarkan terbuka seminggu. Telat 1–2 hari masih bisa disebut overwhelmed, seminggu berarti tidak ada L2/supervisor yang memastikan alert ditutup. *Correction*: tutup dan dokumentasikan. *Corrective action*: L2 merekap alert yang belum dikonfirmasi tiap Senin, Rabu, Jumat; alert yang lewat batas waktu otomatis naik severity. Ubah proses dari **memadamkan api** menjadi mencegah.
> >
> > Sistem socio-technical jarang gagal karena satu kesalahan; biasanya beberapa lapis bolong bersamaan, sehingga **defense in depth** tetap perlu.

> [!cornell] #### Summary
>
> **ISO 27001** mengatur ISMS lewat klausul 4–10 dan siklus **PDCA**, dengan 93 kontrol Annex A. **Compliance dan sertifikat bukan jaminan**, terbatas scope dan sampling. Audit bisa first, second, atau third party. Metrik mengutamakan **outcome** dengan enam definisi, dan temuan ditangani dengan **correction** serta **corrective action** atas akar masalah.

> [!ad-libitum]- Additional Information
>
> #### SoA
> **Statement of Applicability** mencatat tiap kontrol Annex A: dipakai atau tidak, alasannya, dan status implementasinya. Auditor memakainya sebagai peta.
>
> #### Teknik 5 Whys
> Tanyakan "mengapa" berulang sampai ke penyebab proses, bukan berhenti di "operator lupa".
>
> #### Proyek Eksplorasi Mandiri
> 1. Definisikan lengkap (enam butir) metrik "waktu konfirmasi high alert".
>
> #### Bacaan Lanjutan
> - ISO/IEC 27004 (monitoring dan pengukuran); NIST SP 800-55.
