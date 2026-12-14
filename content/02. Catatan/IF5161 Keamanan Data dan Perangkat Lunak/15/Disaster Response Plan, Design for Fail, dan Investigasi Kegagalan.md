---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5161 Keamanan Data dan Perangkat Lunak]]

> [!cornell] Disaster Response Plan, Design for Fail, dan Investigasi Kegagalan
>
> > ## Questions/Cues
> >
> > - Bagaimana bersiap menghadapi insiden?
> > - Apa isi disaster response plan?
> > - Apa maksud design for fail?
> > - Praktik apa saat menyelidiki kegagalan dan mengelola log?
> > - Jenis bencana dan strategi mitigasinya?
> >
> > ## Reference Points
> >
> > - IF5161 — W15 Disaster and Incident Management (Pages 22-29)
>
> > ### Persiapan
> >
> > Amankan development dan operasi, bentuk disaster response team, susun disaster response plan, dan lakukan **fire drill** (game day, red team attack, belajar dari kegagalan keamanan).
> >
> > ### Disaster Response Plan
> >
> > | Komponen | Isi |
> > |---|---|
> > | Incident reporting | cara melapor ke tim IR |
> > | Triage | anggota yang merespons dan mulai triage |
> > | Service level objectives | seberapa cepat responder bertindak |
> > | Roles &amp; responsibilities | peran jelas tiap anggota |
> > | Outreach | cara menghubungi tim engineering yang dibutuhkan |
> > | Communication | alat dan mode komunikasi saat insiden |
> >
> > ### Design for Fail
> >
> > Sebagian besar sistem **akhirnya gagal**. Kemampuan menyelidiki sistem kompleks bergantung pada akses log/informasi memadai dan keahlian. Desain logging dengan proteksi dan access control. Dari debugging menuju **investigasi**: integrity protection (checksum, digital signature), **timestamping**, dan **multiple copies**.
> >
> > ### Praktik Investigasi dan Logging
> >
> > | Investigasi | Logging |
> > |---|---|
> > | catat observasi dan ekspektasi | buat log **immutable** |
> > | pahami normalitas, temukan abnormalitas | amankan log |
> > | reproduksi bug, isolasi masalah | waspada informasi privat, buang data sensitif |
> > | bedakan **correlation vs causation** | tentukan retention |
> > | berhenti saat keadaan mulai memburuk | access dan audit control |
> >
> > ### Jenis Bencana
> >
> > Bencana alam, bencana infrastruktur, outage layanan/produk, degradasi, serangan eksternal, kebocoran data sensitif, vulnerability darurat.
> >
> > ### Strategi Mitigasi
> >
> > ```mermaid
> > flowchart TB
> >     S["Mitigasi"] --> P["Amankan build/delivery pipeline<br/>config, secret, key, repo"]
> >     S --> C["Automated compliance &amp; security scanning"]
> >     S --> M["Monitoring &amp; alert<br/>MTTD, MTTR"]
> >     S --> G["Graceful degradation"]
> > ```
> >
> > **Tidak semua lonjakan adalah serangan**: perilaku user dan **client retry** juga bisa membanjiri sistem.

> [!cornell] #### Summary
>
> Kesiapan berarti tim, rencana (pelaporan, triage, SLO, peran, komunikasi), dan latihan. **Design for fail** menyiapkan log yang terlindungi, bertimestamp, dan berkopi untuk investigasi; mitigasi mencakup pipeline aman, scanning, monitoring **MTTD/MTTR**, dan graceful degradation.

> [!ad-libitum]- Additional Information
>
> #### Retry Storm
> Client yang retry serentak setelah outage bisa menjatuhkan layanan lagi. Gunakan **exponential backoff dengan jitter** dan **circuit breaker**.
>
> #### Proyek Eksplorasi Mandiri
> 1. Jadwalkan game day kecil: matikan satu dependency dan ukur waktu deteksi serta pemulihan.
> 2. Rancang penyimpanan log append-only dengan hash chaining.
>
> #### Bacaan Lanjutan
> - Google, *Building Secure and Reliable Systems*
> - NIST SP 800-61 Rev. 2
