---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4033 Keamanan Siber]]

> [!cornell] Ransomware, Backup, dan Dwell Time APT
>
> > ## Questions/Cues
> >
> > - Apa tiga fase ransomware modern?
> > - Mengapa backup dihancurkan sebelum enkripsi?
> > - Bagaimana teknik ATT&CK tiap fase dipetakan ke D3FEND?
> > - Mengapa backup immutable tidak cukup melawan APT?
> >
> > ## Reference Points
> >
> > - IF4033 — Rangkuman Cyber Security (Pages 19-20)
>
> > ### Tiga Fase Ransomware Modern
> >
> > ```mermaid
> > flowchart LR
> >     A["1 Gain access<br/>dan lateral movement<br/>T1190, T1078"] --> B["2 Destroy backups<br/>T1490"]
> >     B --> C["3 Encrypt dan extort<br/>T1486, T1485"]
> > ```
> >
> > | Fase | Aktivitas |
> > |---|---|
> > | 1 | Foothold, lateral movement, menemukan share NAS dan service agen backup |
> > | 2 (prioritas pertama) | `vssadmin delete shadows`; stop/disable agen backup; hapus/timpa file backup di NAS lewat SMB; korupsi katalog backup |
> > | 3 | Deploy ransomware ke semua endpoint; wipe backup yang masih terjangkau |
> >
> > Penghancuran backup (`T1490`) **selalu mendahului** enkripsi (`T1486`), karena korban yang masih punya backup tidak perlu membayar. Korban sering baru sadar saat file hilang, dan ransomware modern juga bisa mengenkripsi **pelan-pelan** supaya tidak memicu alarm.
> >
> > ### Defensive Mapping
> >
> > | ATT&CK | Countermeasure | Implementasi |
> > |---|---|---|
> > | T1490 Inhibit System Recovery | Immutability + Restore (D3FEND **Restore**) | S3 Object Lock di immutable vault |
> > | T1490 Inhibit System Recovery | D3-NTF Network Traffic Filtering | Air-gap: tidak ada jalur network ke vault |
> > | T1486 Data Encrypted for Impact | D3-RF Restore File / D3-RD Restore Database | Restore dari salinan immutable |
> > | T1078 Valid Accounts | D3-MFA dan D3-UAP User Account Permissions | MFA dan hak minimum untuk akun admin backup |
> >
> > **Koreksi:** slide menulis `D3-BKPR` "Backup and Recovery". ID itu **tidak ada** di daftar teknik D3FEND saat ini; padanan resminya ada di taktik Restore (`D3-RF`, `D3-RD`, `D3-RDI`). Jika diminta di ujian, sebut mekanismenya: salinan immutable yang bisa di-restore.
> >
> > Kelas juga menekankan: **pisahkan network production dan network backup** (whitelist, filtering, segmentasi).
> >
> > ### Masalah Dwell Time APT
> >
> > 3-2-1-1-0 melindungi dari hardware failure, bencana site, dan **ransomware oportunistik** (dwell time jam–hari). Ia tidak sepenuhnya melindungi dari attacker yang sudah **6 bulan** di network. Jika APT sudah 180 hari di dalam dan retention hanya 30 hari, **setiap salinan mungkin sudah kompromi**.
> >
> > | Risiko yang tidak dilindungi immutability | Penjelasan |
> > |---|---|
> > | **Confidentiality** | Data backup dibaca diam-diam berbulan-bulan |
> > | **Integrity** | Data dikorupsi pelan-pelan sehingga semua salinan tercemar |
> > | **Persistence** | Restore memunculkan lagi backdoor penyerang |
> >
> > Respons: **retention offline lebih panjang daripada perkiraan dwell time**, dan **restore harus diuji** (jangan-jangan yang di-backup sudah terenkripsi). Untuk mengatasi persistence, bangun ulang dari sumber bersih (image dan IaC), lalu pulihkan **data saja**. Untuk confidentiality, enkripsi backup dengan kunci yang disimpan terpisah.

> [!cornell] #### Summary
>
> Ransomware modern masuk dan menyebar, **menghancurkan backup** (`T1490`), lalu mengenkripsi (`T1486`). Pertahanannya **immutable vault**, **air-gap**, segmentasi jaringan backup, dan **MFA** akun admin backup. Melawan **APT** dengan dwell time panjang, immutability tidak cukup: retention offline harus melampaui dwell time, restore diuji, dan sistem dibangun ulang dari sumber bersih.

> [!ad-libitum]- Additional Information
>
> #### Catatan Terkait
> [[Spyware, Scareware, Ransomware, dan Botnet]].
>
> #### Double Extortion
> Selain mengenkripsi, pelaku mengancam membocorkan data yang dicuri. Backup menyelamatkan availability, **bukan** confidentiality, sehingga DLP dan egress filtering tetap perlu.
>
> #### Proyek Eksplorasi Mandiri
> 1. Buat deteksi untuk `vssadmin delete shadows` dengan Sysmon dan rule Sigma di VM lab.
>
> #### Bacaan Lanjutan
> - CISA, *#StopRansomware Guide*.
