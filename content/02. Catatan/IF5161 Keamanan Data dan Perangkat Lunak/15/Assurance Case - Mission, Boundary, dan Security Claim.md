---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5161 Keamanan Data dan Perangkat Lunak]]

> [!cornell] Assurance Case - Mission, Boundary, dan Security Claim
>
> > ## Questions/Cues
> >
> > - Apa empat hasil keputusan otorisasi?
> > - Mengapa keberadaan kontrol belum berarti assurance?
> > - Bagaimana memulai dari unacceptable loss?
> > - Apa ciri top-level claim yang baik?
> > - Apa struktur claim, argument, evidence?
> >
> > ## Reference Points
> >
> > - IF5161 — W15 Integrated Security Assurance and Governance (Pages 2-16)
>
> > ### Keputusan Go-Live
> >
> > Skenario: rumah sakit mengusulkan workflow klinis berbantuan AI di cloud, TEE, API, dan audit layer DLT. Ada empat pilihan operasional (kerangka ajar berbasis NIST RMF):
> >
> > | Keputusan | Arti |
> > |---|---|
> > | **Operate** | risiko diterima dalam kondisi yang dinyatakan |
> > | **Operate with constraints** | batasi populasi, fungsi, data, atau nilai transaksi |
> > | **Remediate before operation** | klaim material belum cukup didukung |
> > | **Stop / withdraw** | exposure tak dapat diterima |
> >
> > Reassessment adalah **proses** membuka kembali keputusan, bukan hasil kelima. Otorisasi keamanan siber tidak menggantikan validasi klinis.
> >
> > ### Assurance Lebih dari Kontrol Ada
> >
> > **Functionality** (kapabilitas menjawab kebutuhan), **correctness** (implementasi sesuai spesifikasi), **effectiveness** (mencapai tujuan di lingkungan), **coverage** (aset, jalur, lifecycle material tercakup), **confidence** (evidence sebanding konsekuensi).
> >
> > ### Mission, Boundary, Stakeholder
> >
> > - Mulai dari mission outcome dan **unacceptable loss** dalam bahasa operasional (konsekuensi, durasi, skala, reversibility), **bukan dari teknologi atau label compliance**.
> > - **Boundary**: user dan third party; software, model, data, key, policy, interface; tahap development sampai retirement; layanan eksternal; yurisdiksi dan kondisi operasi. Boundary ambigu menghasilkan assurance case yang indah tapi tak bisa ditindaklanjuti.
> > - **Peran**: asset owner, system owner, control owner, risk owner; affected user bisa menanggung harm tanpa punya otoritas. Dalam NIST RMF **authorizing official** yang memutuskan.
> >
> > ### Security Claim
> >
> > Claim harus **bounded, falsifiable, terikat harm**: menyebut sistem dan outcome, adversary/failure in scope, konteks dan asumsi, properti dan batas yang diterima, serta keputusan yang didukung. "**Secure**" bukan claim.
> >
> > ### Claim–Argument–Evidence
> >
> > ```mermaid
> > flowchart TB
> >     T["Top claim"] --> D["Design: arsitektur membatasi authority &amp; data flow"]
> >     T --> I["Implementation: artifact merealisasikan desain"]
> >     T --> P["Deployment: yang disetujui yang berjalan"]
> >     T --> O["Operation: monitoring &amp; response menjaga asumsi"]
> >     T --> G["Governance: perubahan &amp; exception terkendali"]
> > ```
> >
> > Elemen: **claim, argument, context, evidence, defeater**. Evidence baru menjadi assurance lewat **argumen eksplisit**. Asumsi (sensitivitas data, identity, perilaku dependency, kemampuan adversary, recovery time) adalah pernyataan berisiko yang **butuh owner dan trigger**.
> >
> > ### Trust Boundary dan Authority Map
> >
> > Tandai boundary identity/credential, data/privasi, build/deploy/runtime, instruksi AI/tool/human approval, ledger/oracle/bridge. Petakan **apa yang bisa disebabkan tiap identity** (CI/CD, cloud, model, API, verifier TEE, upgrade contract, break-glass). **Autentikasi kuat tidak menutupi kapabilitas berlebihan.**

> [!cornell] #### Summary
>
> Assurance case dimulai dari **unacceptable loss** dan boundary yang jelas, lalu **top claim** yang falsifiable dipecah menjadi subclaim design, implementation, deployment, operation, governance. Keputusan akhirnya operate, constrain, remediate, atau stop, dengan asumsi ber-owner dan authority map.

> [!ad-libitum]- Additional Information
>
> #### Goal Structuring Notation
> **GSN** menggambar assurance case sebagai Goal, Strategy, Context, Assumption, dan Solution. **CAE** (Claims-Arguments-Evidence) adalah alternatif yang lebih ringkas.
>
> #### Proyek Eksplorasi Mandiri
> 1. Tulis satu unacceptable loss dan top claim untuk aplikasi yang kamu buat.
> 2. Pecah menjadi lima subclaim dalam diagram GSN.
>
> #### Bacaan Lanjutan
> - SEI, *Assurance Cases Overview* dan *Arguing Security*
> - NIST SP 800-160v1r1 Appendix F
