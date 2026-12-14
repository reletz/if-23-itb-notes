---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5161 Keamanan Data dan Perangkat Lunak]]

> [!cornell] Governance Risiko dan Secure by Design
>
> > ## Questions/Cues
> >
> > - Bagaimana governance menghubungkan security dengan risiko perusahaan?
> > - Apa beda appetite, tolerance, dan limit?
> > - Siapa risk owner, system owner, control owner?
> > - Apa maksud secure by design?
> > - Bagaimana risk register menjadi assurance plan?
> >
> > ## Reference Points
> >
> > - IF5161 — W15 Integrated Security Assurance and Governance (Pages 25-30)
>
> > ### Governance dan Enterprise Risk
> >
> > Prioritas keamanan berasal dari **mission, stakeholder, kewajiban, dan risk strategy**: konteks organisasi menentukan outcome kritis; strategi risiko menentukan appetite, tolerance, prioritas; role menentukan otoritas; policy mengubah strategi menjadi perilaku; oversight menilai performa, exception, perubahan. **Governance menentukan claim mana yang penting dan siapa berhak menerima residual risk.**
> >
> > ### Terminologi Batas Risiko
> >
> > | Istilah | Arti |
> > |---|---|
> > | **Appetite** | jenis dan jumlah risiko yang bersedia diambil organisasi |
> > | **Tolerance** | risiko yang dapat diterima untuk objektif tertentu |
> > | **Limit** | ambang untuk aksi/eskalasi |
> > | **Exception** | penyimpangan terotorisasi dengan scope, syarat, review |
> > | **Trigger** | observasi yang membuka kembali keputusan |
> >
> > ### Peran
> >
> > ```mermaid
> > flowchart LR
> >     CO["Control owner<br/>operasikan safeguard"] --> SO["System owner<br/>jaga sistem &amp; assurance package"]
> >     SO --> AS["Assessor<br/>evaluasi independen"]
> >     AS --> AO["Authorizing official<br/>terima / tolak risiko"]
> >     RO["Risk owner<br/>koordinasi treatment"] --> AO
> > ```
> >
> > **Tanggung jawab implementasi bukan wewenang menerima business harm.**
> >
> > ### Secure by Design
> >
> > Produsen harus mengurangi kebutuhan user mengompensasi default tak aman: **secure default**, minimalkan kapabilitas berprivilege dan terekspos, **hilangkan seluruh kelas vulnerability** bila bisa, berikan evidence dan kontrol transparan, anggap outcome keamanan pelanggan sebagai tanggung jawab produk.
> >
> > ### Trade-off Harus Eksplisit
> >
> > Isolasi kuat menambah latency dan kompleksitas; mekanisme privasi mengurangi observability/utility; immutability membatasi koreksi dan penghapusan; otoritas darurat cepat mengurangi transparansi governance; **fail-closed** ketat menurunkan availability. Desain yang dapat dipertahankan menyebut **siapa menerima manfaat dan biaya**.
> >
> > ### Dari Risk Register ke Assurance Plan
> >
> > Loss scenario (mengapa penting) → claim (outcome) → control (mekanisme dan owner) → evidence (cara menilai) → treatment, deadline, trigger (aksi governance). Catatan risiko, assurance, dan aksi **saling merujuk**.

> [!cornell] #### Summary
>
> Governance menerjemahkan misi menjadi **appetite, tolerance, limit**, menetapkan siapa berwenang menerima risiko, dan menuntut produk **secure by design** dengan trade-off eksplisit. Risk register menjadi actionable bila terhubung ke claim, control, evidence, dan keputusan.

> [!ad-libitum]- Additional Information
>
> #### NIST CSF 2.0
> Enam fungsi: **Govern, Identify, Protect, Detect, Respond, Recover**. *Govern* baru ditambahkan di versi 2.0 dan memayungi lima lainnya.
>
> #### Proyek Eksplorasi Mandiri
> 1. Tulis pernyataan appetite, tolerance, dan limit untuk layanan pembayaran.
> 2. Ubah tiga baris risk register menjadi entri assurance plan.
>
> #### Bacaan Lanjutan
> - NIST CSF 2.0 dan SP 800-37 Rev. 2
> - CISA, *Secure by Design*
