---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4033 Keamanan Siber]]

> [!cornell] Strategi Backup, 3-2-1-1-0, dan Data Pribadi
>
> > ## Questions/Cues
> >
> > - Apa beda full, differential, incremental, dan reverse incremental?
> > - Apa arti tiap angka pada aturan 3-2-1-1-0?
> > - Elemen mana yang menyelamatkan dari skenario apa?
> > - Aset cloud native apa saja yang harus di-backup selain database?
> > - Apa dilema data pribadi di dalam backup?
> >
> > ## Reference Points
> >
> > - IF4033 — Rangkuman Cyber Security (Pages 18, 19, 21)
>
> > ### Jenis Backup
> >
> > | Jenis | Yang di-backup | Storage | Restore |
> > |---|---|---|---|
> > | **Full** | Semuanya setiap kali | Tinggi | Paling cepat |
> > | **Differential** | Perubahan sejak **full** terakhir | Sedang | Sedang (full + 1) |
> > | **Incremental** | Perubahan sejak **backup** terakhir | Rendah | Paling lambat (replay rantai) |
> > | **Reverse incremental** | Versi terbaru utuh, versi lama disimpan sebagai selisih mundur | Rendah | Cepat untuk versi terbaru |
> >
> > ```mermaid
> > flowchart LR
> >     F["Minggu: Full"] --> I1["Senin: inc"] --> I2["Selasa: inc"] --> I3["..."] --> I6["Sabtu: inc"]
> > ```
> >
> > - Praktik umum: **full mingguan + incremental harian** (maksimal replay 6 incremental), kompromi antara storage dan kecepatan restore.
> > - **Satu incremental rusak, rantai sesudahnya ikut rusak**.
> > - Retention sesuai kebutuhan: operasional sekitar 1 bulan, keuangan bisa 10 tahun (mingguan selama 10 tahun = 520 salinan). Ada skema rotasi hierarkis harian/mingguan/bulanan.
> >
> > ### Aturan 3-2-1-1-0
> >
> > | Angka | Arti |
> > |---|---|
> > | **3** | Total tiga salinan data |
> > | **2** | Dua jenis media berbeda |
> > | **1** | Satu salinan **offsite** (lokasi geografis lain) |
> > | **1** | Satu salinan **offline atau immutable** |
> > | **0** | Nol error: semua salinan diverifikasi lewat **automated restore testing** |
> >
> > Dua angka terakhir adalah respons langsung terhadap **ransomware**.
> >
> > Contoh arsitektur:
> >
> > 1. Production DB di server ujian (NVMe SSD).
> > 2. Campus NAS (media berbeda, jaringan kampus sama), incremental tiap jam.
> > 3. Cloud object storage (offsite, region berbeda), sync tiap jam.
> > 4. Immutable vault dengan **S3 Object Lock** 30 hari.
> >
> > Ditambah restore test mingguan otomatis dengan verifikasi checksum dan alert saat gagal. Perhatikan bahwa hitungan salinan pada contoh ini mencakup data production.
> >
> > | Skenario | Yang menyelamatkan |
> > |---|---|
> > | Hardware failure | Tiga salinan |
> > | Bencana di site | Offsite |
> > | Ransomware oportunistik | Immutable |
> > | APT yang bersembunyi lama | Salinan offline yang **lebih tua daripada waktu infeksi** |
> >
> > - **Offsite ≠ offline**. Salinan offsite online yang sinkron tiap 2 detik ikut terenkripsi ransomware. Kadang sinkronisasi sengaja dijarangkan (misalnya tiap 2 jam).
> > - Cerita kelas: BI dan Pertamina masih merotasi tape offline secara fisik dan menariknya untuk diuji: bulanan cek keterbacaan, tiap 6–12 bulan membangun ulang sistem penuh. **Data terbaca** berbeda dengan **sistem bisa jalan** dari hasil restore.
> >
> > ### Backup Cloud Native
> >
> > Setiap aset **stateful** butuh cakupan.
> >
> > | Aset | Tool | Risiko jika terlewat |
> > |---|---|---|
> > | Kubernetes PVC | Velero | Service tidak pulih walau DB pulih |
> > | Container image registry | Replikasi Harbor, ECR cross-region | Harus rebuild dari CI/CD saat insiden |
> > | Terraform state file | Remote state + S3 versioning/Object Lock | State korup merusak infra pada apply berikutnya |
> > | CI/CD artifact | Retention policy artifact registry | Recovery harus mengunduh ulang dari internet |
> > | Versi SBOM | Disimpan bersama tiap artifact rilis | Kehilangan bukti isi build yang bersih ([[SCA, SBOM, dan SLSA]]) |
> >
> > Layanan managed (DBaaS, log cloud) ter-backup **hanya jika fiturnya diaktifkan/dibayar**.
> >
> > ### Data Pribadi di Backup
> >
> > Dilema: aturan perpajakan meminta data disimpan **10 tahun**, sedangkan **UU PDP** memberi subjek data hak meminta penghapusan. Data pribadi sering nyasar (catatan reimbursement berobat di ledger), dan redaksi di object storage, apalagi yang immutable, sulit. Arah solusinya: biasakan sistem **bekerja tanpa data pribadi sejak awal** (*data minimisation*).

> [!cornell] #### Summary
>
> **Full, differential, incremental, dan reverse incremental** menukar storage dengan kecepatan restore. **3-2-1-1-0** berarti tiga salinan, dua media, satu offsite, satu **offline/immutable**, dan nol error lewat **restore testing**. Backup cloud native mencakup **PVC, image, Terraform state, artifact, dan SBOM**. Data pribadi di backup berbenturan antara retensi hukum dan hak hapus, sehingga perlu diminimalkan sejak awal.

> [!ad-libitum]- Additional Information
>
> #### Crypto-shredding
> Enkripsi data tiap subjek dengan kunci tersendiri. Menghapus kuncinya membuat salinan di semua backup tidak terbaca, sebuah jawaban praktis atas permintaan penghapusan.
>
> #### GFS Rotation
> *Grandfather-Father-Son*: menyimpan harian (son), mingguan (father), dan bulanan (grandfather).
>
> #### Proyek Eksplorasi Mandiri
> 1. Pakai **restic** atau **Borg** dengan repositori append-only, lalu otomasikan restore test dengan checksum.
>
> #### Bacaan Lanjutan
> - AWS S3 Object Lock; Velero documentation.
> - UU No. 27 Tahun 2022 tentang Pelindungan Data Pribadi.
