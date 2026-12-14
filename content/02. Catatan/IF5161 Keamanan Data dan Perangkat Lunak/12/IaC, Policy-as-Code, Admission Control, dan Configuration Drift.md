---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5161 Keamanan Data dan Perangkat Lunak]]

> [!cornell] IaC, Policy-as-Code, Admission Control, dan Configuration Drift
>
> > ## Questions/Cues
> >
> > - Mengapa IaC adalah security boundary?
> > - Apa threat path IaC dan kontrolnya?
> > - Apa bedanya mutating dan validating admission?
> > - Apa isi deployment evidence record?
> > - Apa penyebab configuration drift?
> >
> > ## Reference Points
> >
> > - IF5161 — W11 Deployment and Runtime Security (Pages 10-17)
>
> > ### IaC sebagai Security Boundary
> >
> > IaC mengubah niat operasional menjadi input yang bisa **direview dan diuji**: konfigurasi diversikan, perubahan relevan keamanan wajib review, versi di-pin ke revisi immutable, dan **plan, approval, identity apply, serta state hasil** disimpan. Traceability hanya membaik bila perubahan *out-of-band* dikendalikan. IaC adalah **executable authority**, bukan dokumentasi pasif.
> >
> > | Threat | Kontrol |
> > |---|---|
> > | dependency jahat | trusted source, versi persis, integrity check |
> > | pipeline overprivileged | identity berscope dan berumur pendek |
> > | plan/apply mismatch | apply **saved reviewed plan**, lindungi dari modifikasi |
> > | state exposure | encrypted backend, akses dibatasi |
> > | console drift | detection, reconciliation, break-glass terkelola |
> >
> > Green plan **bukan bukti** bahwa policy keamanan yang diinginkan benar.
> >
> > ### Policy-as-Code
> >
> > Input: artifact evidence, manifest, identity, environment, exception context. Aksi validasi Kubernetes: **Deny, Warn, Audit** (approval butuh workflow terpisah). Output: alasan, versi policy, fakta yang dievaluasi, decision ID. Governance: ownership, testing, rollout, rollback. **Policy engine adalah verifier yang security-critical.**
> >
> > ### Admission Control
> >
> > ```mermaid
> > flowchart LR
> >     Q["API request"] --> A["AuthN &amp; AuthZ"] --> M["Mutating admission"] --> V["Validating admission"] --> E["Persist ke etcd"]
> > ```
> >
> > - Mutation bisa menyuntik default, proxy, label, setting keamanan; validating webhook menerima/menolak **setelah** mutation.
> > - Ordering dan reinvocation bisa mengubah state yang dievaluasi; **failure policy** webhook memengaruhi availability dan security; mutating webhook terkompromi bisa mengubah request dalam scope-nya.
> > - Validasi **konfigurasi efektif akhir**, bukan hanya request awal.
> > - Admission menolak pelanggaran yang dicakup policy, **tidak memantau perilaku lanjutan**.
> >
> > ### Admission Policy yang Defensible
> >
> > Evaluasi **relasi**, bukan checkbox terisolasi: signature terikat digest, signer tepercaya, provenance policy; namespace/environment cocok dengan release authorization; pod security sesuai risk tier; service account dan secret ditetapkan eksplisit; coverage policy diuji; exception eksplisit, berbatas waktu, dan beratribusi.
> >
> > ### Deployment Evidence Record
> >
> > **Subject** (digest artifact dan konfigurasi), **Actor** (identity dan authorization context), **Decision** (policy bundle, input, hasil, exception), **Target** (cluster, namespace, workload, revisi rollout), **Outcome** (object diterima, runtime identity, state awal). Simpan evidence tanpa mencatat nilai secret.
> >
> > ### Configuration Drift
> >
> > **Drift** adalah selisih approved state dan effective state seiring waktu. Penyebab jinak: perbaikan darurat, default controller, upgrade. Penyebab jahat: edit tak sah, bypass policy, persistence. Deteksi dengan membandingkan **desired, admitted, observed**. Hati-hati: reconciliation otomatis juga bisa **memulihkan desired state yang rentan**.

> [!cornell] #### Summary
>
> **IaC** adalah otoritas yang bisa dieksekusi sehingga perlu review, pinning, dan plan terproteksi. **Admission control** menegakkan policy sebelum object disimpan tetapi tidak memantau runtime, maka validasi konfigurasi akhir, catat evidence record, dan pantau **drift**.

> [!ad-libitum]- Additional Information
>
> #### Pod Security Admission
> Kubernetes menyediakan level **privileged, baseline, restricted** dengan mode `enforce`, `audit`, `warn` per namespace lewat label `pod-security.kubernetes.io/enforce`.
>
> #### Proyek Eksplorasi Mandiri
> 1. Tulis policy Kyverno yang menolak image tanpa digest, uji kasus allow dan deny.
> 2. Ubah resource lewat console lalu deteksi dengan `terraform plan` atau Argo CD diff.
>
> #### Bacaan Lanjutan
> - NIST SP 800-204C
> - Kubernetes, *Dynamic Admission Control*
