---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4033 Keamanan Siber]]

> [!cornell] Business Impact Analysis, RPO, RTO, dan MTD
>
> > ## Questions/Cues
> >
> > - Apa saja langkah BIA dan pertanyaan yang dijawabnya?
> > - Bagaimana criticality diskor, dan mengapa ia kontekstual?
> > - Apa beda RPO, RTO, MTD, dan MTTR?
> > - Aturan praktis apa untuk menentukan RTO dan interval backup?
> > - Bagaimana memetakan RTO/RPO ke recovery tier?
> >
> > ## Reference Points
> >
> > - IF4033 — Rangkuman Cyber Security (Pages 16-18)
>
> > ### Business Impact Analysis
> >
> > **BIA** adalah proses sistematis untuk menentukan fungsi/sistem mana yang kritis, dampak disrupsinya, dan seberapa cepat harus pulih: *"What breaks, how badly, and how quickly do we need it back?"*
> >
> > ```mermaid
> > flowchart LR
> >     A["Identifikasi fungsi bisnis"] --> B["Petakan sistem IT<br/>ke fungsi"]
> >     B --> C["Skor criticality<br/>finansial, reputasi, regulasi"]
> >     C --> D["Tentukan MTD"]
> >     D --> E["Turunkan RTO dan RPO"]
> > ```
> >
> > | Skor | Dampak finansial | Operasional | Regulasi |
> > |---|---|---|---|
> > | 5 | > Rp1 M/jam | Operasi inti berhenti | Pelanggaran regulasi |
> > | 4 | Rp100 jt – 1 M/jam | Fungsi utama terganggu | Berisiko melanggar |
> > | 3 | Rp10–100 jt/jam | Degradasi sedang | Gap kecil |
> > | 2 | Rp1–10 jt/jam | Hanya merepotkan | Tidak ada |
> > | 1 | < Rp1 jt/jam | Dapat diabaikan | Tidak ada |
> >
> > **Criticality ≠ value**. Dampak operasional biasanya di-*proxy* ke finansial; reputasi sulit dikuantifikasi, cukup ditandai.
> >
> > ### Criticality itu Kontekstual
> >
> > | Sistem universitas | Periode ujian | Di luar ujian |
> > |---|---|---|
> > | SIUS Ujian (online exam) | Critical (5) | Medium (2) |
> > | LMS / course portal | High (4) | Medium (3) |
> > | AI research platform | High (4) | High (4) |
> > | Financial system | Medium (3) | Medium (3) |
> > | Library catalog | Low (1) | Low (1) |
> >
> > Contoh lain: payroll tegang tanggal 27–1, santai tanggal 2–22; rekonsiliasi bank kritis saat settlement malam.
> >
> > ### Dependency Mapping
> >
> > ```mermaid
> > flowchart LR
> >     U["Browser + Auth/SSO"] --> F["Frontend Node.js"] --> E["Exam Engine API Python"]
> >     E --> P[("PostgreSQL")] --> N["Campus NAS backup"]
> >     E --> M[("Answer Storage MinIO")] --> O["Cloud object storage"]
> > ```
> >
> > Dari graf terlihat komponen mana yang jika mati menjatuhkan semuanya (**single point of failure**). Komponen "kecil" seperti firewall bisa kritis karena semua bergantung padanya (cerita kelas: firewall bank ada di peringkat sekitar 11 daftar aset, lalu overload dan down 18 jam).
> >
> > ### Empat Time Objective
> >
> > | Metrik | Pertanyaan | Ditetapkan oleh |
> > |---|---|---|
> > | **RPO** (Recovery Point Objective) | Berapa banyak data sanggup hilang? | Bisnis + IT |
> > | **RTO** (Recovery Time Objective) | Berapa cepat sistem harus jalan lagi? | Bisnis + IT |
> > | **MTD** (Maximum Tolerable Downtime) | Berapa lama sebelum bisnis tidak bisa bertahan? | Bisnis |
> > | **MTTR** (Mean Time to Recover) | Berapa lama recovery sebenarnya? | IT, diukur |
> >
> > **Worked example**: SIUS Ujian gagal pukul 10:00 saat ujian 90 menit.
> >
> > - RPO 15 menit → data dipulihkan setidaknya sampai kondisi 09:45.
> > - RTO 2 jam → sistem jalan paling lambat 12:00.
> > - MTD 4 jam → batas absolut 14:00.
> >
> > Syaratnya **RTO ≤ MTD** dan **MTTR ≤ RTO**. Jika tidak, rencananya fiksi.
> >
> > ### Aturan Praktis
> >
> > - **RTO ≈ 50–80% MTD** agar ada ruang (seperti SLO yang lebih ketat daripada SLA). MTD 3 jam → RTO 1,5–2 jam. Saat latihan targetkan lebih agresif (50–60%) karena latihan lebih "sintetik".
> > - **Interval backup ≈ ½ RPO**. Toleransi hilang 6 jam → backup tiap 3 jam, supaya satu backup gagal masih ada cadangan.
> > - Satu aset dipakai banyak fungsi → ambil **MTD terkecil**, lalu korting sekitar 80%. **Jangan dirata-rata**. Laptop untuk mengajar (MTD 1 jam) dan mengetik (MTD 2 jam) memakai 1 jam sebagai dasar.
> >
> > ### Recovery Tier
> >
> > | Tier | RTO | RPO | Arsitektur | Biaya |
> > |---|---|---|---|---|
> > | **Hot standby** | Detik–menit | Detik | Active-active, replikasi sinkron | Paling mahal |
> > | **Warm standby** | Menit–jam | Menit–jam | Active-passive, replikasi asinkron | Mahal |
> > | **Cold standby** | Jam–hari | Jam–hari | Backup, provisioning saat dibutuhkan | Sedang |
> > | **Backup only** | Hari | Hari | Restore dari arsip | Murah |
> >
> > Makin kecil RTO/RPO, makin mahal. **Output BIA adalah bukti yang membenarkan biaya** itu. Untuk cluster, konsensus membutuhkan mayoritas (50% + 1), sehingga minimal **3 node** agar tahan satu kegagalan.

> [!cornell] #### Summary
>
> **BIA** memetakan fungsi bisnis ke sistem, menskor criticality yang **bergantung konteks waktu**, lalu menurunkan **MTD, RTO, dan RPO**. **MTTR** adalah hasil ukur yang harus ≤ RTO ≤ MTD. Aturan praktis: RTO 50–80% MTD, interval backup ½ RPO, aset bersama memakai MTD terkecil. Target itu menentukan **recovery tier** (hot, warm, cold, backup only).

> [!ad-libitum]- Additional Information
>
> #### Work Recovery Time
> Literatur BCM menambahkan **WRT**: waktu verifikasi data dan pemulihan proses setelah sistem menyala. Hubungannya **RTO + WRT ≤ MTD**. Inilah alasan lain RTO tidak boleh sama dengan MTD.
>
> #### Ketersediaan "Sembilan"
> 99,9% berarti sekitar 8,8 jam downtime per tahun; 99,99% sekitar 53 menit.
>
> #### Proyek Eksplorasi Mandiri
> 1. Buat BIA untuk lima layanan kampus pada dua periode (UAS dan libur) dan bandingkan tier yang dipilih.
>
> #### Bacaan Lanjutan
> - ISO/TS 22317 (Business Impact Analysis).
