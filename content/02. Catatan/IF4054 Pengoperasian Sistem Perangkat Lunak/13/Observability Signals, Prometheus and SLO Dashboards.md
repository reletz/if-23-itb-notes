---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4054 Pengoperasian Sistem Perangkat Lunak]]

> [!cornell] Observability Signals, Prometheus and SLO Dashboards
>
> > ## Questions/Cues
> >
> > - Apa trade-off metrics, logs, dan traces?
> > - Mengapa rata-rata menyesatkan dan histogram lebih jujur?
> > - Apa itu cardinality dan mengapa berbahaya?
> > - Apa empat golden signals dan bagaimana dashboard disusun?
> >
> > ## Reference Points
> >
> > - IF4054 SRE Foundations (Slides 34-43, 47)

> > ### Tiga Sinyal
> >
> > | Sinyal | Paling baik untuk | Biaya / risiko |
> > |---|---|---|
> > | **Metrics** | Tren, SLI, alert | Sedikit detail per event |
> > | **Logs** | Apa yang terjadi, forensik | Volume, kebocoran PII |
> > | **Traces** | Di mana waktu dihabiskan | Sampling, instrumentasi |
> >
> > ### Agregasi Telemetry di SCAP
> >
> > ```mermaid
> > flowchart LR
> >     S["campus-monitor, BentoML,<br/>Kafka exporter, freshness &amp; drift"] -->|"scrape 15s"| P["Prometheus"]
> >     P -->|"rules firing"| A["Alertmanager"]
> >     G["Grafana"] -->|"PromQL"| P
> > ```
> >
> > Prometheus memakai **pull model**, sehingga target yang hilang adalah sinyal (`up == 0`). **Recording rules** menghitung di muka query yang mahal, dan **scrape interval** membatasi seberapa cepat masalah terdeteksi.
> >
> > ### Histogram, Bukan Rata-rata
> >
> > Rata-rata menyembunyikan user paling lambat. Bucket histogram bisa **dijumlahkan antar instance**, dan satu batas bucket harus diletakkan tepat di ambang SLO.
> >
> > ```python
> > Histogram("http_request_duration_seconds", "Request latency",
> >           buckets=[0.05, 0.1, 0.2, 0.5, 1, 2])
> > ```
> >
> > ### Cardinality
> >
> > Setiap kombinasi label melahirkan **series** baru.
> >
> > ```python
> > # Terbatas: 5 gedung x 4 zona x 5 jenis sensor = 100 series
> > REQS.labels(building=b, zone=z, sensor=s).inc()
> >
> > # Tak terbatas dan data pribadi: jangan pernah
> > REQS.labels(nim="13521001").inc()
> > ```
> >
> > Label tak terbatas menghabiskan memori dan membocorkan PII ke penyimpanan berumur panjang.
> >
> > ### Four Golden Signals
> >
> > | Sinyal | Di SCAP |
> > |---|---|
> > | **Latency** | p99 campus-monitor dan BentoML |
> > | **Traffic** | Event per detik, request per client |
> > | **Errors** | Respons 5xx, penulisan Parquet gagal |
> > | **Saturation** | Kafka lag, CPU, memori, pemakaian rate limit |
> >
> > ### Desain Dashboard untuk Jam 3 Pagi
> >
> > Baris teratas berisi status SLO dan **sisa error budget**, lalu SLI, lalu penyebab pendukung. Satu pertanyaan per panel, satuan dan ambang terlihat, rentang waktu dan warna konsisten, dan tiap panel tertaut ke runbook. Dashboard SCAP punya enam panel: request rate, 5xx ratio, p99 latency, Kafka lag (penyebab, bukan SLO), data freshness, dan model flag rate.
> >
> > ### Panel Mana Dulu?
> >
> > Jika freshness gagal pukul 03:00 sementara latensi hijau, buka **panel freshness**, lalu **Kafka consumer lag** untuk mencari penyebabnya. Latency, traffic, dan errors tetap normal malam itu. Karena budget terbakar cepat, ini layak **page**.

> [!cornell] #### Summary
>
> **Metrics, logs, dan traces** saling melengkapi. Prometheus **menarik** metrik, mengevaluasi rules, lalu Alertmanager dan Grafana memakainya. Gunakan **histogram** untuk latensi dan jaga **cardinality** tetap terbatas. Dashboard dipimpin **SLO dan sisa budget**, dilengkapi **four golden signals** serta SLI pipeline dan model.

> [!ad-libitum]- Additional Information
>
> #### RED dan USE
> Selain golden signals ada **RED** (Rate, Errors, Duration) untuk service dan **USE** (Utilization, Saturation, Errors) untuk resource. Persentil dari histogram dihitung dengan `histogram_quantile(0.99, sum by (le) (rate(..._bucket[5m])))`.
>
> #### Proyek Eksplorasi Mandiri
> 1. Bangun dashboard enam panel dengan Prometheus dan Grafana untuk satu layanan contoh.
>
> #### Bacaan Lanjutan
> - Dokumentasi Prometheus — *Histograms and summaries*, *Metric and label naming*.
> - Brendan Gregg — *The USE Method*.
