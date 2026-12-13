---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4033 Keamanan Siber]]

> [!cornell] MITRE ATT-CK, Taktik, dan Studi Volt Typhoon
>
> > ## Questions/Cues
> >
> > - Apa beda tactic, technique, dan sub-technique?
> > - Apa saja taktik Enterprise dan apa tujuan tiap taktik?
> > - Teknik apa yang relevan untuk Mobile App API?
> > - Mengapa tahap awal serangan harus diperhatikan?
> > - Apa pelajaran dari Volt Typhoon?
> >
> > ## Reference Points
> >
> > - IF4033 — Rangkuman Cyber Security (Pages 10-12)
>
> > ### Apa itu ATT&CK
> >
> > **ATT&CK** adalah knowledge base **perilaku adversary** yang dibangun dari observasi dunia nyata (*adversary playbook*).
> >
> > - **Tactic**: *why*, tujuan (misalnya Initial Access).
> > - **Technique**: *how*, cara (misalnya `T1190` Exploit Public-Facing Application).
> > - **Sub-technique**: varian (misalnya `T1059.001` PowerShell).
> >
> > Tiap technique terhubung ke **Mitigations**, **Detections**, serta **Groups & Software** yang memakainya. Ada matriks Enterprise, Mobile, dan ICS. ATT&CK menjelaskan **apa yang dilakukan adversary**, bukan apa yang harus dipasang. Cara praktis: cari "ATT&CK" + nama malware/grup (misalnya Babuk) untuk melihat TTP-nya. Satu tujuan bisa dicapai lewat banyak teknik (recon pasif atau aktif, dan seterusnya).
> >
> > ### Taktik Enterprise
> >
> > **Koreksi versi:** kuliah dan rangkuman menyebut **14 taktik**. Sejak ATT&CK v19 (April 2026), *Defense Evasion* dipecah menjadi **Stealth** (tetap `TA0005`) dan **Defense Impairment** (`TA0112`), sehingga totalnya **15**. Kalau soal mengikuti slide, sebut 14 dan beri keterangan singkat ini.
> >
> > | ID | Tactic | Tujuan adversary | Contoh teknik |
> > |---|---|---|---|
> > | TA0043 | Reconnaissance | Kumpulkan info target | OSINT, scanning, intip LinkedIn karyawan |
> > | TA0042 | Resource Development | Siapkan infra/alat | Akun, infrastruktur, solver CAPTCHA |
> > | TA0001 | Initial Access | Masuk pertama kali | T1190, T1566 Phishing, T1195 Supply Chain, T1078 |
> > | TA0002 | Execution | Jalankan kode | T1059.001 PowerShell, T1047 WMI |
> > | TA0003 | Persistence | Bertahan | T1547 Boot autostart, T1543 Service, T1053 Scheduled task |
> > | TA0004 | Privilege Escalation | Naikkan hak akses | Eksploitasi celah lokal, penyalahgunaan token |
> > | TA0005 | Stealth | Tampak seperti aktivitas normal | T1070 Indicator Removal, T1218 System Binary Proxy |
> > | TA0112 | Defense Impairment | Merusak pertahanan | Mematikan AV/logging (dulu T1562, kini `T1685`) |
> > | TA0006 | Credential Access | Curi kredensial | T1003 Credential Dumping, T1110 Brute Force, T1552 |
> > | TA0007 | Discovery | Pelajari lingkungan | T1018 Remote System Discovery, daftar share SMB |
> > | TA0008 | Lateral Movement | Pindah antar mesin | T1021 Remote Services (SMB), T1550 Pass-the-hash |
> > | TA0009 | Collection | Kumpulkan data | Data staging |
> > | TA0011 | Command and Control | Kendalikan dari luar | T1071 (HTTPS, `.004` DNS), T1090 Proxy, T1573 |
> > | TA0010 | Exfiltration | Bawa data keluar | Exfil lewat DNS atau kanal C2 |
> > | TA0040 | Impact | Merusak | T1486, T1485, T1490, T1498/T1499 DoS |
> >
> > Taktik **tidak berurutan ketat**: intrusi nyata bisa berulang (loop) dan melompat.
> >
> > ### Teknik Relevan untuk Mobile App API
> >
> > | Technique | ID | Mengapa relevan |
> > |---|---|---|
> > | Exploit Public-Facing Application | T1190 | API gateway terekspos internet |
> > | Valid Accounts | T1078 | Kredensial mahasiswa/staf dicuri |
> > | Brute Force | T1110 | Credential stuffing di login |
> > | Steal Application Access Token | T1528 | JWT dicuri |
> > | Unsecured Credentials | T1552 | Secret di kode app atau repo |
> > | Data from Cloud Storage | T1530 | Bucket salah konfigurasi |
> > | Endpoint Denial of Service | T1499 | API flooding |
> > | Application Layer Protocol | T1071 | C2 disembunyikan di HTTPS normal |
> >
> > Tidak semua kotak matriks terisi, dan tidak semua terjadi cepat. Pada kasus PDNS, initial access baru diketahui mundur sekitar dua tahun dari exfiltration (cerita kelas). Kadang kita tahu kapan penyerang masuk, tetapi tidak tahu bagaimana ia bertahan, seperti CCTV menangkap maling masuk hari Senin tetapi baru mencongkel sebulan kemudian.
> >
> > ### Mengapa Peduli Tahap Awal
> >
> > Kerugian nyata ada di tahap akhir (exfiltration, impact). Namun mencegat hanya di akhir sering *too little, too late*, dan adversary bisa mengganti teknik sedikit lalu lolos. Dengan menurunkan risiko di **setiap tahap** (recon dipersulit, initial access hanya dari lokasi tertentu), makin sedikit serangan yang sampai ke akhir.
> >
> > ### Studi Kasus: Volt Typhoon (2023/24)
> >
> > - Aktor state-sponsored yang menarget infrastruktur kritis.
> > - **Living off the Land**: memakai tool bawaan seperti `netsh`, `wmic`, `ntdsutil`, PowerShell.
> > - Hampir tanpa custom malware, sehingga pertahanan berbasis signature melihatnya sebagai aktivitas admin normal.
> > - Traffic dirutekan lewat router **SOHO** yang dikompromi supaya berbaur.
> >
> > ```mermaid
> > flowchart LR
> >     A["Initial Access<br/>T1190"] --> B["Credential Access<br/>T1003"]
> >     B --> C["Discovery<br/>T1018"]
> >     C --> D["Lateral Movement<br/>T1021"]
> >     D --> E["Stealth<br/>T1070"]
> >     E --> F["C2<br/>T1090 Proxy"]
> > ```
> >
> > **Lesson**: bertahan dengan **melarang tool** gagal jika adversary memakai tool milik kita sendiri. Bertahanlah terhadap **teknik**. Pertanyaan desain: bisakah segmentasi membatasi discovery dan lateral movement? Bisakah perubahan pada perangkat keamanan terlihat di log (firewall yang biasanya punya 2000 rule tiba-tiba tinggal 1800)?

> [!cornell] #### Summary
>
> **ATT&CK** mengatalogkan perilaku adversary sebagai **tactic** (tujuan), **technique** (cara), dan sub-technique. Versi terbaru punya **15 taktik** Enterprise setelah Defense Evasion dipecah menjadi **Stealth** dan **Defense Impairment**. Kontrol sebaiknya ada di setiap tahap. **Volt Typhoon** menunjukkan bahwa **Living off the Land** mengalahkan pertahanan berbasis signature, sehingga yang dilawan haruslah teknik.

> [!ad-libitum]- Additional Information
>
> #### ATT&CK Navigator
> Alat web untuk mewarnai matriks: teknik yang sudah terdeteksi, yang belum, dan yang dipakai grup tertentu. Berguna untuk *gap analysis*.
>
> #### Proyek Eksplorasi Mandiri
> 1. Petakan satu insiden publik ke ATT&CK Navigator, lalu tandai tahap yang tidak punya informasi.
>
> #### Bacaan Lanjutan
> - attack.mitre.org
> - CISA Advisory AA24-038A tentang Volt Typhoon.
