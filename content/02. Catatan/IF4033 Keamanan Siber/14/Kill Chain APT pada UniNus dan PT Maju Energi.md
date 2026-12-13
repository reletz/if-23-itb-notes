---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4033 Keamanan Siber]]

> [!cornell] Kill Chain APT pada UniNus dan PT Maju Energi
>
> > ## Questions/Cues
> >
> > - Apa yang dilakukan APT di tiap tahap kill chain pada dua kasus?
> > - Bagaimana teknik ransomware, botnet, dan APT berbeda per taktik?
> > - Kontrol apa yang memutus chain sebelum C2 terbentuk?
> > - Mengapa metodologi penting bagi yang belum berpengalaman?
> >
> > ## Reference Points
> >
> > - IF4033 — Rangkuman Cyber Security (Pages 24-26)
>
> > ### Kill Chain pada Dua Kasus
> >
> > | Tahap | Aksi attacker | UniNus | PT Maju Energi |
> > |---|---|---|---|
> > | Reconnaissance | OSINT, persiapan spear phishing | Scrape direktori staf, cari peneliti di LinkedIn | Petakan relasi vendor SCADA dari pengumuman procurement |
> > | Weaponization | Racik payload | Trojanize update plugin LMS | Racuni paket firmware sensor |
> > | Delivery | Antar payload | Update plugin di-deploy otomatis | Vendor mendorong firmware lewat kontrak maintenance |
> > | Exploitation | Eksekusi | Hook instalasi plugin menjalankan script | Update firmware menimpa control logic |
> > | Installation | Persistence | Cron job di web server | Backdoor di ladder logic PLC |
> > | C2 | Pertahankan akses | HTTPS beacon ke CDN attacker tiap 15 menit | Polling DNS frekuensi rendah, menghindari monitoring OT |
> > | Actions | Capai tujuan | Exfil data riset, pivot ke mitra kementerian | Pre-positioning disrupsi, panen kredensial |
> >
> > ### Teknik per Tipe Adversary
> >
> > | Tactic | Ransomware (LockBit) | Botnet (Emotet) | APT (Volt Typhoon) |
> > |---|---|---|---|
> > | Initial Access | T1566 massal; T1190 | T1566 massal; T1189 Drive-by | T1566.001 targeted; T1195 |
> > | Execution | T1059.001; T1204 | T1059; T1203 | T1059.001; T1047 |
> > | Persistence | T1547; T1053 | T1547 Registry run key | T1543; T1546 |
> > | Evasion | T1562 matikan AV (berisik) | T1027 Obfuscation | T1036 Masquerading; T1218 |
> > | Credential Access | T1003 (Mimikatz) | T1056 keylogger | T1552; T1558 Kerberos ticket |
> > | Lateral Movement | T1021 (cepat, berisik) | T1021 (otomatis) | T1021.002 SMB; T1550 (pelan) |
> > | C2 | T1071 (beacon cepat) | T1071 HTTP/S | T1071.004 DNS; T1573 |
> > | Impact | T1486 | T1498 DDoS | T1565; T1485 (aksi terakhir) |
> >
> > Baris *Evasion* memakai penamaan lama. Di ATT&CK v19, "matikan AV" masuk **Defense Impairment** (`T1685`, pengganti `T1562`), sedangkan `T1027`, `T1036`, `T1218` masuk **Stealth**.
> >
> > ### Latihan: Memutus Chain
> >
> > Skenario: APT sudah punya C2 di web server UniNus dan sedang *staging* data riset untuk exfiltration lewat DNS tunnelling ke IP luar negeri. Kontrol apa yang bisa memutus lebih awal?
> >
> > ```mermaid
> > flowchart LR
> >     R["Recon<br/>kurangi attack surface"] --> D["Delivery<br/>SCA, update ber-signature"]
> >     D --> I["Installation<br/>process monitoring, upload noexec"]
> >     I --> C["C2 dan exfil<br/>egress filtering, DNS control"]
> >     C --> A["Actions<br/>gagal tercapai"]
> > ```
> >
> > - **Recon**: kurangi attack surface; cek lewat OSINT apakah port DB terekspos atau harus lewat aplikasi; cek apakah DNS bisa di-tunnel.
> > - **Delivery** (supply chain plugin LMS): dependency check/SBOM, update hanya dari sumber ber-signature, file upload disimpan tanpa hak eksekusi.
> > - **Installation/staging**: monitor host yang seharusnya hanya memproses data tetapi dipakai *staging*; process event logging.
> > - **C2/exfil**: **egress filtering**, firewall memaksa DNS hanya query kecil yang wajar, blok tunnelling; segmentasi (**ISO 27002 8.22**).
> >
> > Usahakan **2–3 kontrol berlapis per risiko utama**, lalu pakai investasi yang sama untuk risiko lain (WAF yang sudah dibeli sekaligus menjadi virtual patch).
> >
> > ### Metodologi sebagai Stetoskop
> >
> > Dokter senior bisa langsung menebak penyakit, sedangkan dokter baru memakai stetoskop dan tes. **Kill chain, ATT&CK, STRIDE adalah stetoskopnya.**
> >
> > **OSINT dan occupational hazard**: attacker bisa mengetahui tech stack target dari postingan karyawan ("baru dapat sertifikasi Oracle"). Orang security perlu menahan diri agar tidak memposting detail teknis kantor.

> [!cornell] #### Summary
>
> Kill chain tujuh tahap pada **UniNus** (plugin LMS) dan **PT Maju Energi** (firmware sensor) menunjukkan **defender opportunity** di tiap tahap. APT memakai teknik yang lebih pelan dan stealth dibanding ransomware dan botnet. Pemutusan paling berharga: dependency check dan signature pada delivery, monitoring staging, serta **egress/DNS filtering** pada C2.

> [!ad-libitum]- Additional Information
>
> #### Catatan Terkait
> [[Cyber Kill Chain]], [[MITRE D3FEND, Kill Chain, dan Optimasi Kontrol]].
>
> #### Tips Ujian
> Jangan tertukar: **Installation** = menanam persistence; **C2** = kanal kendali; **Actions on Objectives** = tujuan akhir tercapai.
>
> #### Keterbatasan Kill Chain
> Model linear kurang menangkap aktivitas setelah masuk (lateral movement berulang) dan insider. **Unified Kill Chain** memperluasnya.
>
> #### Proyek Eksplorasi Mandiri
> 1. Turunkan kill chain untuk skenario APT kedua pada PT Maju Energi lewat integrator SCADA.
