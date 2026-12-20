---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4054 Pengoperasian Sistem Perangkat Lunak]]

> [!cornell] Observability Trends - OpenTelemetry, Model and Agent SLOs
>
> > ## Questions/Cues
> >
> > - Apa enam tren observability yang dibahas?
> > - Apa yang berubah dengan OpenTelemetry?
> > - Seperti apa SLO untuk model dan agent?
> > - Sejauh mana AI dipercaya dalam alur insiden?
> >
> > ## Reference Points
> >
> > - IF4054 SRE Foundations (Slides 53-69)

> > ### Enam Tren
> >
> > 1. **OpenTelemetry**: instrumentasi sekali, kirim ke mana saja.
> > 2. **SLO untuk model**.
> > 3. **Agent juga service**.
> > 4. **Biaya observability**.
> > 5. **SLO** bergerak dari dashboard ke pengambilan keputusan.
> > 6. **AI** dalam alur insiden, dan seberapa jauh dipercaya.
> >
> > ### OpenTelemetry
> >
> > Saat ini aplikasi memakai `prometheus_client` dan Prometheus menarik metrik. Ke depan: **OTel SDK → Collector → backend apa pun**. Traces menjadi mungkin ("ke mana 200 ms itu pergi?"). **SLI dan SLO tetap sama**, hanya pipa datanya yang berubah.
> >
> > ### SLO untuk Model
> >
> > Grafana Labs memprediksi munculnya **model observability SLO**, misalnya prediction freshness dan hallucination rate. Proxy drift share, flag rate, dan canary probe adalah versi awalnya.
> >
> > ```promql
> > (time() - inference_last_prediction_timestamp_seconds) / 60
> > ```
> >
> > Model yang diam tetap terlihat sehat bagi uptime check, sehingga serving code perlu mengekspor satu **gauge** ini.
> >
> > ### Agent sebagai Service
> >
> > Konvensi OpenTelemetry mendeskripsikan run agent dengan span: `create_agent`, `invoke_agent`, `plan`, `execute_tool`. SLO agent yang masuk akal: **task success rate**, rasio error tool call, latensi per langkah dan per task, serta **biaya per task** (token, tool call).
> >
> > ### Biaya dan Keputusan
> >
> > Biaya menjadi kriteria utama pemilihan tool, dengan kompleksitas dan overhead sebagai kekhawatiran terbesar, sehingga **cardinality adalah isu ekonomi**. Kebanyakan organisasi sudah mendefinisikan SLO, dan trennya SLO mengarahkan **sprint planning dan rilis**, persis fungsi error budget policy.
> >
> > ### Percaya AI untuk Investigasi, tetapi Deploy?
> >
> > Sekitar **85%** pemimpin IT nyaman AI menyelidiki insiden, tetapi hanya **50%** nyaman AI men-deploy ke produksi. **Explainability** menjadi syaratnya, dan muncul pertanyaan: siapa pemilik error budget saat AI yang bertindak?
> >
> > ### Menutup Lingkaran
> >
> > Malam yang sama, dengan SLO: freshness melewati garis, page terkirim **03:10**, bukan diketahui Senin pagi. Lampu hijau berarti *hidup*, sedangkan SLI berarti *baik bagi user*.

> [!cornell] #### Summary
>
> Tren utamanya: **OpenTelemetry** sebagai standar instrumentasi, **SLO untuk model dan agent**, tekanan **biaya** observability, SLO sebagai dasar keputusan rilis, dan **AI** untuk investigasi dengan kepercayaan yang masih terbatas untuk bertindak. Prinsip SLI dan SLO tidak berubah, yang berubah hanya perangkat dan objek yang diukur.

> [!ad-libitum]- Additional Information
>
> #### Catatan Sumber
> Angka survei pada bagian ini berasal dari laporan Grafana Labs, yaitu vendor di bidangnya, sehingga baca sebagai indikasi arah, bukan fakta umum industri.
>
> #### Proyek Eksplorasi Mandiri
> 1. Pilih satu tren, tulis satu SLI SCAP berbentuk good/valid, lalu sebutkan telemetry yang dibutuhkan dan apa yang bisa bocor.
>
> #### Bacaan Lanjutan
> - opentelemetry.io — *Semantic Conventions for Generative AI*.
> - Grafana Labs — *Observability Survey*.
