---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4054 Pengoperasian Sistem Perangkat Lunak]]

> [!cornell] Model Serving Patterns, Latency Budgets and BentoML
>
> > ## Questions/Cues
> >
> > - Apa itu model serving dan mengapa endpoint adalah attack surface?
> > - Kapan memakai online, batch, atau streaming serving?
> > - Bagaimana latency budget diuraikan per komponen?
> > - Apa abstraksi inti BentoML?
> >
> > ## Reference Points
> >
> > - IF4054 ML in Production (Slides 5-13)

> > ### Dari Notebook ke Produksi
> >
> > Di notebook, `model.predict(X)` bersifat blocking, manual, dan sekali jalan. Di produksi ada ribuan request per detik dari service mana pun, kapan pun. **Model serving** adalah infrastruktur yang membuat prediksi bisa dipanggil sebagai layanan. Setiap endpoint, artefak, dan feedback loop yang terekspos sekaligus menjadi **target serangan**. "A model that cannot be queried is an artifact, not a product."
> >
> > ### Tiga Pola Serving
> >
> > | Pola | Kapan dipakai | Latensi | Contoh SCAP |
> > |---|---|---|---|
> > | **Online** | Per event, butuh jawaban sekarang | ms | Alert anomali per pembacaan sensor |
> > | **Batch** | Terjadwal, volume besar, tidak mendesak | menit–jam | Laporan energi mingguan |
> > | **Streaming** | Kontinu, micro-batch event-driven | detik | Inference dipicu Kafka |
> >
> > ### Request Lifecycle
> >
> > Kontrol keamanan berada **di jalur request**, sehingga rate limit dan validasi dijalankan sebelum model disentuh.
> >
> > ```mermaid
> > flowchart LR
> >     C["Client"] -->|"POST /predict"| A["API (BentoML)"] --> R{"≤ 100/min/IP?"}
> >     R -->|"Tidak"| E1["HTTP 429"]
> >     R -->|"Ya"| V{"Pydantic valid?"}
> >     V -->|"Tidak"| E2["HTTP 422"]
> >     V -->|"Ya"| F["Feast Online"] --> M["Model Runner<br/>IsolationForest"] --> O["Response"]
> > ```
> >
> > ### Latency Budget
> >
> > **Latency budget** adalah waktu maksimum (p99) untuk seluruh serving stack, diuraikan per komponen:
> >
> > | Komponen | Budget |
> > |---|---|
> > | Validasi input | < 1 ms |
> > | Feature retrieval (Feast online) | < 5 ms |
> > | Inference (IsolationForest) | < 20 ms |
> > | Serialisasi / network | < 5 ms |
> > | **Total p99** | **< 50 ms** |
> >
> > Model ringan (IsolationForest, logistic regression, decision tree) cocok untuk streaming, IoT, dan mobile. Model berat (deep network, ensemble besar, LLM) butuh batching, caching, GPU, atau async offloading.
> >
> > ### BentoML
> >
> > - **Runner** — mengisolasi model dari penanganan request dan bisa di-scale sendiri.
> > - **Service** — membungkus runner dengan definisi route API.
> > - **Bento** — artefak mandiri (model + kode + config) yang bisa dikontainerkan.
> >
> > ```python
> > runner = bentoml.sklearn.get("campus-anomaly-detector:latest").to_runner()
> > svc = bentoml.Service("anomaly_detector", runners=[runner])
> >
> > @svc.api(input=JSON(pydantic_model=SensorReading), output=JSON())
> > def predict(reading: SensorReading) -> dict:
> >     features = extract_features(reading)          # lookup Feast
> >     score = -runner.decision_function.run(features)[0][0]
> >     return {"anomaly": score > 0, "score": score}
> > ```
> >
> > Lalu `bentoml build` → `bentoml containerize` → `docker run -p 3000:3000`.
> >
> > ### Cek Desain
> >
> > Beban 50 event/s, inference ~15 ms, Feast ~8 ms. Jumlahnya (ditambah validasi dan serialisasi) sekitar 29 ms, jadi p99 < 50 ms **masih mungkin** selama tidak ada antrean. Pada lonjakan 10x (500/s × 15 ms = 7,5 detik komputasi per detik), **model runner** yang jenuh lebih dulu sehingga perlu scale-out. Jika Feast diganti Redis remote (+20 ms), total ~49 ms dan **margin habis**.

> [!cornell] #### Summary
>
> Serving bisa **online, batch, atau streaming**. Pada online serving, **rate limit** dan **validasi payload** berada sebelum feature retrieval dan model. **Latency budget p99 < 50 ms** dibagi per komponen, dan **BentoML** mengemas model menjadi Runner, Service, dan Bento yang bisa dikontainerkan serta di-scale terpisah.

> [!ad-libitum]- Additional Information
>
> #### Versi API BentoML
> Gaya `bentoml.Service(..., runners=[...])` berasal dari BentoML 1.0/1.1. Sejak **1.2**, service ditulis sebagai class dengan dekorator `@bentoml.service` dan `@bentoml.api`, dan konsep Runner digantikan oleh komposisi service.
>
> #### Proyek Eksplorasi Mandiri
> 1. Sajikan model sklearn dengan BentoML, uji beban dengan `k6` atau `locust`, lalu laporkan p50, p95, dan p99.
>
> #### Bacaan Lanjutan
> - Dokumentasi BentoML.
> - Dean & Barroso (2013) — *The Tail at Scale*.
