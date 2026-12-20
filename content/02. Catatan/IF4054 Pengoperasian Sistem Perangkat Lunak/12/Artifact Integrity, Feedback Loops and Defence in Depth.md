---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4054 Pengoperasian Sistem Perangkat Lunak]]

> [!cornell] Artifact Integrity, Feedback Loops and Defence in Depth
>
> > ## Questions/Cues
> >
> > - Mengapa memuat file pickle berbahaya?
> > - Bagaimana memuat artefak model dengan aman?
> > - Apa itu degenerate feedback loop?
> > - Lapisan apa yang merespons tiap kejadian pada studi kasus SCAP?
> >
> > ## Reference Points
> >
> > - IF4054 ML in Production (Slides 29-38)

> > ### Attack 3: Unsafe Deserialization
> >
> > ```python
> > # BERBAHAYA
> > model = pickle.load(open("model.pkl", "rb"))
> > ```
> >
> > `pickle` tidak memeriksa integritas maupun asal, dan `model.pkl` jahat **menjalankan kode arbitrer saat di-load**. Siapa pun yang bisa menulis ke model registry berarti menguasai server.
> >
> > Pertahanannya verifikasi hash sebelum load dan registry bertanda tangan:
> >
> > ```python
> > h = hashlib.sha256(open(path, "rb").read()).hexdigest()
> > assert h == EXPECTED_SHA256, f"Hash mismatch — aborting load: {h}"
> > return mlflow.sklearn.load_model(path)
> > ```
> >
> > Hash disimpan **terpisah** dari artefaknya (dari metadata CI tepercaya). Jika tidak cocok: batalkan, alert, investigasi. Pemeriksaan ini menjadi bagian gate promosi model.
> >
> > ### Attack 4: Degenerate Feedback Loop
> >
> > ```mermaid
> > flowchart LR
> >     S["Sensor data"] --> V1["Model v1"] --> L["Label anomali di DB"] --> T["Training data v2"] --> V2["Model v2"]
> >     V2 -->|"bias berlipat"| L
> > ```
> >
> > Contoh: v1 melewatkan anomali di Labtek-V, kejadiannya tercatat "normal", lalu v2 belajar bahwa Labtek-V tidak pernah anomali.
> >
> > ### Defence-in-Depth
> >
> > ```mermaid
> > flowchart TD
> >     Q["Request"] --> R["Rate limit → 429"] --> P["Payload validation → 422"] --> H["Cek SHA-256 artefak saat startup"] --> M["Inference"] --> D["Drift monitoring → alert + retrain"]
> > ```
> >
> > Untuk latihan rate limit: penyerang mengirim 150 req/menit lewat 50 IP (3 req/menit per IP). Batas per IP **tidak menghentikannya**. Tambahkan **autentikasi** dengan kuota per API key, limit global, dan deteksi pola query. Payload validation juga tidak menolong karena semua payload valid.
> >
> > ### Studi Kasus: SCAP di Bawah Tekanan
> >
> > | Kejadian | Lapisan yang merespons | Aksi otomatis |
> > |---|---|---|
> > | Drift CO₂ (musim ujian) | Evidently `DataDriftPreset` | Antrekan retrain |
> > | Sensor suhu Labtek-V rusak (+8 °C) | Inference → alert | Notifikasi maintenance via AlertManager |
> > | 500 request menyapu batas model | Rate limiter + query log | HTTP 429 + tandai untuk review |
> > | Artefak model basi atau diubah | Cek SHA-256 saat startup | Service menolak start |
> >
> > **MLSecOps** bukan satu tool, melainkan sistem berlapis tempat monitoring dan keamanan saling menguatkan.

> [!cornell] #### Summary
>
> **pickle** tak tepercaya berarti remote code execution, sehingga artefak harus diverifikasi dengan **hash yang disimpan terpisah**. **Degenerate feedback loop** membuat model mewarisi dan memperbesar biasnya sendiri. Pertahanan harus **berlapis** (rate limit, validasi, autentikasi, integritas artefak, monitoring drift), karena tidak ada satu lapisan pun yang cukup.

> [!ad-libitum]- Additional Information
>
> #### Alternatif Pickle
> `safetensors`, ONNX, dan `skops` menghindari eksekusi kode saat load. Catatan untuk contoh slide: `download_artifacts` pada model MLflow mengembalikan **direktori**, jadi yang di-hash sebaiknya file modelnya secara spesifik atau seluruh isi direktori. Gunakan juga `raise` alih-alih `assert`, karena `assert` dihilangkan saat Python dijalankan dengan `-O`.
>
> #### Memutus Feedback Loop
> Sisihkan sampel acak untuk dilabeli manusia terlepas dari keputusan model, dan simpan asal tiap label (manusia atau model).
>
> #### Proyek Eksplorasi Mandiri
> 1. Buat pickle yang hanya mencetak pesan saat di-load di mesin sendiri, untuk memahami mengapa format ini berbahaya.
>
> #### Bacaan Lanjutan
> - OWASP — *Machine Learning Security Top 10*.
> - Sigstore — penandatanganan artefak model.
