---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5161 Keamanan Data dan Perangkat Lunak]]

> [!cornell] Service Authorization, Network Policy, dan Isolasi Container
>
> > ## Questions/Cues
> >
> > - Apa beda reachability, authentication, dan authorization?
> > - Bagaimana menerapkan network policy?
> > - Mengapa identity dan network control harus sejalan?
> > - Seberapa kuat isolasi container?
> > - Apakah namespace cukup untuk multi-tenancy?
> >
> > ## Reference Points
> >
> > - IF5161 — W11 Deployment and Runtime Security (Pages 25-30)
>
> > ### Service-to-Service Authorization
> >
> > Reachability, authentication, dan authorization adalah **keputusan terpisah**:
> >
> > - **mTLS** melindungi channel dan mengautentikasi peer;
> > - **workload identity** menamai pemanggil;
> > - **authorization policy** mengevaluasi action, resource, attribute, context;
> > - **aplikasi** tetap memvalidasi aturan object-level dan bisnis.
> >
> > **Authenticated bukan berarti authorized.**
> >
> > ### Network Policy
> >
> > Network policy mengurangi jalur serangan dan eksfiltrasi: mulai dari **default deny** ingress dan egress, izinkan hanya dependency yang dibutuhkan. NetworkPolicy standar mengatur peer dan port L3/L4; kontrol domain/DNS butuh ekstensi. Pastikan **CNI benar-benar menegakkannya** dan uji efeknya. Manifest tanpa implementasi penegak hanyalah niat.
> >
> > ### Lapisan yang Harus Sejalan
> >
> > ```mermaid
> > flowchart LR
> >     N["Network policy<br/>endpoint mana yang bisa connect"] --> M["mTLS<br/>identity mana yang bisa bikin channel"]
> >     M --> Z["Authorization<br/>operasi apa yang boleh"]
> >     Z --> P["Application policy<br/>object/transaksi mana"]
> > ```
> >
> > Nyatakan **satu call graph** yang diinginkan di semua lapisan dan nilai komponen bersama serta failure mode. **Jangan jadikan source IP satu-satunya identitas service.**
> >
> > ### Isolasi Container
> >
> > Container berbagi **kernel**, bukan batas setara mesin terpisah. Namespaces membatasi visibilitas, cgroups membatasi resource, capabilities dan **seccomp** mengecilkan attack surface kernel, read-only filesystem mengurangi persistence, non-root/rootless/user namespace mengurangi privilege berbeda. Untuk **hostile tenant** mungkin perlu sandboxed runtime atau VM.
> >
> > ### Pod Security Context
> >
> > - jalankan sebagai **non-root** dengan UID/GID jelas;
> > - `allowPrivilegeEscalation: false`;
> > - **drop ALL capabilities** (profil Restricted hanya boleh menambah `NET_BIND_SERVICE`);
> > - read-only root filesystem bila memungkinkan;
> > - seccomp, batasi host namespace, device, mount.
> >
> > Setiap exception harus menyebut capability yang dibutuhkan dan **compensating control**.
> >
> > ### Multi-Tenancy dan Blast Radius
> >
> > Namespace adalah scope administratif, **bukan otomatis boundary kuat**. Pisahkan identity, policy, quota, network, secret, observability; pakai node terpisah atau sandboxed runtime untuk isolasi kuat; lindungi resource cluster-scoped; cegah noisy neighbor; definisikan containment per tenant. Klaim isolasi harus menyebut **lapisan yang dilindungi dan komponen yang dibagi**.

> [!cornell] #### Summary
>
> Keamanan antar layanan memerlukan **network policy, mTLS, authorization, dan application policy** yang menggambarkan call graph yang sama. Container hanyalah isolasi **shared-kernel** yang diperkeras lewat security context; namespace saja tidak cukup untuk tenant yang bermusuhan.

> [!ad-libitum]- Additional Information
>
> #### Sandboxed Runtime
> **gVisor** mengintersep syscall dengan kernel user-space; **Kata Containers** menjalankan tiap pod dalam micro-VM. Keduanya dipilih lewat `RuntimeClass`.
>
> #### Proyek Eksplorasi Mandiri
> 1. Terapkan default-deny NetworkPolicy lalu buktikan dengan `curl` bahwa trafik ditolak; ulangi pada CNI yang tidak mendukung.
> 2. Buat pod yang memenuhi profil Restricted.
>
> #### Bacaan Lanjutan
> - NIST SP 800-204A dan 800-204B
> - Kubernetes, *Multi-tenancy*
