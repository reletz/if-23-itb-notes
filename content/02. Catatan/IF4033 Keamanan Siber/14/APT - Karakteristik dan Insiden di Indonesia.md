---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4033 Keamanan Siber]]

> [!cornell] APT - Karakteristik dan Insiden di Indonesia
>
> > ## Questions/Cues
> >
> > - Apa yang membedakan APT dari ransomware dan botnet?
> > - Mengapa organisasi seperti universitas dan perusahaan energi ditarget?
> > - Insiden besar apa yang pernah terjadi di Indonesia dan regional?
> > - Apakah PDNS 2 termasuk APT?
> > - Grup APT mana yang relevan bagi Indonesia?
> >
> > ## Reference Points
> >
> > - IF4033 — Rangkuman Cyber Security (Pages 22-24)
>
> > ### Dua Running Example
> >
> > | Universitas Nusantara (UniNus) | PT Maju Energi |
> > |---|---|
> > | Universitas negeri menengah, 35.000 mahasiswa, 3.000 staf | Perusahaan energi nasional (upstream migas) |
> > | Dua pusat riset berhibah pemerintah | Diatur SKK Migas dan BSSN |
> > | Student portal dan LMS baru di cloud | OT/SCADA mengelola operasi lapangan |
> > | Audit ISO 27001 wajib tahun depan | Campuran legacy on-prem + Azure |
> > | | Procurement terpusat untuk 40+ vendor field site |
> >
> > Suatu sistem menjadi **IIV (Infrastruktur Informasi Vital)** karena **sektornya** kritis (energi, migas, listrik), bukan karena sistemnya sendiri.
> >
> > ### APT vs Ransomware vs Botnet
> >
> > | Dimensi | Ransomware | Botnet | APT |
> > |---|---|---|---|
> > | Targeting | Oportunistik, phishing massal | Oportunistik, exploit kit | **Spesifik**, organisasinya dipilih |
> > | Operator | Mostly otomatis setelah deploy | Otomatis + manusia untuk tasking | Manusia, sering 24/7 |
> > | Dwell time | Jam–hari | Minggu–bulan (pasif) | **Bulan–tahun** (aktif) |
> > | Tujuan | Uang cepat | DDoS-for-hire, spam, curi kredensial | Intelijen, sabotase, pre-positioning |
> > | Stealth | Rendah (ransom note adalah produknya) | Sedang | **Sangat tinggi**: terdeteksi = misi gagal |
> > | Tools | Custom implant + builder bocoran | Infra C2 dan implant umum | Custom implant dan LotL |
> > | Korban diriset? | Tidak | Tidak | Ya, mendalam |
> > | Dana | Criminal group | Criminal group | Negara / state-sponsored |
> > | Contoh | BSI (2023), PDNS 2 (2024) | Varian Mirai terhadap Telkom (2016) | Volt Typhoon di sektor energi |
> >
> > Karena targeted, kita **tidak bisa belajar dari korban lain**: IoC dari luar kurang berguna, dan APT dirancang menghindari kontrol perimeter.
> >
> > ### Mengapa Mereka Ditarget
> >
> > - **UniNus**: data riset bernilai strategis (material pertahanan, genomik, rare earth); PII 35.000 identitas; **batu loncatan** karena dipercaya mitra riset pemerintah; budget security lemah dibanding nilai datanya.
> > - **PT Maju Energi**: pre-positioning di infrastruktur energi; kredensial OT/SCADA untuk sabotase kelak; data forecast produksi dan cadangan (intelijen ekonomi); jalur lateral movement IT → OT.
> >
> > ### Insiden Profil Tinggi
> >
> > | Tahun | Insiden | Tipe | Dampak |
> > |---|---|---|---|
> > | 2023 | BSI | Ransomware (LockBit 3.0) | 13 juta nasabah; ATM offline berhari-hari |
> > | 2021 | BPJS Kesehatan | Data breach + exfiltration | 279 juta record muncul di RaidForums |
> > | 2024 | PDNS 2 | Ransomware (Brain Cipher) | 282 instansi terganggu; imigrasi, KIP Kuliah |
> > | 2021 | BRI Life | Kebocoran data | 2 juta data pemegang polis dijual di dark web |
> > | 2016– | Mirai / varian IoT | Botnet | DDoS berulang ke infrastruktur ISP |
> > | 2023–24 | Volt Typhoon | APT pre-positioning | Sektor energi/telekom |
> > | 2021 | SolarWinds / SUNBURST | APT supply chain | Instansi Indonesia disebut ada di range IP terdampak |
> >
> > **Koreksi:** rangkuman menulis BRI Life terjadi 2022 sebagai "insider". Kebocoran itu ramai diberitakan pada **2021**, dan keterlibatan orang dalam sebaiknya tidak dinyatakan sebagai fakta.
> >
> > ### Deep Dive: PDNS 2, APT atau Bukan?
> >
> > Target: Pusat Data Nasional Sementara 2 di Surabaya. Pelaku Brain Cipher (varian LockBit 3.0). Tebusan USD 8 juta ditolak pemerintah, lalu pelaku merilis kunci gratis.
> >
> > **Koreksi:** slide menyebut entry vector "update Windows Defender / kerentanan ESXi (CVE-2024-21412)". `CVE-2024-21412` sebenarnya **SmartScreen security feature bypass** pada file Internet Shortcut Windows, bukan celah ESXi. Jangan mengutip nomor itu sebagai celah ESXi.
> >
> > | Karakteristik | PDNS 2 | Profil APT | Cocok? |
> > |---|---|---|---|
> > | Targeting | Aset nasional, tetapi kelas oportunistik | Spesifik, diriset | Parsial |
> > | Operator | Otomatis + manusia untuk negosiasi | Manusia 24/7 | Parsial |
> > | Tujuan | Uang | Spionase/sabotase | Tidak |
> > | Stealth | Rendah, tuntutan terlihat | Sangat tinggi | Tidak |
> > | Dwell time | Hari sebelum enkripsi | Bulan | Tidak |
> >
> > Kesimpulan kelas: **bukan APT** walaupun dampaknya sangat besar. APT ingin mengambil data tanpa korban pernah tahu, bukan mematikan layanan.
> >
> > ### Grup APT
> >
> > | Grup | Dugaan asal | Target | Kaitan Indonesia/regional |
> > |---|---|---|---|
> > | Volt Typhoon | Tiongkok | Infrastruktur kritis, pre-positioning | Energi, telekom, pelabuhan |
> > | APT29 / Cozy Bear | Rusia (SVR) | Pemerintah, cloud, supply chain | SolarWinds SUNBURST (2021) |
> > | Lazarus Group | Korea Utara | Pencurian finansial, pertahanan | Crypto exchange di SEA |
> > | APT41 | Tiongkok | Spionase + kejahatan finansial | Intrusi telko ASEAN |
> > | TA505 / Cl0p | Kriminal berafiliasi Rusia | Keuangan, kesehatan | Disebut overlap infrastruktur dengan kasus BSI |
> >
> > Catatan: atribusi bersifat **dugaan**. Slide menyatakan advisory CISA AA24-038A mencakup energi/telekom SEA, tetapi advisory itu berfokus pada infrastruktur kritis **Amerika Serikat**. TA505/Cl0p adalah kriminal finansial, bukan APT negara dalam arti ketat.

> [!cornell] #### Summary
>
> **APT** berbeda dari ransomware dan botnet: **targeted**, dioperasikan manusia, dwell time panjang, sangat stealth, dan umumnya disokong negara. UniNus dan PT Maju Energi ditarget karena data, posisi sebagai batu loncatan, dan nilai OT. **PDNS 2** berdampak besar tetapi **bukan APT** karena motifnya uang dan tidak stealth.

> [!ad-libitum]- Additional Information
>
> #### Membaca Atribusi dengan Hati-hati
> Vendor berbeda memberi nama berbeda untuk kelompok yang sama, dan infrastruktur bisa dipinjam atau dipalsukan (*false flag*). Cantumkan tingkat keyakinan.
>
> #### Proyek Eksplorasi Mandiri
> 1. Isi tabel kecocokan APT seperti PDNS 2 untuk insiden BSI, lalu pertahankan kesimpulannya.
>
> #### Bacaan Lanjutan
> - attack.mitre.org/groups
> - Mandiant, *M-Trends* (statistik dwell time).
