---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4033 Keamanan Siber]]

> [!cornell] Supply Chain Non-Software dan Vendor Risk
>
> > ## Questions/Cues
> >
> > - Apa empat dimensi supply chain di luar software?
> > - Mengapa MSP disebut trusted insider by design?
> > - Kontrol apa untuk tiap dimensi dan ISO 27002 mana yang terkait?
> > - Apa yang dievaluasi dalam vendor risk assessment?
> > - Siapa yang bertanggung jawab saat vendor SaaS bocor?
> >
> > ## Reference Points
> >
> > - IF4033 — Rangkuman Cyber Security (Pages 29-32)
>
> > ### Dimensi 1: Hardware
> >
> > Komponen jahat disisipkan saat manufaktur atau distribusi: implant hardware kelas negara (Equation Group), dugaan insiden Supermicro (dibantah perusahaan terkait), dan router Cisco yang dicegat lalu diberi implant menurut dokumen Snowden (2014).
> >
> > | Risiko | UniNus | PT Maju Energi |
> > |---|---|---|
> > | Perangkat palsu | Switch tiruan murah dari pasar gelap | Komponen PLC palsu di field site |
> > | Firmware ber-implant | BIOS server terinfeksi sebelum dikirim | Firmware sensor diganti saat pengiriman |
> > | Jalan pintas saat kelangkaan | Beli dari reseller tak terverifikasi | Part non-OEM supaya cepat diperbaiki |
> >
> > **Kontrol**: distributor resmi, verifikasi hash firmware saat diterima, segel tamper-evident, **HBOM**.
> >
> > ### Dimensi 2: People (kontraktor dan MSP)
> >
> > **MSP adalah trusted insider by design**: punya akses privileged ke banyak pelanggan, sehingga kompromi satu MSP sama dengan akses ke semuanya. **Kaseya VSA (2021)**: REvil menyerang platform remote management, dan sekitar 1.500 bisnis downstream terenkripsi lewat MSP mereka sendiri tanpa phishing langsung.
> >
> > | Risiko | UniNus | PT Maju Energi |
> > |---|---|---|
> > | MSP dengan hak admin | Vendor outsourcing mengelola server | Integrator SCADA punya VPN + admin ke OT |
> > | Akun kontraktor | Akun permanen kontraktor komputasi riset | Kredensial VPN permanen engineer lapangan |
> > | Akses mantan | Dosen yang pergi masih admin LMS | Akun mantan integrator belum dicabut |
> >
> > **Kontrol**: least privilege akun MSP, **MFA** untuk semua akses pihak ketiga, session recording, deprovisioning terikat tanggal akhir kontrak.
> >
> > ### Dimensi 3: Services (cloud dan SaaS)
> >
> > Setiap SaaS, cloud, dan API adalah hubungan kepercayaan; breach di layanan bersama menyebar ke semua tenant. Contoh: pull request jahat yang menyisipkan exfiltrasi secret ke workflow GitHub Actions. Sering yang bermasalah justru **konfigurasi kita sendiri**, bukan platformnya. SMS/OTP gateway yang dikompromi bisa menyebabkan **account takeover**.
> >
> > ### Dimensi 4: Facilities
> >
> > Daya, pendingin, UPS, pemadam kebakaran. **OVHcloud Strasbourg (2021)**: kebakaran data center, pelanggan tanpa backup tersebar geografis kehilangan data permanen. **Target (2013)**: dibobol lewat vendor HVAC karena jaringan flat menjembatani ke POS. Di rumah pun sama: pisahkan Wi-Fi IoT/guest.
> >
> > | Risiko | UniNus | PT Maju Energi |
> > |---|---|---|
> > | Data center tunggal | Satu gedung kampus | Telemetri 40 site di satu rak colocation |
> > | UPS | Maintenance di-outsource, kondisi baterai tidak diketahui | Inspeksi terlambat |
> > | Pendingin/daya | AC ikut kontrak gedung | Pasokan solar genset dari satu kontrak lokal |
> >
> > **Kontrol**: distribusi geografis, inspeksi independen, SLA kontraktual, DR yang sudah diuji.
> >
> > ### Mapping ke ISO 27002
> >
> > | Dimensi | Kontrol |
> > |---|---|
> > | Software | 5.21 ICT supply chain; 8.25 SDLC; 8.28 Secure coding; 8.29 Security testing |
> > | Hardware | 5.21; 7.8 Equipment siting and protection |
> > | People | 5.19 Supplier relationships; 5.22 Monitoring supplier services; 6.6 Confidentiality agreements |
> > | Services | 5.23 Cloud services; 5.20 Supplier agreements |
> > | Facilities | 7.5 Physical and environmental threats; 7.11 Supporting utilities; 5.30 ICT readiness for BC |
> >
> > (Slide menulis 8.29 sebagai "Secure coding"; judul resminya **8.28 Secure coding** dan **8.29 Security testing**.)
> >
> > ### Third-party dan Vendor Risk
> >
> > **Postur keamanan kita = kontrol kita + kontrol vendor**, karena data hidup di sistem mereka (**ISO 27002 5.19–5.22**).
> >
> > | Vendor UniNus | Yang disentuh | Risiko |
> > |---|---|---|
> > | Cloud LMS (SaaS Singapura) | Nilai, submission | Fraud akademik, breach PII |
> > | GitHub CI/CD | Source code, secret | Backdoor di setiap deployment |
> > | SMS gateway OTP | Autentikasi mahasiswa | Account takeover massal |
> > | Database perpustakaan | Akses riset | Jalur exfil lewat koneksi tepercaya |
> > | Vendor UPS | Kontinuitas daya | Padam saat ujian |
> >
> > | Vendor PT Maju Energi | Akses | Risiko |
> > |---|---|---|
> > | Firmware sensor | Update OTA ke 40 PLC | Satu kompromi → 40 site |
> > | Integrator SCADA | VPN remote, admin OT | Jalur langsung ke OT |
> > | Vendor ERP | Patch kuartalan, akses DB | Exfil data keuangan |
> > | Pemasok solar genset | Akses fisik | Disrupsi operasional |
> > | Pemasok spare PLC | Hardware pengganti | Komponen palsu/ber-implant |
> >
> > | Domain assessment | Pertanyaan kunci |
> > |---|---|
> > | Data handling | Data apa yang diproses dan klasifikasinya? |
> > | Sertifikasi | ISO 27001? SOC 2? IEC 62443 untuk OT? |
> > | Riwayat insiden | Breach tiga tahun terakhir? |
> > | Subprocessor | Dialihkan ke pihak keempat? |
> > | Access control | Akses privileged apa ke sistem kita? |
> > | Business continuity | Komitmen RTO/RPO dan sudah diuji? |
> > | Kontrak | Right to audit? SLA notifikasi breach? Kepatuhan UU PDP? |
> > | Dimensi | Vendor ini menyentuh dimensi mana? |
> >
> > Catatan kelas:
> >
> > - Vendor SaaS bocor berarti **data kita** yang bocor, dan tanggung jawab tetap di kita. Likelihood bisa sama dengan vendor, tetapi dampaknya berbeda.
> > - Analisis harus sampai: **kalau vendor gagal, saya harus apa?** (paling lemah: tetap memakai yang ada; lebih baik siapkan alternatif).
> > - Developer: dependency check dan SAST di pipeline, update hanya dari sumber ber-signature. Organisasi menjalankan **IT asset management** (laptop yang tidak update lebih dari sebulan tidak boleh terhubung).

> [!cornell] #### Summary
>
> Supply chain mencakup **hardware, people/MSP, services, dan facilities**, masing-masing dengan kontrol sendiri dan mapping ke **ISO 27002** (terutama 5.19–5.23 dan 7.x). **MSP** adalah insider tepercaya berdampak luas. **Vendor risk assessment** menilai data, sertifikasi, insiden, subprocessor, akses, BC, dan klausul kontrak, sementara **tanggung jawab tetap di organisasi**.

> [!ad-libitum]- Additional Information
>
> #### Tugas Lanjutan dari Kelas
> Identifikasi 2 skenario APT dan 3 risiko third party pada kasus, karakterisasi APT-nya, desain mitigasi dengan kill chain atau ATT&CK, dan tentukan action untuk risiko vendor.
>
> #### Empat Perlakuan Risiko
> *Mitigate, transfer, avoid, accept*. Kontrak dan asuransi memindahkan sebagian dampak finansial, bukan akuntabilitas.
>
> #### Bacaan Lanjutan
> - NIST SP 800-161, *Cybersecurity Supply Chain Risk Management*.
> - IEC 62443.
