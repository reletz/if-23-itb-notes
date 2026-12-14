---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5161 Keamanan Data dan Perangkat Lunak]]

> [!cornell] Dari Artifact Tepercaya ke Deployment yang Defensible
>
> > ## Questions/Cues
> >
> > - Mengapa signed image belum berarti workload aman?
> > - Apa empat state yang tidak boleh tertukar?
> > - Bagaimana deployment trust chain?
> > - Apa saja yang masuk threat model deployment dan runtime?
> > - Bagaimana artifact valid bisa berujung kompromi produksi?
> >
> > ## Reference Points
> >
> > - IF5161 — W11 Deployment and Runtime Security (Pages 2-9)
>
> > ### Kasus Pembuka
> >
> > Image yang ditandatangani dengan benar di-deploy dengan konfigurasi berbahaya: container berjalan sebagai **root** dengan Linux capabilities berlebihan, token service account berprivilege tinggi di-mount otomatis, outbound traffic bebas, dan **writable hostPath** masuk ke pod. Klaim "artifact autentik" benar, tetapi klaim "workload berwenang terbatas" dan "terisolasi" gagal. **Trust tidak berhenti di registry.**
> >
> > ### Empat State
> >
> > | State | Arti |
> > |---|---|
> > | **Declared** | apa yang tertulis di konfigurasi source control |
> > | **Rendered inputs** | konfigurasi setelah template rendering (resolusi lanjutan masih mungkin) |
> > | **Admitted** | API object yang diterima setelah mutation dan validation |
> > | **Observed** | apa yang benar-benar berjalan dan berperilaku |
> >
> > Resolution dan defaulting terjadi di tahap berbeda, sehingga **declared intent tidak membuktikan runtime state**.
> >
> > ### Deployment Trust Chain
> >
> > ```mermaid
> > flowchart LR
> >     R["Release record<br/>pilih digest"] --> I["IaC / manifest<br/>pilih konfigurasi"]
> >     I --> A["Admission<br/>evaluasi &amp; mutasi"]
> >     A --> S["Scheduler &amp; runtime<br/>buat workload"]
> >     S --> T["Telemetry<br/>lapor state &amp; perilaku"]
> > ```
> >
> > Di setiap transisi, catat **identity, input, output, dan evidence**.
> >
> > ### Threat Model
> >
> > - **Assets**: manifest, policy, credential, secret, node, workload, telemetry.
> > - **Adversaries**: deployer terkompromi, workload jahat, cluster admin, tenant, penyerang eksternal.
> > - **Capabilities**: submit object, ubah policy, curi identity, lolos isolasi, tekan log.
> > - **Claims**: konfigurasi disetujui, authority terbatas, eksekusi terisolasi, perilaku teramati.
> >
> > **Produsen evidence juga bagian dari threat model.**
> >
> > ### Failure Chain
> >
> > 1. Attacker mencuri deployment credential.
> > 2. Digest **yang sama** dijalankan dengan setting privileged.
> > 3. Service account mengekspos permission cluster.
> > 4. Egress bebas memungkinkan eksfiltrasi.
> > 5. Telemetry tidak lengkap memperlambat deteksi.
> >
> > Serangan ini **tidak perlu mengubah image sama sekali**.
> >
> > ### Target Pembelajaran
> >
> > Tujuannya adalah **runtime assurance yang bisa dipertahankan**, bukan checklist: memodelkan trust boundary, mendesain admission/identity/secret/network/isolation, membedakan desired, admitted, observed state, serta menetapkan residual risk dan pemilik exception.

> [!cornell] #### Summary
>
> Digest yang disetujui hanyalah **input**, bukan akhir assurance. Konfigurasi, identity, network, dan runtime membuka attack path baru. Bedakan **declared, rendered, admitted, dan observed state**, dan catat evidence pada tiap transisi karena artifact valid pun bisa berada dalam deployment yang tidak valid.

> [!ad-libitum]- Additional Information
>
> #### 4C Cloud Native Security
> Model **Cloud, Cluster, Container, Code** membantu menempatkan kontrol: lapisan luar yang lemah tidak bisa ditutup oleh lapisan dalam.
>
> #### Proyek Eksplorasi Mandiri
> 1. Deploy image signed dengan `privileged: true` di kind/minikube dan daftar klaim mana yang gagal.
> 2. Bandingkan manifest di Git dengan `kubectl get -o yaml` dan jelaskan tiap perbedaannya.
>
> #### Bacaan Lanjutan
> - NIST SP 800-190, *Application Container Security Guide*
> - CNCF *Cloud Native Security Whitepaper* v2
