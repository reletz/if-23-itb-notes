---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5161 Keamanan Data dan Perangkat Lunak]]

> [!cornell] Governance, Regulatory Assurance, dan Kasus Payment Service
>
> > ## Questions/Cues
> >
> > - Apa peran SSDF dan SAMM?
> > - Bagaimana traceability regulasi ke teknis?
> > - Apa isi evidence dossier?
> > - Siapa yang berhak menerima risiko?
> > - Bagaimana keputusan lengkap kasus payment service?
> >
> > ## Reference Points
> >
> > - IF5161 — W12 Product Security Response (Pages 34-43)
>
> > ### Framework dan Maturity
> >
> > **SSDF** mengorganisasi praktik secure development; **SAMM** menyediakan maturity model (governance, design, implementation, verification, operations). Keduanya **tidak membuktikan produk tertentu aman**: maturity tinggi bisa berdampingan dengan vulnerability serius.
> >
> > ### Regulatory-to-Technical Traceability
> >
> > ```mermaid
> > flowchart LR
> >     O["Obligation"] --> S["Scope"] --> C["Control"] --> E["Evidence"] --> W["Owner"] --> H["Change update"]
> > ```
> >
> > Obligation (apa yang harus dicapai, dilaporkan, disimpan, dikomunikasikan), scope (produk, data, pelanggan, yurisdiksi), control, evidence, owner, dan cara mapping diperbarui. **Dokumen policy saja tidak membuktikan kontrol beroperasi.**
> >
> > ### Evidence Dossier
> >
> > Laporan asli dan koordinasi; lingkungan validasi, artifact reproduksi, analisis versi; rasional severity/threat/exposure/impact; fix, mitigasi, test, release, deployment, adopsi; advisory, notifikasi, exception, approval; RCA, pencegahan, kriteria closure, residual risk. Evidence harus menjaga **konteks keputusan**, bukan sekadar menumpuk dokumen.
> >
> > ### Siapa Menerima Risiko
> >
> > | Peran | Wewenang |
> > |---|---|
> > | Engineer | analisis teknis |
> > | Product owner | trade-off delivery dalam batas delegasi |
> > | Security | independent challenge, interpretasi policy |
> > | Executive / risk owner | exception berdampak besar |
> > | Legal & komunikasi | kewajiban dan pernyataan eksternal |
> > | Audit | integritas evidence dan proses |
> >
> > Yang menerima risiko harus **mengendalikan atau mewakili objektif yang dipertaruhkan**.
> >
> > ### Kasus Payment Service
> >
> > Jawabannya adalah **decision package**, bukan "CVSS 9.8 berarti patch sekarang": validasi reachability, petakan versi dan konfigurasi, dapatkan versi/vector CVSS lalu nilai threat, KEV/EPSS, exposure, impact terpisah, uji kompatibilitas patch dan tentukan mitigasi sementara, koordinasikan advisory/release/monitoring, catat exception dan risk owner bagi yang tak bisa patch.
> >
> > Klaim yang diajukan: versi terdampak teridentifikasi dengan confidence tertentu; mitigasi memblokir precondition exploit; fix menghilangkan perilaku rentan tanpa regresi tak bisa diterima; pelanggan menerima panduan actionable; residual exposure dimiliki, dipantau, berbatas waktu. **Tiap klaim butuh verifier, evidence, limitasi.**
> >
> > ### Lima Tes Jawaban Defensible
> >
> > **Traceability** (keputusan mengikuti evidence), **coverage** (versi dan konteks pelanggan), **causality** (kontrol memutus kapabilitas konkret), **accountability** (owner, deadline, escalation), **falsifiability** (evidence apa yang akan mengubah keputusan).
> >
> > ### Learning Loop
> >
> > Discover → validate dan scope → prioritize → remediate → communicate dan ukur adopsi → analisis root cause dan perbarui requirement, arsitektur, test, pipeline, runtime. Tujuannya bukan nol laporan, melainkan **exposure lebih singkat dan sebab berulang lebih sedikit**.

> [!cornell] #### Summary
>
> SSDF dan SAMM mendukung klaim kapabilitas, tetapi assurance produk butuh **evidence produk**. Kewajiban regulasi ditelusuri sampai kontrol dan bukti, risiko diterima oleh pemilik yang berwenang, dan keputusan yang baik lulus uji **traceability, coverage, causality, accountability, falsifiability**.

> [!ad-libitum]- Additional Information
>
> #### Regulasi yang Relevan
> **UU PDP** (UU 27/2022) mewajibkan pemberitahuan kegagalan pelindungan data dalam 3×24 jam. **EU Cyber Resilience Act** mewajibkan produsen melaporkan vulnerability yang dieksploitasi aktif. Cek teks resmi untuk detail kewajiban.
>
> #### Latihan Kelompok
> Ambil kasus dengan sinyal bertentangan: daftar fakta yang hilang, pisahkan severity, likelihood, exposure, impact, patchability, tetapkan aksi, owner, evidence closure, satu residual risk, dan re-evaluation trigger.
>
> #### Bacaan Lanjutan
> - OWASP SAMM Model
> - NIST SP 800-218 (SSDF)
