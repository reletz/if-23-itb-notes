---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4054 Pengoperasian Sistem Perangkat Lunak]]

> [!cornell] Chaos Engineering Principles and Experiments
>
> > ## Questions/Cues
> >
> > - Mengapa rencana pemulihan yang belum diuji hanyalah harapan?
> > - Apa prinsip eksperimen chaos yang baik?
> > - Guardrail apa yang membatasi blast radius?
> > - Jenis fault apa yang bisa disuntikkan dengan Chaos Mesh?
> >
> > ## Reference Points
> >
> > - IF4054 Incident Response & Chaos (Slides 36-48)

> > ### Mengapa Chaos
> >
> > Self-healing, failover, dan retry hanyalah **klaim**. Klaim yang tidak diuji saat tenang berarti tidak teruji saat krisis. **Chaos engineering** mengubah kegagalan menjadi eksperimen laboratorium pada waktu yang **kita pilih**.
> >
> > ```mermaid
> > flowchart LR
> >     S["Steady state (SLI)"] --> H["Hypothesis"] --> I["Inject fault"] --> O["Observe SLIs"] --> L["Learn and fix"]
> >     L -->|"rerun"| S
> > ```
> >
> > Prinsipnya: definisikan **steady state** dengan SLI, hipotesiskan ia bertahan selama fault, suntikkan kegagalan yang **realistis**, batasi **blast radius**, dan siap **abort**.
> >
> > ### Guardrails
> >
> > - Mulai di **Kind cluster**, jangan di layanan bersama.
> > - Satu fault sekali, durasi pendek.
> > - Tulis **abort condition sebelum mulai**.
> > - Jangan pernah saat pekan ujian atau demo live.
> > - **Error budget** adalah izin bereksperimen.
> >
> > ### Cocokkan Fault dengan Ketakutan
> >
> > | Fault | Kind Chaos Mesh | Contoh SCAP |
> > |---|---|---|
> > | Pod mati | `PodChaos` | Pod campus-monitor |
> > | Jaringan lambat atau lossy | `NetworkChaos` | Latensi BentoML |
> > | Kelaparan resource | `StressChaos` | CPU worker Airflow |
> > | Dependency gagal | `NetworkChaos` partition | Kafka tak terjangkau |
> >
> > ```mermaid
> > flowchart TD
> >     Y["Experiment YAML"] --> C["Controller manager"]
> >     D["Dashboard"] --> C
> >     C --> N["Chaos daemon per node"] --> P["Target pod"]
> > ```
> >
> > ### Tiga Eksperimen
> >
> > ```yaml
> > apiVersion: chaos-mesh.org/v1alpha1
> > kind: PodChaos
> > metadata:
> >   name: campus-pod-failure
> > spec:
> >   action: pod-failure
> >   mode: one
> >   duration: "60s"
> >   selector:
> >     namespaces: ["campus"]
> >     labelSelectors: { app: campus-monitor }
> > ```
> >
> > 2. `NetworkChaos`: `action: delay`, latency 300 ms pada `anomaly-detector`, `mode: all`, 120 detik.
> > 3. `StressChaos`: 4 worker CPU dengan load 80 pada worker Airflow, `mode: one`, 90 detik.
> >
> > ### Hipotesis Ditulis Dulu
> >
> > ```text
> > Experiment : network delay 300 ms on anomaly-detector
> > Steady     : API p99 < 200 ms, error ratio < 1 %
> > Hypothesis : predictions slow, but clients time out cleanly and no data is lost
> > Abort if   : error ratio > 5 % for 1 minute
> > ```
> >
> > Hasilnya dibaca **terhadap SLO** di dashboard, dan biaya budget tiap eksperimen diperhitungkan secara sengaja. Setiap eksperimen diakhiri **perbaikan dan pengulangan**.

> [!cornell] #### Summary
>
> **Chaos engineering** menguji klaim ketahanan secara terkendali: steady state berbasis SLI, **hipotesis**, injeksi fault, observasi, lalu perbaiki dan ulangi. Guardrail-nya lingkungan terisolasi, satu fault, **abort condition**, waktu yang tepat, dan error budget. **Chaos Mesh** menyediakan `PodChaos`, `NetworkChaos`, dan `StressChaos`.

> [!ad-libitum]- Additional Information
>
> #### pod-failure vs pod-kill
> `pod-failure` membuat pod tidak tersedia selama durasi eksperimen, sedangkan `pod-kill` menghapusnya sekali sehingga menguji kecepatan penjadwalan ulang. Pilih sesuai hipotesis.
>
> #### Proyek Eksplorasi Mandiri
> 1. Pasang Chaos Mesh di Kind, jalankan `PodChaos` pada deployment satu replika lalu dua replika, dan bandingkan SLI-nya.
>
> #### Bacaan Lanjutan
> - principlesofchaos.org.
> - chaos-mesh.org/docs.
> - Rosenthal & Jones — *Chaos Engineering* (O'Reilly).
