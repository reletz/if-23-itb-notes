---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4054 Pengoperasian Sistem Perangkat Lunak]]

> [!cornell] SRE Across XOps and SRE Anti-Patterns
>
> > ## Questions/Cues
> >
> > - Apa peran SRE di DevOps, DataOps, MLOps, dan SecOps?
> > - SLI apa yang mewakili tiap lapisan?
> > - Mengapa job yang sukses belum berarti data sehat?
> > - Anti-pattern apa yang membuat praktik SRE sia-sia?
> >
> > ## Reference Points
> >
> > - IF4054 Incident Response & Chaos (Slides 57-73)

> > ### SRE sebagai Benang Reliability
> >
> > | Disiplin | Yang dilakukan | Pertanyaan SRE |
> > |---|---|---|
> > | **DevOps** | Mengirim perubahan | Secepat apa yang aman? |
> > | **DataOps** | Memindahkan data | Apakah segar dan benar? |
> > | **MLOps** | Menyajikan model | Apakah masih bisa dipercaya? |
> > | **SecOps** | Mempertahankan | Apakah pertahanan tahan terhadap kegagalan? |
> >
> > ```mermaid
> > flowchart TD
> >     S["SRE practices"] --> D["DevOps<br/>safe releases"]
> >     S --> A["DataOps<br/>fresh, correct data"]
> >     S --> M["MLOps<br/>trustworthy models"]
> >     S --> C["SecOps<br/>resilient defences"]
> > ```
> >
> > ### Metode Sama, SLI Berbeda
> >
> > | Lapisan | Contoh SLI | Kegagalan SCAP |
> > |---|---|---|
> > | DevOps | Deploy success rate | Image buruk ter-rollout |
> > | DataOps | Data freshness | Feed Labtek-V basi |
> > | MLOps | Proxy kualitas prediksi | Drift setelah sensor diganti |
> > | SecOps | Waktu mendeteksi penyalahgunaan | Lonjakan ekstraksi tak terlihat |
> >
> > ### Per Disiplin
> >
> > - **DevOps** — **error budget** menjadi gerbang perubahan: sisa budget berarti boleh rilis dan bereksperimen, habis berarti freeze. Canary dan rollback adalah alat mitigasi.
> > - **DataOps** — data basi atau salah adalah insiden. Pakai SLI **freshness, completeness, validity**; dead-letter topic dan backfill jadi langkah runbook. Tegakkan data contract di batas dan buat pipeline idempotent. Hindari menganggap DAG hijau sebagai data sehat, page pada tiap task gagal, dan mengisi null diam-diam.
> > - **MLOps** — respons 200 bisa membawa prediksi salah. Pantau drift, freshness fitur, dan proxy kualitas; rilis dengan **shadow/canary** dan jaga rollback ke versi model sebelumnya. Hindari hanya memantau latensi dan error, auto-promote tiap model, dan page pada skor drift mentah.
> > - **SecOps** — playbook sama menghadapi lawan yang adaptif, dengan tambahan batasan bukti dan kerahasiaan. Availability adalah bagian dari keamanan.
> >
> > ### Enam Anti-Pattern
> >
> > 1. SLO di 100% atau tidak pernah dipakai untuk memutuskan.
> > 2. Alert pada penyebab sehingga pager tak pernah diam.
> > 3. **Satu pahlawan on-call** yang tahu segalanya.
> > 4. Action item post-mortem yang tidak pernah ditutup.
> > 5. Eksperimen chaos tanpa abort condition.
> > 6. Dashboard yang tidak dibaca saat insiden.
> >
> > ### Kebiasaan yang Dibutuhkan
> >
> > Definisikan "bekerja" dengan SLI, bukan perasaan. Deklarasikan insiden, bagi peran, simpan log. Belajar tanpa menyalahkan dan selesaikan action item berpemilik. **Uji kegagalan sebelum kegagalan menguji kita.**

> [!cornell] #### Summary
>
> **SRE** memberi lapisan reliability bagi seluruh XOps dengan metode yang sama tetapi **SLI berbeda** per disiplin: deploy success, freshness, kualitas prediksi, dan waktu deteksi. Praktiknya rusak bila SLO tidak dipakai, alert berbasis penyebab, bergantung pada satu orang, action item menggantung, chaos tanpa abort, atau dashboard diabaikan.

> [!ad-libitum]- Additional Information
>
> #### Menghubungkan Seluruh Mata Kuliah
> Alur SCAP menyatukan semester ini: GitOps dan canary (Week 5), Kafka dan kualitas data (Week 6–7), Airflow (Week 9), Feast dan DVC (Week 10), MLflow (Week 11), serving (Week 12), SLO (Week 13), dan insiden (Week 14). Berguna sebagai peta belajar UAS.
>
> #### Proyek Eksplorasi Mandiri
> 1. Pilih satu lab semester ini, sebut SLI yang akan memperingatkan, satu kegagalan untuk diuji chaos, dan satu anti-pattern yang dilakukan tim.
>
> #### Bacaan Lanjutan
> - Beyer dkk. — *Site Reliability Engineering* dan *The SRE Workbook* (sre.google/books).
