---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5161 Keamanan Data dan Perangkat Lunak]]

> [!cornell] Prompt Injection, RAG, dan Output Handling
>
> > ## Questions/Cues
> >
> > - Apa itu prompt injection dan mengapa berhasil?
> > - Apa beda direct dan indirect injection?
> > - Mengapa system prompt bukan access control?
> > - Di mana titik serang pipeline RAG?
> > - Bagaimana menangani output model?
> >
> > ## Reference Points
> >
> > - IF5161 — W09 AI-System Security (Pages 17-22)
>
> > ### Prompt Injection
> >
> > **Prompt injection** terjadi ketika input tak tepercaya mengubah perilaku atau output model sehingga **melanggar policy aplikasi**. Ia berhasil karena konten tak tepercaya bisa ditafsirkan sebagai instruksi; role dan delimiter tidak menjamin pemisahan; decoding deterministik tidak menjamin keamanan. Dampak: policy bypass, kebocoran informasi, permintaan tool tak sah, manipulasi output downstream.
> >
> > ```mermaid
> > flowchart LR
> >     D["Direct:<br/>prompt jahat dari user"] --> A["AI application"]
> >     I["Indirect:<br/>dokumen/email jahat<br/>yang dibaca sistem"] --> A
> >     A --> X["Policy violation atau<br/>unsafe action"]
> > ```
> >
> > Keduanya mengeksploitasi kebingungan antara **instruksi dan data**.
> >
> > ### Pisahkan Penegakan
> >
> > | Desain lemah | Desain lebih kuat |
> > |---|---|
> > | system prompt berisi secret | policy enforcement eksternal |
> > | teks prompt mendefinisikan authorization | identity dan authorization context eksplisit |
> > | model mengizinkan tool call-nya sendiri | tool parameter bertipe dan divalidasi |
> > | teks retrieval bisa menimpa policy | secret berada di luar context model |
> >
> > System prompt boleh **mengarahkan** perilaku, tetapi **tidak boleh menjadi satu-satunya access control**.
> >
> > ### Attack Surface RAG
> >
> > Pipeline: *knowledge source → ingestion/chunking → embedding index → retrieval → model context*. Risiko: konten sumber beracun atau basi, provenance dan integrity check tidak ada, **retrieval lintas tenant/role**, instruksi jahat dalam dokumen, dan pengungkapan context berlebihan.
> >
> > ### Access-Control Mismatch
> >
> > Pola gagal: user mengirim query sah → retriever mencari di **shared index** → chunk mengandung data di luar role user → model merangkum konten tak berwenang. Kontrol: propagasi identity user dan tenant, **permission-aware retrieval**, otorisasi chunk **sebelum** masuk context, cek ulang ACL terkini dan **deny bila tidak diketahui**, log ID dokumen, dan uji kasus akses ditolak.
> >
> > ### Improper Output Handling
> >
> > Output model adalah **data tak tepercaya** bagi konsumen downstream (command, query, UI, email, transaksi):
> >
> > - validasi struktur dan nilai yang diizinkan;
> > - encode sesuai destination context;
> > - pakai **parameterized interface**, bukan command hasil generate;
> > - **wajibkan authorization untuk setiap efek**, setinggi apa pun confidence model.

> [!cornell] #### Summary
>
> **Prompt injection** (direct atau indirect) tidak bisa dicegah hanya dengan prompt, sehingga authorization harus ditegakkan **di luar model**. Pada **RAG**, chunk harus diotorisasi sesuai identity user sebelum masuk context. Output model diperlakukan sebagai **input tak tepercaya**: divalidasi, di-encode, dan diotorisasi.

> [!ad-libitum]- Additional Information
>
> #### OWASP Top 10 for LLM 2025
> LLM01 Prompt Injection, LLM05 Improper Output Handling, LLM06 Excessive Agency, LLM07 System Prompt Leakage, LLM08 Vector and Embedding Weaknesses.
>
> #### Proyek Eksplorasi Mandiri
> 1. Bangun RAG kecil dengan dua tenant dan tulis negative test yang membuktikan isolasi.
> 2. Tanam instruksi tersembunyi dalam dokumen lalu amati apakah model mengikutinya.
>
> #### Bacaan Lanjutan
> - OWASP Top 10 for LLM Applications 2025
> - Lewis et al., *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks*
