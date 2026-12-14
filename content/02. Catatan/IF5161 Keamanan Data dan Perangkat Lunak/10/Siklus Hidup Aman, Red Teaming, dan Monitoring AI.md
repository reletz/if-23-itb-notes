---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5161 Keamanan Data dan Perangkat Lunak]]

> [!cornell] Siklus Hidup Aman, Red Teaming, dan Monitoring AI
>
> > ## Questions/Cues
> >
> > - Bagaimana secure AI development lifecycle?
> > - Layer apa yang diuji saat AI red teaming?
> > - Apa yang dimonitor dan bagaimana meresponsnya?
> > - Bagaimana menyusun control-evidence matrix?
> > - Apa pesan utama keamanan sistem AI?
> >
> > ## Reference Points
> >
> > - IF5161 — W09 AI-System Security (Pages 31-36)
>
> > ### Secure AI Lifecycle
> >
> > ```mermaid
> > flowchart LR
> >     S["Scope &amp; design"] --> A["Acquire &amp; build"] --> E["Evaluate &amp; release"] --> O["Operate &amp; monitor"]
> >     O --> S
> > ```
> >
> > Governance dan risk management melintasi semua tahap (ini alur engineering ilustratif, bukan AI RMF resmi yang bersifat iteratif GOVERN, MAP, MEASURE, MANAGE). Kelola data, model, prompt, tool, dan supplier; evaluasi komponen **dan** perilaku end-to-end; rencanakan **retirement**, pencabutan akses, serta retensi/penghapusan data.
> >
> > ### Testing dan Red Teaming
> >
> > | Test layer | Kualitas evidence |
> > |---|---|
> > | perilaku model dan adversarial input | cakupan threat |
> > | prompt dan instruction hierarchy | setup test reproducible |
> > | retrieval isolation dan provenance | versi model dan konfigurasi |
> > | tool schema dan authorization | kriteria pass/fail |
> > | rantai serangan multi-step end-to-end | limitasi dan asumsi yang belum diuji |
> >
> > **Red-team run yang bersih tidak membuktikan tidak ada kelemahan.**
> >
> > ### Monitoring dan Incident Response
> >
> > | Observe | Detect | Respond and learn |
> > |---|---|---|
> > | metadata prompt dan retrieval | pelanggaran injection/policy | batasi aksi |
> > | tool request dan keputusan | scope, rate, tujuan tak lazim | cabut token, isolasi tool |
> > | versi model dan konfigurasi | drift dan perilaku tak terduga | rollback, evaluasi ulang |
> > | feedback dan insiden | pola kegagalan berulang | perbarui test dan threat model |
> >
> > Kendala privasi: kumpulkan evidence secukupnya **tanpa membuat gudang data sensitif baru**.
> >
> > ### Control dan Evidence Matrix
> >
> > | Claim | Control | Evidence | Limitasi |
> > |---|---|---|---|
> > | Hanya record terotorisasi | tenant-aware filtering | negative test, retrieval log | ACL basi atau error index |
> > | Aksi dalam scope | tool gateway, scoped token | keputusan policy, token claims | cacat tool |
> > | Aksi besar butuh approval | execution gate terikat parameter final | approver, parameter, record eksekusi | habituation, mismatch |
> > | Model yang disetujui yang jalan | signed artifact dan policy | digest, provenance, deployment record | perilaku disetujui tetap bisa tidak aman |
> >
> > ### Key Takeaways
> >
> > Amankan **sistem** bukan hanya model; perlakukan user input, konten retrieval, dan output model sebagai **tak tepercaya** untuk authorization; pisahkan usulan model dari eksekusi; beri agent fungsi terbatas dan credential berscope; hubungkan tiap claim dengan evidence, limitasi, dan residual risk.

> [!cornell] #### Summary
>
> Keamanan AI adalah proses **lifecycle**: desain, akuisisi, evaluasi, operasi, hingga retirement. Red teaming harus mencakup rantai end-to-end dan menyatakan limitasinya, monitoring harus bisa memicu pencabutan token atau rollback, dan setiap claim dipasangkan dengan **control, evidence, dan limitasi**.

> [!ad-libitum]- Additional Information
>
> #### Tool Red Teaming
> **PyRIT** (Microsoft), **garak**, dan **promptfoo** mengotomasi pengujian injection dan jailbreak. Hasilnya tetap perlu dinilai terhadap kriteria pass/fail yang jelas.
>
> #### Proyek Eksplorasi Mandiri
> 1. Untuk agent tiket refund: sebut tiga trust boundary, satu claim retrieval, satu claim refund tool, beserta evidence.
> 2. Jalankan garak pada model kecil dan dokumentasikan apa yang **tidak** diuji.
>
> #### Bacaan Lanjutan
> - NIST AI 600-1, *Generative AI Profile*
> - MITRE SAFE-AI, 2025
