---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4054 Pengoperasian Sistem Perangkat Lunak]]

> [!cornell] Incident Response and Incident Command
>
> > ## Questions/Cues
> >
> > - Kapan sebuah kejadian menjadi insiden dan siapa yang menyatakannya?
> > - Apa beda arti "incident" bagi ITSM, SRE, dan Security?
> > - Mengapa mitigasi didahulukan sebelum diagnosis?
> > - Apa empat peran dalam incident command?
> >
> > ## Reference Points
> >
> > - IF4054 Incident Response & Chaos (Slides 5-21)

> > ### 02:10, Sabtu sebelum Pekan Ujian
> >
> > Alert `DataFreshnessSLOBreach` menyala di SCAP. Feed okupansi Labtek-V diam **70 menit**, padahal **pengendali ventilasi perpustakaan** membaca dari feed itu. Panel API di dashboard semuanya hijau.
> >
> > ### Insiden Dideklarasikan, Bukan Dideteksi
> >
> > **Insiden** adalah kejadian tak terencana yang mengancam SLO atau user. Tidak semua alert adalah insiden. Ia **dinyatakan oleh orang**, bukan tool, dan **berakhir saat layanan pulih**, bukan saat penyebab ditemukan.
> >
> > | | ITSM | SRE | Security |
> > |---|---|---|---|
> > | Bertanya | Apakah layanan mati? | Apakah user dan SLO terdampak? | Apakah aset dikompromikan? |
> > | Tujuan | Pulihkan dalam SLA | Mitigasi, lalu belajar | Contain, simpan bukti |
> > | Prioritas | Urgency dan impact | Dampak user, budget burn | Sensitivitas data, penyerang |
> > | Sesudahnya | Problem record | Blameless post-mortem | Review dan pelaporan |
> > | Feed basi | Ticket, jam SLA berjalan | SEV-2, SLO freshness terbakar | Bukan insiden, kecuali dirusak |
> >
> > ### Severity
> >
> > **Severity mengikuti dampak ke user, bukan besarnya usaha perbaikan**, dan menentukan siapa dibangunkan serta seberapa sering update.
> >
> > | Level | Contoh SCAP | Respons |
> > |---|---|---|
> > | **SEV-1** | Data sensor hilang atau PII terekspos | All hands, page sekarang |
> > | **SEV-2** | SLO dilanggar, layanan terdegradasi | On-call + lead |
> > | **SEV-3** | Satu zona basi, user tak terdampak | Hari kerja berikutnya |
> >
> > ### Siklus dan Mitigasi
> >
> > ```mermaid
> > flowchart LR
> >     D["Detect"] --> C["Declare"] --> M["Mitigate"] --> R["Resolve"] --> L["Learn"]
> >     L -.-> D
> > ```
> >
> > **Mitigate first, diagnose later**: rollback, failover, atau load shedding sebelum mencari penyebab. Pilih aksi paling tidak berisiko, **simpan bukti** sebelum mengubah state, dan catat setiap aksi dengan timestamp UTC.
> >
> > Respons ad hoc gagal karena semua orang debugging tanpa komunikasi, dua orang mengubah hal yang sama (**freelancing**), tak ada pemilik keputusan rollback, dan tak ada yang tahu apa yang sudah dicoba.
> >
> > ### Incident Command
> >
> > ```mermaid
> > flowchart TD
> >     IC["Incident Commander<br/>keputusan, delegasi"] --> O["Operations<br/>satu-satunya yang mengubah sistem"]
> >     IC --> C["Communications<br/>satu suara ke stakeholder"]
> >     IC --> P["Planning<br/>log dan action"]
> >     O -.-> E["Subject experts"]
> > ```
> >
> > Commander **tidak pernah debugging** (tidak menyentuh `kubectl`). Tim kecil tetap butuh empat peran: tim 4 orang satu peran per orang dan bergiliran, tim 3 orang menggabung Planning ke Communications. Untuk rollback, **Ops mengusulkan, Commander memutuskan**, Planning mencatat, dan Comms mengabari.
> >
> > ### Incident Log dan Status Update
> >
> > Satu dokumen bersama berisi state terkini, hipotesis, aksi ber-timestamp, dan keputusan beserta nama pengambilnya. Status update menjawab empat hal: dampak, state, langkah berikut, dan peran.
> >
> > ```text
> > [SEV-2] 02:34 UTC - Update 2
> > Impact : occupancy readings stale for Labtek-V
> > State  : mitigating (restarting consumer)
> > Next   : verify lag returns to 0, update at 02:50
> > IC: Sari   Ops: Dimas   Comms: Rani
> > ```
> >
> > **Declare early**: deklarasi keliru hanya membuang beberapa menit, deklarasi terlambat membuang waktu dan kepercayaan. Insiden keamanan memakai peran yang sama, ditambah kanal terbatas, preservasi bukti, kewaspadaan bahwa penyerang mungkin mengamati, dan kemungkinan **kewajiban notifikasi legal**.

> [!cornell] #### Summary
>
> Insiden **dideklarasikan manusia**, diberi **severity** menurut dampak user, dan diselesaikan dengan prinsip **mitigasi dulu**. **Incident command** membagi kerja ke Commander, Operations, Communications, dan Planning, dengan satu **incident log** sebagai sumber kebenaran dan status update berirama. Jika ragu, deklarasikan.

> [!ad-libitum]- Additional Information
>
> #### Serah Terima Komando
> Pada insiden panjang, pergantian Incident Commander harus eksplisit, mis. "Komando sekarang di Rani, pukul 04:00 UTC", diakui oleh penerima dan dicatat di log.
>
> #### Proyek Eksplorasi Mandiri
> 1. Lakukan *tabletop exercise* 20 menit untuk skenario feed basi dengan empat peran, lalu tinjau log yang dihasilkan.
>
> #### Bacaan Lanjutan
> - Google — *SRE Book*, bab *Managing Incidents*.
> - PagerDuty — *Incident Response Documentation*.
