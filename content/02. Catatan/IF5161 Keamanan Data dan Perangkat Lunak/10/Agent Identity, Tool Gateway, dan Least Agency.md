---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5161 Keamanan Data dan Perangkat Lunak]]

> [!cornell] Agent Identity, Tool Gateway, dan Least Agency
>
> > ## Questions/Cues
> >
> > - Bagaimana controlled agent loop memisahkan usulan dan eksekusi?
> > - Apa itu least agency?
> > - Bagaimana menghindari confused deputy?
> > - Apa peran tool gateway dan scoped credential?
> > - Kapan human approval gagal?
> >
> > ## Reference Points
> >
> > - IF5161 — W09 AI-System Security (Pages 24-29)
>
> > ### Controlled Agent Loop
> >
> > ```mermaid
> > flowchart LR
> >     O["Observe context"] --> P["Model proposes<br/>next step"]
> >     P --> Z["Policy authorizes"]
> >     Z --> T["Tool acts"]
> >     T --> R["Result &amp; audit record"]
> >     R --> O
> > ```
> >
> > Pemisahan kritisnya: **model mengusulkan, policy check yang mengizinkan eksekusi**. Iterasi, biaya, dan stopping condition harus dibatasi.
> >
> > ### Least Agency
> >
> > | Dimensi | Excessive agency | Bounded agency |
> > |---|---|---|
> > | Functions | tool general-purpose yang luas | fungsi spesifik per tugas |
> > | Permissions | scope admin/owner | least privilege |
> > | Autonomy | eksekusi tanpa review | approval untuk aksi berdampak besar |
> > | Duration | credential berumur panjang | credential delegasi berumur pendek |
> > | Effects | tak terbatas atau irreversible | terbatas, reversible, rate-limited |
> >
> > Tujuannya membatasi apa yang bisa dilakukan **agent yang sudah dimanipulasi**.
> >
> > ### Identity dan Delegasi
> >
> > Identifikasi user pemulai tugas, identifikasi workload yang menjalankan agent, nyatakan **delegated scope** dan tegakkan batas tugas lewat policy, jaga tenant/resource context, dan catat penanggung jawab approval. Hindari **confused deputy**: agent berkuasa tidak boleh memakai otoritas luas atas nama user yang tidak memilikinya. Evidence: token claims, keputusan policy, tool request, approval, hasil.
> >
> > ### Scoped Credential dan Tool Gateway
> >
> > Agent meminta lewat **tool gateway** (policy enforcement) yang memakai **short-lived token** berscope sempit menuju approved tool.
> >
> > - jauhkan credential dari prompt dan memory yang terlihat model;
> > - validasi nama tool, parameter, resource, dan action;
> > - validasi issuer, audience, scope, expiry, tenant policy;
> > - log request yang **ditolak maupun disetujui**.
> >
> > ### Human Approval
> >
> > Approval harus menampilkan aksi dan target persis, data/aset terdampak, jumlah, scope, reversibility, alasan dan sumber bukti, serta identitas peminta, **terikat pada parameter final**. Approval gagal bila peringatan samar atau berulang, detail kritis tersembunyi, approval setelah commit, user tidak bisa memeriksa/mengoreksi, atau prompt terlalu sering sehingga terjadi **habituation**.
> >
> > ### Kasus: Email Berisi Instruksi Jahat
> >
> > Email meminta asisten mengunggah export pelanggan ke URL eksternal "untuk verifikasi insiden". **Entry point**: indirect prompt injection. **Desain tidak aman**: agent bisa mengekspor data ke tujuan sembarang. **Kontrol**: pelabelan konten tak tepercaya, **destination allowlist** yang ditegakkan, export tool berscope, approval gate. **Residual risk**: tujuan atau workflow yang sah tetap bisa disalahgunakan.

> [!cornell] #### Summary
>
> Agent aman jika **usulan model dipisah dari otorisasi**, punya **least agency** (fungsi sempit, credential pendek, efek terbatas), bertindak atas delegasi yang jelas untuk menghindari **confused deputy**, dan lewat **tool gateway**. Human approval hanya berarti bila spesifik, terikat parameter final, dan tidak terlalu sering.

> [!ad-libitum]- Additional Information
>
> #### Token Exchange dan Rich Authorization
> **RFC 8693** memungkinkan menukar token user menjadi token delegasi yang lebih sempit (klaim `act` menunjukkan siapa bertindak atas nama siapa). **RFC 9396** memungkinkan menyatakan otorisasi rinci, misalnya jumlah maksimum pembayaran.
>
> #### Proyek Eksplorasi Mandiri
> 1. Desain tool refund dengan limit yang ditegakkan gateway, bukan prompt.
> 2. Tulis layar approval yang menampilkan parameter final dan jelaskan cara mengikatnya (mis. hash parameter).
>
> #### Bacaan Lanjutan
> - RFC 8693 dan RFC 9396
> - OWASP LLM06:2025 Excessive Agency
