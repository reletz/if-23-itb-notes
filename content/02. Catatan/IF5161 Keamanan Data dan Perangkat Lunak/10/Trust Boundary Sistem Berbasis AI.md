---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5161 Keamanan Data dan Perangkat Lunak]]

> [!cornell] Trust Boundary Sistem Berbasis AI
>
> > ## Questions/Cues
> >
> > - Apa beda software konvensional dan sistem AI-enabled?
> > - Aset apa saja sepanjang AI lifecycle?
> > - Bagaimana alur aplikasi AI end-to-end?
> > - Apa saja content boundary dan authority boundary?
> > - Bagaimana threat modeling sistem AI?
> >
> > ## Reference Points
> >
> > - IF5161 — W09 AI-System Security (Pages 2-10)
>
> > ### Kasus Pembuka
> >
> > Sebuah asisten operasional AI dapat membaca kebijakan internal dan rekam pelanggan, membaca email dan tiket insiden, mengkueri resource cloud, memanggil remediation tool, dan menyiapkan transaksi. Banyak hal bisa salah **walaupun modelnya tidak punya vulnerability yang diketahui**.
> >
> > ### Konvensional vs AI-Enabled
> >
> > | Aspek | Konvensional | AI-enabled |
> > |---|---|---|
> > | Perilaku | logika eksplisit | learned behavior + logika aplikasi |
> > | Interpretasi input | parsing dan aturan | representasi terlatih, interpretasi kontekstual |
> > | Dependency | kode, library, service | model, data, prompt, embedding, tool |
> > | Failure | logika, state, concurrency | ditambah learned error dan kegagalan peka konteks |
> > | Authority | kode memanggil fungsi | **output model bisa memengaruhi tool call** |
> >
> > Analisis keamanan harus mencakup **seluruh sistem AI**, bukan hanya model.
> >
> > ### Aset Sepanjang Lifecycle
> >
> > Lifecycle: *Data → Train/adapt → Model registry → Deploy → Use and monitor*.
> >
> > - **Tersimpan dan berversi**: training/evaluation data, weights dan adapter, metadata registry dan provenance, retrieval corpus dan embedding.
> > - **Saat runtime**: prompt, context, memory, definisi tool dan credential, intermediate state, output, action, audit record.
> >
> > ### Alur End-to-End
> >
> > ```mermaid
> > flowchart LR
> >     U["User"] --> O["Application orchestrator"]
> >     O --> M["Model<br/>(proposal/output)"]
> >     M --> O
> >     O --> R["Authorized retriever"] --> K["Knowledge sources"]
> >     O --> G["Tool gateway"] --> X["External systems"]
> > ```
> >
> > **Model hanya mengusulkan**; kode aplikasi yang memanggil interface terotorisasi. Konten hasil retrieval dan hasil tool kembali lewat orchestrator, dan setiap akses diatur oleh identity, tenant context, dan policy.
> >
> > ### Trust Boundary Khas AI
> >
> > | Content boundary | Authority boundary |
> > |---|---|
> > | user instruction vs system instruction | user identity vs agent identity |
> > | approved source vs instruksi tersisip tak tepercaya | model suggestion vs approved action |
> > | fakta hasil retrieval vs perintah yang bisa dieksekusi | tenant data vs shared embedding index |
> > | output model vs perintah aplikasi | tool scope vs credential scope |
> >
> > **Menyetujui sebuah sumber tidak berarti memberinya otoritas instruksi**; akses dan aksi harus ditegakkan **di luar model**.
> >
> > ### Threat Model
> >
> > | Pertanyaan | Contoh asisten operasional |
> > |---|---|
> > | Assets | records, model, prompt, credential, action, audit trail |
> > | Adversaries | user jahat, penulis konten, insider, supplier terkompromi |
> > | Capabilities | kirim prompt, memengaruhi dokumen, melihat output, memanggil API |
> > | Security claims | data isolation, bounded authority, approval, traceability |
> > | Evidence | access log, provenance, keputusan policy, test, insiden |
> >
> > Aturan: **nyatakan kemampuan adversary sebelum memilih kontrol**.

> [!cornell] #### Summary
>
> Sistem AI menambah aset (model, prompt, embedding, tool) dan kegagalan yang peka konteks, sehingga yang diamankan adalah **seluruh sistem**. Dua jenis boundary penting: **content boundary** (data vs instruksi) dan **authority boundary** (usulan model vs aksi yang disetujui). Kontrol akses ditegakkan di luar model.

> [!ad-libitum]- Additional Information
>
> #### NIST AI RMF
> AI Risk Management Framework punya empat fungsi: **GOVERN, MAP, MEASURE, MANAGE**. NIST AI 600-1 adalah profil khusus generative AI.
>
> #### Proyek Eksplorasi Mandiri
> 1. Gambar DFD asisten operasional dan tandai tiap content serta authority boundary.
> 2. Petakan aset asisten tersebut ke STRIDE.
>
> #### Bacaan Lanjutan
> - NIST AI 100-1, *AI Risk Management Framework*
> - MITRE ATLAS (atlas.mitre.org)
