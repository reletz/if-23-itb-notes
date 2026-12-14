---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5161 Keamanan Data dan Perangkat Lunak]]

> [!cornell] Workload Identity, RBAC, dan Secret Management
>
> > ## Questions/Cues
> >
> > - Identity apa saja yang harus dibedakan?
> > - Bagaimana lifecycle workload identity?
> > - Apa jebakan RBAC pada permission create pod?
> > - Bagaimana lifecycle secret?
> > - Apa trade-off tiap pola pengiriman secret?
> >
> > ## Reference Points
> >
> > - IF5161 — W11 Deployment and Runtime Security (Pages 19-24)
>
> > ### Pertanyaan setelah Admission
> >
> > Siapa workload ini? Apa yang boleh dipanggil atau dibaca? Credential apa yang boleh diperoleh? Ke mana boleh berkomunikasi? Apa yang memisahkannya dari host dan tenant lain? **Identity hanya berguna bila dibatasi authorization.**
> >
> > ### Jenis Identity
> >
> > | Identity | Fungsi |
> > |---|---|
> > | **Human** | mengotorisasi niat administratif |
> > | **Pipeline** | mengotorisasi otomasi deployment |
> > | **Node** | menggabungkan infrastruktur ke cluster |
> > | **Workload** | principal non-manusia; credential bisa terikat ke Pod |
> >
> > Shared credential melemahkan atribusi dan memperluas blast radius.
> >
> > ### Lifecycle Workload Identity
> >
> > - token service account **pendek umur, projected, Pod-bound**;
> > - **audience** yang tepat, batasan environment lewat policy tambahan;
> > - rotasi otomatis; runtime attestation adalah mekanisme terpisah;
> > - tiap relying service mengotorisasi sendiri;
> > - saat dicabut: hentikan renewal dan perhitungkan **token belum kedaluwarsa** di verifier offline.
> >
> > Memiliki token **tidak membuktikan integritas runtime** atau mengizinkan semua aksi.
> >
> > ### Least Privilege dan RBAC
> >
> > Nalar harus mencakup **verb, resource, scope, dan escalation path**: service account khusus, matikan `automountServiceAccountToken` bila tak dipakai, akses namespaced, review permission create/patch yang membuka eskalasi tak langsung, dan pisahkan otoritas deploy dari administrasi policy/secret. **Izin membuat pod bisa berarti akses ke service account dan secret-nya.**
> >
> > ### Lifecycle Secret
> >
> > ```mermaid
> > flowchart LR
> >     C["Create &amp; store"] --> D["Deliver ke workload tepat"] --> P["Protect saat dipakai"] --> R["Rotate"] --> V["Revoke &amp; audit"]
> > ```
> >
> > Lindungi dari memory, file, log, dan crash output. **Base64 bukan enkripsi.**
> >
> > ### Pola Pengiriman Secret
> >
> > | Pola | Trade-off |
> > |---|---|
> > | Environment variable | sederhana, rawan bocor lewat process dan diagnostic |
> > | Mounted Secret volume | app harus reload; mount `subPath` tidak auto-update |
> > | External store / CSI | lifecycle terpusat, menambah trust ke provider dan node |
> > | Dynamic credential | pendek umur dan berscope, butuh integrasi identity |
> >
> > Pilih berdasarkan threat model. Secret manager **tidak melindungi secret dari proses sah yang sudah sepenuhnya terkompromi**.

> [!cornell] #### Summary
>
> Bedakan identity **human, pipeline, node, workload**, dan beri workload token pendek umur ber-audience. **RBAC** harus memperhitungkan eskalasi tak langsung (create pod berarti akses secret). Secret dikelola sebagai **lifecycle** penuh, dan pola pengirimannya dipilih sesuai threat model.

> [!ad-libitum]- Additional Information
>
> #### SPIFFE/SPIRE dan Federation
> **SPIFFE ID** memberi identitas workload lintas platform; SPIRE menerbitkan SVID berumur pendek. **IRSA / Workload Identity Federation** menukar token service account menjadi credential cloud tanpa static key.
>
> #### Proyek Eksplorasi Mandiri
> 1. Audit RBAC cluster: siapa yang bisa `create pods` di namespace berisi secret sensitif?
> 2. Bandingkan kebocoran secret via env var (`/proc/<pid>/environ`) dan mounted volume.
>
> #### Bacaan Lanjutan
> - Kubernetes, *RBAC Good Practices* dan *Good Practices for Secrets*
> - NIST SP 800-207A
