---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4054 Pengoperasian Sistem Perangkat Lunak]]

> [!cornell] Experiment Tracking and Hyperparameter Optimisation
>
> > ## Questions/Cues
> >
> > - Pertanyaan apa yang tidak bisa dijawab tanpa experiment tracker?
> > - Apa saja yang harus dicatat dalam satu eksperimen?
> > - Strategi HPO apa yang tersedia dan kapan dipakai?
> > - Mengapa hasil HPO bisa overfit?
> >
> > ## Reference Points
> >
> > - IF4054 MLOps Core (Slides 25-32)

> > ### Masalah Manajemen Eksperimen
> >
> > Tanpa tracking, pertanyaan ini tidak terjawab: run mana yang memberi F1 0.80 bulan lalu; data versi apa yang melatih model produksi; konfigurasi apa yang berubah setelah retrain terakhir; dan bagaimana provenance model produksi saat diaudit.
> >
> > ### Apa yang Dicatat
> >
> > | Kategori | Contoh |
> > |---|---|
> > | Parameters | `learning_rate=0.045`, `max_depth=7`, `n_estimators=312` |
> > | Metrics | `f1=0.843`, `precision=0.861`, `recall=0.825`, `auc=0.912` |
> > | Artefacts | `model.ubj`, confusion matrix, feature importances |
> > | Environment | Python 3.11, XGBoost 2.0.3, SHA Docker image |
> > | Data | Versi dataset, row count, hash feature schema |
> > | Tags | `trigger=drift`, `week=11` |
> >
> > ### Strategi HPO
> >
> > Tuning manual itu lambat, bias (mencari di tempat yang kita duga optimal), dan tidak reproducible.
> >
> > | Strategi | Cara kerja | Cocok untuk |
> > |---|---|---|
> > | **Grid Search** | Semua kombinasi | Ruang kecil, smoke test CI |
> > | **Random Search** | Sampling acak | Eksplorasi luas, baseline |
> > | **Bayesian (TPE)** | Memodelkan di mana konfigurasi bagus berada | Ruang besar, efisien |
> > | **Hyperband** | Hentikan dini yang buruk | Training lama |
> >
> > Default untuk SentinelML: **Bayesian TPE lewat Optuna**.
> >
> > ```python
> > def objective(trial):
> >     params = {
> >         "n_estimators": trial.suggest_int("n_estimators", 50, 500),
> >         "max_depth": trial.suggest_int("max_depth", 3, 10),
> >         "learning_rate": trial.suggest_float("lr", 1e-3, 0.3, log=True),
> >     }
> >     with mlflow.start_run(nested=True):
> >         mlflow.log_params(params)
> >         model = XGBClassifier(**params).fit(X_train, y_train)
> >         f1 = f1_score(y_val, model.predict(X_val))
> >         mlflow.log_metric("f1_val", f1)
> >     return f1
> >
> > study = optuna.create_study(direction="maximize",
> >                             sampler=optuna.samplers.TPESampler(seed=42))
> > study.optimize(objective, n_trials=50)
> > ```
> >
> > Setelah 50 trial, run terbaik mencapai **F1 0.843** (baseline 0.62), melampaui SLO 0.80.
> >
> > ### Overfitting pada HPO
> >
> > Kasus: trial terbaik F1 0.92 di validation set, tetapi produksi hanya 0.71. Semakin banyak trial, semakin besar peluang memilih konfigurasi yang cocok dengan **kebetulan** pada validation set (selection bias). Kemungkinan lain adalah leakage atau distribusi produksi berbeda. Pencegahannya: **holdout beku** yang tidak pernah disentuh HPO, split berbasis waktu, cross-validation, dan shadow evaluation sebelum go-live.

> [!cornell] #### Summary
>
> Experiment tracker mencatat **parameter, metrik, artefak, environment, data, dan tag** tiap run sehingga model bisa diaudit dan direproduksi. HPO bisa memakai **grid, random, Bayesian TPE, atau Hyperband**, dengan Optuna + nested run MLflow sebagai pilihan SentinelML (F1 0.62 → 0.84). Skor validasi HPO bersifat **optimistis**, sehingga evaluasi akhir harus memakai holdout terpisah.

> [!ad-libitum]- Additional Information
>
> #### Pruning di Optuna
> Dengan `trial.report()` dan `trial.should_prune()`, trial yang jelas buruk dihentikan lebih awal (mis. `MedianPruner` atau `HyperbandPruner`), menghemat banyak waktu pada model iteratif.
>
> #### Proyek Eksplorasi Mandiri
> 1. Jalankan 10 dan 200 trial pada dataset kecil, lalu bandingkan selisih skor validasi terhadap holdout.
>
> #### Bacaan Lanjutan
> - Akiba dkk. (2019) — *Optuna: A Next-generation Hyperparameter Optimization Framework*.
> - Dokumentasi MLflow Tracking.
