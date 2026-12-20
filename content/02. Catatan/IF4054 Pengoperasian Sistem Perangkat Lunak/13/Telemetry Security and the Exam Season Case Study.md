---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4054 Pengoperasian Sistem Perangkat Lunak]]

> [!cornell] Telemetry Security and the Exam Season Case Study
>
> > ## Questions/Cues
> >
> > - Bagaimana telemetry bisa menjadi attack surface?
> > - Serangan Week 12 terlihat lewat sinyal apa?
> > - Berapa budget SCAP yang sudah terpakai bulan ini?
> > - Apakah kejadian hari ke-17 seharusnya memicu page?
> >
> > ## Reference Points
> >
> > - IF4054 SRE Foundations (Slides 44-52)

> > ### Telemetry sebagai Attack Surface
> >
> > - `/metrics` terbuka membocorkan topologi dan pola trafik.
> > - NIM dan nama di label atau log menetap di penyimpanan jangka panjang.
> > - Kredensial Grafana default membuka semuanya.
> > - Alert webhook mengirim data ke pihak ketiga.
> >
> > Perbaikan: **network policy, autentikasi, label allowlist, dan log scrubbing**.
> >
> > ### Telemetry sebagai Detektor
> >
> > | Serangan Week 12 | Sinyal |
> > |---|---|
> > | Extraction sweep | Request rate dan 429 per client |
> > | Adversarial probing | Lonjakan flag rate, payload bernilai ekstrem |
> > | Artefak diubah | Counter hash mismatch > 0 |
> > | Feedback poisoning | Drift melompat tepat setelah retrain |
> >
> > Drift saja **bukan** berarti serangan, karena musim ujian juga mengubah okupansi. Bedakan lewat **pola request per client**.
> >
> > ### Studi Kasus: SCAP di Pekan Ujian
> >
> > SLO availability API 99.9% per 30 hari, hari ini **hari ke-18**.
> >
> > | Hari | Kejadian | Dampak |
> > |---|---|---|
> > | 5 | Deploy buruk, di-rollback | Outage penuh 12 menit |
> > | 17 | Client retry dalam loop | 0.5% 5xx selama 6 jam |
> > | 18 | Lonjakan okupansi pekan ujian | 2 dari 4 fitur drift |
> >
> > ### Menghitung Budget
> >
> > - Budget = **43.2 menit**.
> > - Hari 5: 12 menit = **27.8%**.
> > - Hari 17: burn rate = 0.5% / 0.1% = **5**; terpakai 5 × 6 jam / 720 jam = **4.2%** (≈ 1.8 menit).
> > - Total ≈ **32%** terpakai, sementara window sudah berjalan **60%**.
> >
> > ### Keputusan
> >
> > Budget **sehat** (32% terpakai vs 60% waktu). Hari 17 **tidak** memicu page karena burn 5x di bawah 6x dan 4.2% di bawah 5%. SLO drift baru memakai satu hari buruk dari tiga yang diizinkan. Untuk membedakan drift musiman dari serangan, periksa request rate per client. Retraining dengan data pekan ujian harus **melewati gate evaluasi Week 11**.

> [!cornell] #### Summary
>
> Telemetry adalah **alarm sekaligus kebocoran**: amankan `/metrics`, label, log, Grafana, dan webhook, lalu manfaatkan sinyalnya untuk mendeteksi ekstraksi, probing, artefak rusak, dan poisoning. Pada kasus pekan ujian, budget terpakai **~32%** saat window berjalan **60%**, sehingga masih sehat.

> [!ad-libitum]- Additional Information
>
> #### Scrubbing di Sumber
> Penyaringan PII paling aman dilakukan sebelum data keluar dari proses, misalnya lewat formatter logging atau *processor* di OpenTelemetry Collector, bukan setelah tersimpan.
>
> #### Proyek Eksplorasi Mandiri
> 1. Audit `/metrics` satu layanan: cari label yang tak terbatas atau mengandung identitas orang.
>
> #### Bacaan Lanjutan
> - Dokumentasi Prometheus — *Security model*.
> - OWASP — *Logging Cheat Sheet*.
