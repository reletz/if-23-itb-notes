---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4054 Pengoperasian Sistem Perangkat Lunak]]

> [!cornell] Burn Rate Alerting and Alert Quality
>
> > ## Questions/Cues
> >
> > - Mengapa alert fatigue adalah risiko keandalan?
> > - Kapan harus page, ticket, atau sekadar log?
> > - Apa itu burn rate dan mengapa memakai dua window?
> > - Apa ciri alert yang baik?
> >
> > ## Reference Points
> >
> > - IF4054 SRE Foundations (Slides 22-33)

> > ### Alert Fatigue
> >
> > Ratusan alert per minggu membuat yang penting terabaikan, engineer burnout, dan respons melambat. Alert berbasis penyebab (CPU > 80%) sering menyala **tanpa dampak ke user**. Tujuannya: page hanya saat user **sedang** atau **segera** dirugikan.
> >
> > | Sinyal | Contoh | Aksi |
> > |---|---|---|
> > | **Symptom** | Budget terbakar cepat | **Page** |
> > | **Cause** | Kafka lag naik, CPU 85% | Ticket, dashboard |
> > | **Info** | Pod restart sekali | Log saja |
> >
> > ### Burn Rate
> >
> > ```text
> > burn rate = error rate teramati / error rate yang diizinkan
> > ```
> >
> > Pada SLO 99.9% (izin 0.1%), error rate 1.44% berarti burn rate **14.4**, sehingga budget 30 hari habis dalam **50 jam**. Burn rate 1 berarti budget habis tepat di akhir window.
> >
> > ### Multi-window, Multi-burn-rate
> >
> > | Burn rate | Window panjang / pendek | Budget terpakai | Aksi |
> > |---|---|---|---|
> > | 14.4 | 1 jam / 5 menit | 2% | Page |
> > | 6 | 6 jam / 30 menit | 5% | Page |
> > | 1 | 3 hari / 6 jam | 10% | Ticket |
> >
> > Window **panjang** memastikan masalahnya signifikan, window **pendek** memastikan masih berlangsung sehingga alert cepat berhenti setelah pulih.
> >
> > ```yaml
> > - alert: ApiBudgetFastBurn
> >   expr: |
> >     job:http_error_ratio:rate1h > 14.4 * 0.001
> >     and
> >     job:http_error_ratio:rate5m > 14.4 * 0.001
> >   for: 2m
> >   labels: {severity: page, slo: api_availability}
> > ```
> >
> > ### Dari SLI ke Manusia
> >
> > ```mermaid
> > flowchart LR
> >     M["Request metrics"] --> R["Recording rules"] --> B["Burn-rate alerts"] --> A["Alertmanager"]
> >     A --> P["Page"]
> >     A --> T["Ticket"]
> > ```
> >
> > **Alertmanager** melakukan **grouping** (satu notifikasi per insiden), **routing**, dan **inhibition** (warning dibungkam selama page aktif).
> >
> > ### Alert yang Baik
> >
> > **Actionable**, **urgent**, tertaut ke **runbook** dan dashboard, **dimiliki** tim dan ditinjau berkala (yang berisik dihapus), serta **diuji** dengan sengaja dipicu.
> >
> > ### Latihan
> >
> > - Burn rate 14.4 pada 1 jam dan 5 menit → **page**.
> > - Kafka lag naik, freshness masih dalam target → **ticket** (penyebab).
> > - Disk MinIO 85%, penuh ~10 hari lagi → **ticket**.
> > - 429 dari satu IP naik 40 kali → bukan page; **ticket** untuk ditinjau sebagai sinyal keamanan.
> >
> > Untuk malam consumer macet (SLO freshness 99%): saat semua window buruk, burn rate = 100%/1% = **100**. Aturan 14.4x menyala saat rasio 1 jam melewati 14.4%, sekitar 9 menit setelah 03:00 plus `for: 2m`, yaitu **~03:10**. Jika diperbaiki 03:30, hanya 30/432 ≈ **7%** budget terpakai.

> [!cornell] #### Summary
>
> Page diberikan pada **gejala** (budget terbakar), bukan penyebab. **Burn rate** mengukur kecepatan menghabiskan budget, dan alert **multi-window** (14.4x, 6x, 1x) menggabungkan signifikansi dengan kekinian. **Alertmanager** mengelompokkan dan membungkam duplikat. Alert yang baik harus actionable, urgent, punya runbook, ada pemilik, dan teruji.

> [!ad-libitum]- Additional Information
>
> #### Asal Angka 14.4
> Membakar 2% budget 30 hari (720 jam) dalam 1 jam berarti burn rate 0.02 × 720 = **14.4**. Demikian pula 5% dalam 6 jam = 6, dan 10% dalam 72 jam = 1.
>
> #### Proyek Eksplorasi Mandiri
> 1. Buat aturan fast-burn di Prometheus lokal, suntikkan error, lalu ukur waktu sampai alert menyala dan berhenti.
>
> #### Bacaan Lanjutan
> - Google — *The SRE Workbook*, bab *Alerting on SLOs*.
> - Rob Ewaschuk — *My Philosophy on Alerting*.
