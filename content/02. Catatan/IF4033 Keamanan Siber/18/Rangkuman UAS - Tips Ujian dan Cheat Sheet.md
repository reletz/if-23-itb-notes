---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4033 Keamanan Siber]]

> [!cornell] Rangkuman UAS - Tips Ujian dan Cheat Sheet
>
> > ## Questions/Cues
> >
> > - Kebiasaan apa yang paling banyak menurunkan nilai?
> > - Pasangan istilah mana yang sering tertukar?
> > - Pola soal apa yang muncul?
> > - Rumus dan aturan cepat apa yang perlu diingat?
> > - Bagaimana urutan menjawab analisis kasus?
> >
> > ## Reference Points
> >
> > - IF4033 — Rangkuman Cyber Security (Pages 3, 41-44)
>
> > ### Lima Kebiasaan yang Menurunkan Nilai
> >
> > 1. **Menjawab pertanyaan berbeda**: ditanya kontrol dijawab kelemahan, ditanya accountability dijawab verifikasi.
> > 2. **Menyebut tool tanpa menjelaskan**: di mana, untuk apa, menghentikan serangan apa.
> > 3. **Mencampur istilah mirip**.
> > 4. **Definisi generik tanpa rujukan kasus**: jangan ilustrasi marketplace kalau kasusnya rumah sakit.
> > 5. **Parsial atau kosong**: dari 0 ke 1 paling mudah. Minimal tulis definisi, tetapi jangan mengarang panjang.
> >
> > Materi sebelum UTS tetap keluar di UAS, porsinya maksimal 30%. Lihat rangkuman UTS di index.
> >
> > ### Pasangan yang Sering Tertukar
> >
> > | Istilah | Bedanya |
> > |---|---|
> > | Accountability vs non-repudiation | Siapa bertanggung jawab (aksi bisa ditelusuri) vs pelaku tidak bisa menyangkal (kekuatan bukti) |
> > | Authentication vs authorization vs verification | Siapa kamu vs boleh apa vs cek kebenaran klaim |
> > | Access control vs authentication | Access control mencakup authorization, bukan hanya login |
> > | Enkripsi vs kriptografi | Enkripsi hanya salah satu bagian (ada hash, signature, key management) |
> > | Key size vs mode | Panjang kunci (AES-128/256) vs mode operasi blok (CBC, GCM) |
> > | Segmentasi vs zone | Segmentasi tidak otomatis mencegah lateral movement; zona dan aturan antar zona harus jelas |
> > | Defense in depth vs zero trust | Banyak lapis vs verifikasi tiap lapis |
> > | HA vs DR | Komponen/otomatis vs site/keputusan manusia |
> > | RTO vs MTTR | Target vs hasil ukur |
> >
> > ### Pola Soal
> >
> > - **STRIDE**: ancaman relevan karena aset/bisnis di kasus, dengan fakta kasus.
> > - **Attack lifecycle**: kill chain 7 tahap atau ATT&CK, petakan tiap tahap, tunjuk kontrol dan ISO 27002. Kesalahan umum: installation, C2, dan action on objectives tertukar.
> > - **Access control model**: `allow(subject, action, resource) if ...`. Modelnya tergantung subjek dikarakterisasi lewat **role (RBAC), atribut (ABAC), atau relasi (ReBAC)**.
> > - **Layer pertahanan**: layer 3/4 (firewall IP/port, ACL, VLAN) dan layer 7 (WAF, API gateway, validasi input), lalu bagaimana membatasi lateral movement. SSRF/XSS adalah **serangan**, bukan mekanisme. Database encryption bukan kontrol network layer.
> > - **Forensik**: order of volatility: register/cache → memori → state network/proses → disk → log remote → backup/arsip.
> > - **Kriptografi**: kalau menyebut AES, jelaskan workflow, key generation, rotasi.
> > - **Cloud native**: jawab dengan prinsip (secure by default, supply chain integrity) plus evidence di kasus.
> >
> > Yang membedakan kita dari AI adalah kemampuan menjawab **detail per kasus dan berargumentasi**. Model (kill chain, STRIDE, attack surface) adalah *framework of thinking*; pakai yang diminta soal.
> >
> > ### Cheat Sheet
> >
> > | Hal | Pegangan |
> > |---|---|
> > | Risiko | Likelihood × impact |
> > | Urutan desain | Trust boundary → least privilege |
> > | Boundary crossing | Authentication + validation + logging |
> > | RTO | ≤ MTD (50–80%); MTTR ≤ RTO; MTTR nyata sering 3–5× |
> > | Interval backup | ≈ ½ RPO |
> > | Aset banyak fungsi | MTD terkecil × sekitar 0,8 |
> > | Backup | Full mingguan + incremental harian; restore diuji |
> > | 3-2-1-1-0 | 3 salinan, 2 media, 1 offsite, 1 offline/immutable, 0 error |
> > | Ransomware | Akses → hancurkan backup (T1490) → enkripsi (T1486) |
> > | DRP test | Document review → tabletop → walkthrough → parallel → full interruption |
> > | Ancaman | Known-known (patch) / known-unknown (virtual patch) / unknown-unknown (deteksi perilaku) |
> > | APT | Targeted, human operator, dwell lama, stealth, state-sponsored, LotL |
> > | SCA vs SBOM | "Aman di-ship sekarang?" vs "Isi versi 3.2.1 apa?" |
> > | Supply chain di luar kode | Hardware, people/MSP, services, facilities |
> > | LotL | Lawan teknik, bukan tool |
> > | Kontrol optimal | Top-5 ancaman → kontrol → cek budget → naik lagi |
> > | Governance | Managing the management |
> > | Sertifikasi | Compliance ≠ security; cek scope; audit = sampling |
> > | Metrik | Outcome > output; owner, definisi, cara hitung, target, threshold, reviewer |
> > | Temuan | Correction + corrective action |
> >
> > ### Kerangka Analisis Kasus
> >
> > ```mermaid
> > flowchart TB
> >     A["1 Konteks bisnis dan dampak terburuk"] --> B["2 Aset kritis dan CIA"]
> >     B --> C["3 Arsitektur, trust boundary, attack surface"]
> >     C --> D["4 STRIDE per elemen"]
> >     D --> E["5 Ranking likelihood x severity"]
> >     E --> F["6 Attack path per ancaman"]
> >     F --> G["7 Kontrol per tahap, optimasi budget, risiko sisa dicatat"]
> >     G --> H["8 Resilience: BIA, RPO/RTO/MTD, backup, DR"]
> >     H --> I["9 Assurance: evidence, metrik, akuntabilitas, improvement"]
> > ```
> >
> > ### ID ATT&CK yang Sering Dipakai
> >
> > `T1190` Exploit Public-Facing App · `T1528` Steal App Access Token · `T1552` Unsecured Credentials · `T1018` Remote System Discovery · `T1070` Indicator Removal · `T1090` Proxy · `T1218` System Binary Proxy Execution · `T1566` Phishing (`.001` attachment) · `T1195` Supply Chain Compromise · `T1078` Valid Accounts · `T1110` Brute Force · `T1059.001` PowerShell · `T1047` WMI · `T1003` OS Credential Dumping · `T1021` Remote Services · `T1685` Disable or Modify Tools (dulu `T1562`) · `T1071.004` DNS · `T1048` Exfiltration Over Alternative Protocol · `T1490` Inhibit System Recovery · `T1486` Data Encrypted for Impact · `T1485` Data Destruction. Nomor tidak wajib dihafal.

> [!cornell] #### Summary
>
> Nilai UAS ditentukan oleh jawaban yang **tepat sasaran, menjelaskan mekanisme, dan terikat kasus**. Hati-hati pasangan istilah mirip. Urutan analisis: **bisnis → aset/CIA → arsitektur → STRIDE → ranking → attack path → kontrol → resilience → assurance**, ditopang aturan cepat RTO, backup, ancaman, dan metrik.

> [!ad-libitum]- Additional Information
>
> #### Latihan Mandiri
> Ambil satu kasus baru (misalnya rumah sakit), kerjakan sembilan langkah dalam 45 menit, lalu periksa apakah tiap kontrol bisa ditelusuri balik ke fakta kasus.
>
> #### Catatan Terkait
> [[Rangkuman - Perbandingan Konsep yang Sering Tertukar]], [[Threat Modeling dengan DFD dan STRIDE per Elemen]], [[Business Impact Analysis, RPO, RTO, dan MTD]].
