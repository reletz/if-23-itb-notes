---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4054 Pengoperasian Sistem Perangkat Lunak]]

> [!cornell] MLOps Core - Gaps, Lifecycle and Maturity
>
> > ## Questions/Cues
> >
> > - Apa enam celah pada skrip training sekali jalan?
> > - Apa arti sebuah model "in production"?
> > - Apa beda MLOps dengan DevOps?
> > - Level maturity apa saja yang ada?
> > - Mengapa hasil training sulit direproduksi?
> >
> > ## Reference Points
> >
> > - IF4054 MLOps Core (Slides 2-16)

> > ### Enam Celah Skrip Week 5
> >
> > Baseline Week 5 adalah `LogisticRegression` yang membaca CSV statis, dilatih sekali dan tidak pernah diperbarui. Yang rusak pada pendekatan manual seperti ini:
> >
> > - **No reproducibility** — skrip sama di hari berbeda menghasilkan model berbeda.
> > - **No tracking** — hyperparameter mana yang menghasilkan skor itu?
> > - **No validation** — "kelihatannya bagus di laptop saya".
> > - **No versioning** — CSV sudah ditimpa minggu lalu.
> > - **No automation** — harus ada yang menjalankan manual.
> > - **No governance** — siapa men-deploy apa, kapan, dengan data apa?
> >
> > Akar budayanya adalah **wall of confusion**: sisi riset memakai notebook dan mengoptimalkan akurasi, sisi operasi butuh container, CI/CD, reliability, dan monitoring.
> >
> > ### Model "In Production"
> >
> > Artinya model melayani trafik nyata dengan **SLO latensi** (p99 < 50 ms), dimiliki tim on-call, **ter-governance** (audit trail, bias check), diharapkan terdegradasi dengan anggun saat diserang, dan bisa diperbarui **tanpa downtime**.
> >
> > ### MLOps vs DevOps
> >
> > **MLOps** menerapkan prinsip DevOps (automation, versioning, monitoring, collaboration) ke seluruh ML lifecycle. Tiga tujuannya: **reproducibility**, **automation** (manusia menyetujui, mesin mengeksekusi), dan **observability**.
> >
> > | Dimensi | DevOps | MLOps |
> > |---|---|---|
> > | Artefak utama | Docker image | Model terlatih + metadata |
> > | Test | Unit + integration | Unit + regression + shadow eval |
> > | Konfigurasi | Env var, secret | Hyperparameter, feature schema |
> > | Versioning | Git | Git + DVC + Model Registry |
> > | Deployment | Blue-green, canary | Canary + shadow |
> > | Monitoring | Latency, error rate | Data drift, accuracy drift |
> >
> > ### Lifecycle
> >
> > ```mermaid
> > flowchart TD
> >     B["Business Objective"] --> D["Data Engineering"] --> F["Feature Engineering"] --> T["Model Training"] --> V["Offline Validation"]
> >     V -->|"Fail"| F
> >     V -->|"Pass"| R["Model Registry"] --> S["Online Serving"] --> M["Production Monitoring"]
> >     M -->|"Healthy"| S
> >     M -->|"Drift / degradasi"| D
> > ```
> >
> > ### Maturity Levels
> >
> > | Level | Label | Ciri |
> > |---|---|---|
> > | 0 | Manual | Notebook, deploy manual, tanpa tracking |
> > | 1 | Pipeline | Training otomatis, model registry, integrasi CI |
> > | 2 | CT / CD4ML | Retraining event-driven, validasi otomatis, shadow deploy |
> > | 3 | Auto-ML Ops | Feature selection otomatis, self-healing, governance penuh |
> >
> > Skrip Week 5 ada di **level 0**, target sesi ini **level 2**.
> >
> > ### Krisis Reproducibility dan SentinelML
> >
> > Software tradisional dipin oleh **kode** dan **konfigurasi**, sedangkan training ML punya input ketiga: **data**. Data basi plus library yang tidak di-pin berarti model berbeda di tiap run.
> >
> > Running example **SentinelML** mendeteksi pola request HTTP anomali (`request_rate_1m`, `error_rate_1m`, `avg_payload_bytes`, `unique_endpoints_1m`, `status_5xx_ratio`). Baseline: precision 0.72, recall 0.55, **F1 0.62**, tidak reproducible. Target: **F1 ≥ 0.80** dan retrain dalam 2 jam setelah drift terdeteksi.

> [!cornell] #### Summary
>
> Skrip training sekali jalan gagal dalam **reproducibility, tracking, validation, versioning, automation, dan governance**. **MLOps** memperluas DevOps dengan versioning **kode, konfigurasi, dan data**, pengujian model, serta monitoring drift. Maturity bergerak dari **level 0 (manual)** ke **level 2 (CT/CD4ML)**, yang menjadi target SentinelML dengan **F1 ≥ 0.80**.

> [!ad-libitum]- Additional Information
>
> #### Mengapa Tuning Threshold Saja Tidak Cukup
> Junior engineer yang mengusulkan "ubah threshold lalu deploy ulang" hanya menggeser trade-off precision dan recall. Akar masalahnya (data basi, tanpa tracking, tanpa validasi, tanpa otomasi) tetap utuh.
>
> #### Proyek Eksplorasi Mandiri
> 1. Nilai satu proyek ML Anda terhadap tabel maturity, lalu tentukan satu langkah untuk naik satu level.
>
> #### Bacaan Lanjutan
> - Google Cloud — *MLOps: Continuous delivery and automation pipelines in machine learning*.
> - Sato dkk. — *Continuous Delivery for Machine Learning* (martinfowler.com).
