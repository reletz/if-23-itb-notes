---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4033 Keamanan Siber]]

> [!cornell] ISO 27002 2022 - Struktur, Atribut, dan Kontrol Relevan
>
> > ## Questions/Cues
> >
> > - Apa beda ISO 27001 dan 27002?
> > - Bagaimana 93 kontrol dikelompokkan dan apa yang baru di 2022?
> > - Atribut apa yang bisa dipakai menyaring kontrol?
> > - Kontrol mana yang relevan untuk tiap topik kuliah?
> > - Bagaimana menjawab soal "kontrol apa" agar bernilai penuh?
> >
> > ## Reference Points
> >
> > - IF4033 — Rangkuman Cyber Security (Pages 39-41)
>
> > ### 27001 vs 27002
> >
> > | | ISO/IEC 27001 | ISO/IEC 27002 |
> > |---|---|---|
> > | Sifat | **Requirement**, bisa disertifikasi | **Guidance**, tidak disertifikasi |
> > | Isi | Klausul 4–10 + Annex A (93 kontrol, satu kalimat per kontrol) | Penjelasan tiap kontrol: tujuan, panduan implementasi, informasi lain |
> > | Dipakai untuk | Membangun dan mengaudit ISMS | Memilih dan mengimplementasikan kontrol |
> >
> > Dosen tidak mewajibkan hafal nomor. Yang penting menyebut kontrol yang relevan dan menjelaskan **mekanismenya di kasus**.
> >
> > ### Struktur 93 Kontrol
> >
> > | Tema | Nomor | Jumlah | Contoh |
> > |---|---|---|---|
> > | Organizational | 5.1–5.37 | 37 | Policy, threat intelligence, asset, access control, supplier, incident, continuity, compliance |
> > | People | 6.1–6.8 | 8 | Screening, awareness, remote working, event reporting |
> > | Physical | 7.1–7.14 | 14 | Perimeter, entry, monitoring fisik, kabel, peralatan |
> > | Technological | 8.1–8.34 | 34 | Endpoint, privileged access, malware, vuln management, backup, logging, network, crypto, secure dev |
> >
> > **11 kontrol baru 2022**: 5.7 Threat intelligence, 5.23 Cloud services, 5.30 ICT readiness for BC, 7.4 Physical security monitoring, 8.9 Configuration management, 8.10 Information deletion, 8.11 Data masking, 8.12 Data leakage prevention, 8.16 Monitoring activities, 8.23 Web filtering, 8.28 Secure coding.
> >
> > ### Atribut Kontrol
> >
> > | Atribut | Nilai |
> > |---|---|
> > | Control type | Preventive, Detective, Corrective |
> > | Information security properties | Confidentiality, Integrity, Availability |
> > | Cybersecurity concepts | Identify, Protect, Detect, Respond, Recover (selaras NIST CSF) |
> > | Operational capabilities | Governance, asset mgmt, info protection, HR, physical, system & network, application, secure config, IAM, threat & vuln mgmt, continuity, supplier, legal & compliance, event mgmt, assurance |
> > | Security domains | Governance & ecosystem, Protection, Defence, Resilience |
> >
> > Berguna saat ditanya misalnya "kontrol **detektif** untuk **integrity**".
> >
> > ### Kontrol per Topik Kuliah
> >
> > | Topik | Kontrol | Mekanisme |
> > |---|---|---|
> > | Threat intel | 5.7 | Kumpulkan, analisis, pakai info ancaman |
> > | Aset dan SBOM | 5.9 Inventory | Inventaris aset termasuk software/versi |
> > | Klasifikasi data | 5.12, 5.13 | Klasifikasi dan label |
> > | Access control | 5.15–5.18, 8.2, 8.3, 8.5 | RBAC/ABAC, least privilege, MFA, review hak |
> > | Pemisahan tugas | 5.3 | Hak yang konflik dipisah |
> > | Supplier dan supply chain | 5.19–5.23, 6.6, 7.5, 7.8, 7.11 | Klausul kontrak, monitoring vendor, hardware dan fasilitas |
> > | Insiden | 5.24–5.28 | Planning, assessment, response, learning, evidence |
> > | Continuity | 5.29, 5.30, 8.13, 8.14 | BIA, RPO/RTO, backup + uji restore, redundancy |
> > | Hukum dan privasi | 5.31, 5.34 | PDP, retensi pajak |
> > | Assurance | 5.35, 5.36 | Review independen, cek kepatuhan |
> > | People | 6.3, 6.7, 6.8 | Phishing simulation, remote working, pelaporan |
> > | Endpoint dan malware | 8.1, 8.7 | EDR, aturan device boleh terhubung |
> > | Vulnerability | 8.8, 8.9 | Patch, virtual patch, hardening |
> > | Data protection | 8.10–8.12 | Penghapusan, masking, DLP |
> > | Monitoring | 8.15–8.17 | Logging, monitoring, clock sync |
> > | LotL | 8.18 | Batasi privileged utility |
> > | Network | 8.20–8.23 | Segmentasi, egress filtering, DNS control, web filtering |
> > | Kriptografi | 8.24 | Algoritma, key size, mode, rotasi |
> > | Secure dev dan AI | 8.25–8.32 | SDLC, requirement, arsitektur, coding, testing, outsourced dev, pemisahan environment, change management |
> >
> > ### Cara Menjawab Soal "Kontrol Apa"
> >
> > 1. **Nama kontrol** (nomor tidak wajib).
> > 2. **Mekanismenya**, bukan cuma keyword "WAF" atau "MFA".
> > 3. **Dipasang di mana** (boundary/komponen di kasus).
> > 4. **Serangan/tahap apa** yang dihentikan (kill chain/ATT&CK).
> > 5. **Rujuk fakta kasus** ("karena disebutkan ...").
> >
> > - Lemah: "Pakai WAF dan MFA."
> > - Kuat: "**8.5 Secure authentication**: MFA berbasis TOTP untuk login admin portal pembayaran (di kasus, akun admin diambil alih lewat password bocor). Ini memutus initial access teknik *Valid Accounts*. Ditambah **8.16 Monitoring**: alert login admin dari lokasi baru dikonfirmasi SOC maksimal 15 menit."

> [!cornell] #### Summary
>
> **ISO 27001** adalah persyaratan ISMS yang bisa disertifikasi, **27002** panduan kontrolnya. 93 kontrol dibagi **Organizational (37), People (8), Physical (14), Technological (34)**, dengan lima atribut untuk menyaring. Jawaban "kontrol apa" harus menyebut **mekanisme, lokasi, serangan yang diputus, dan fakta kasus**.

> [!ad-libitum]- Additional Information
>
> #### Catatan Terkait
> [[Kerangka Countermeasure - NIST CSF dan ISO 27002]].
>
> #### NIST CSF 2.0
> Menambahkan fungsi **Govern** di samping Identify, Protect, Detect, Respond, Recover. Atribut ISO 27002:2022 masih mengikuti lima fungsi lama.
>
> #### Proyek Eksplorasi Mandiri
> 1. Latih tiga jawaban format lima butir untuk kasus UniNus: satu preventive, satu detective, satu corrective.
>
> #### Bacaan Lanjutan
> - ISO/IEC 27002:2022, Annex A (tabel atribut).
