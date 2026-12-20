---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4054 Pengoperasian Sistem Perangkat Lunak]]

> [!cornell] Inference API Attack Surface - Extraction and Evasion
>
> > ## Questions/Cues
> >
> > - Siapa saja aktor ancaman pada inference API?
> > - Bagaimana model extraction bekerja dan dicegah?
> > - Apa itu adversarial perturbation?
> > - Apa yang bisa dan tidak bisa dilakukan payload validation?
> >
> > ## Reference Points
> >
> > - IF4054 ML in Production (Slides 23-28)

> > ### Attack Surface
> >
> > Endpoint model adalah layanan terekspos. Penyerang **tidak butuh bobot model**, API-nya sudah cukup. Aktor ancamannya: pesaing yang mereplikasi model, penyerang yang menyembunyikan kerusakan sensor, scraper yang memanen prediksi, dan pelaku DDoS.
> >
> > ### Attack 1: Model Extraction
> >
> > Tujuannya membangun ulang model dengan query sistematis:
> >
> > ```text
> > untuk tiap input sintetis x:
> >     y = POST /predict {x}
> >     simpan (x, y)
> > latih surrogate model dari pasangan tersimpan
> > ```
> >
> > Dampaknya pencurian IP, bypass kontrol berbasis model, dan hilangnya keunggulan. Pertahanan: **rate limiting**, monitoring pola query, dan perturbasi output.
> >
> > ```python
> > limiter = Limiter(key_func=get_remote_address)
> >
> > @svc.api(input=JSON(pydantic_model=SensorReading), output=JSON())
> > @limiter.limit("100/minute")        # per IP; lewat batas → HTTP 429
> > def predict(reading: SensorReading) -> dict:
> >     ...
> > ```
> >
> > Rate limit membuat ekstraksi skala besar tidak ekonomis, sekaligus menahan DoS dan scraping.
> >
> > ### Attack 2: Adversarial Perturbation (Evasion)
> >
> > Penyerang membuat input yang **sebenarnya anomali** tetapi diklasifikasikan normal. Model ML tidak robust di sekitar **decision boundary**, sehingga pihak yang menguasai sensor bisa menyamarkan kerusakan. Pertahanannya **ensemble detection**, confidence threshold, dan boundary smoothing.
> >
> > ### Payload Validation
> >
> > ```python
> > class SensorReading(BaseModel):
> >     sensor_type: str
> >     value: float
> >     building_id: str
> >
> >     @field_validator("sensor_type")
> >     def valid_sensor_type(cls, v):
> >         if v not in {"temperature", "humidity", "co2", "occupancy", "energy"}:
> >             raise ValueError(f"Unknown type: {v}")
> >         return v
> >
> >     @field_validator("value")
> >     def hard_bound_check(cls, v, info):
> >         if v > 1000 or v < -50:     # mustahil secara fisik
> >             raise ValueError("Value outside physical bounds")
> >         return v                    # anomali "lunak" tetap ke model
> > ```
> >
> > Validasi membedakan **hard bound** (ditolak) dari **soft anomaly** (dinilai model). Ia tidak bisa menghentikan query yang valid secara bentuk, seperti pada ekstraksi atau evasion.

> [!cornell] #### Summary
>
> Inference API bisa diserang tanpa akses ke bobot model. **Model extraction** mengumpulkan pasangan input-output untuk melatih surrogate dan dihambat oleh **rate limiting** serta monitoring query. **Evasion** memanfaatkan decision boundary agar anomali lolos. **Payload validation** menolak nilai mustahil, tetapi tidak menghentikan input yang valid namun berniat jahat.

> [!ad-libitum]- Additional Information
>
> #### Batas Fisik Harus per Jenis Sensor
> Validator contoh memakai satu batas untuk semua sensor. CO₂ di ruang penuh bisa melebihi **1000 ppm**, sehingga aturan `v > 1000` akan menolak pembacaan sah justru saat pekan ujian. Buat batas berbeda untuk tiap `sensor_type`, dan validasi di level model (`model_validator`) agar kedua field bisa dibaca bersama.
>
> #### Proyek Eksplorasi Mandiri
> 1. Lakukan ekstraksi terhadap model milik sendiri dengan 1.000 query, lalu ukur kesepakatan surrogate-nya.
>
> #### Bacaan Lanjutan
> - Tramèr dkk. (2016) — *Stealing Machine Learning Models via Prediction APIs*.
> - Papernot dkk. (2017) — *Practical Black-Box Attacks Against Machine Learning*.
> - MITRE **ATLAS**.
