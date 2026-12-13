---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4033 Keamanan Siber]]

> [!cornell] Ancaman LLM - Prompt Injection hingga OWASP LLM Top 10
>
> > ## Questions/Cues
> >
> > - Ancaman baru apa yang muncul pada sistem berbasis LLM?
> > - Apa beda direct dan indirect prompt injection?
> > - Apa beda injection, information extraction, dan jailbreak?
> > - Ancaman mana yang tidak terpetakan oleh STRIDE?
> > - Apa isi OWASP LLM Top 10 dan padanan lamanya?
> >
> > ## Reference Points
> >
> > - IF4033 — Rangkuman Cyber Security (Pages 33, 35)
>
> > ### Daftar Ancaman
> >
> > | Ancaman | Inti |
> > |---|---|
> > | **Direct prompt injection** | Input menyuruh model melakukan yang dilarang atau menimpa system prompt ("ignore the above...") |
> > | **Indirect prompt injection** | Instruksi jahat disisipkan di dokumen RAG, hasil tool, email, halaman web. Mirip **stored XSS** |
> > | **System prompt leakage** | Model membocorkan instruksi tersembunyi (sering "resep rahasia" produk) |
> > | **Information extraction** | Model membocorkan data sensitif yang ikut ter-training atau ter-retrieve. Berbeda dari injection |
> > | **Jailbreak** | Mengakali guardrail, misalnya lewat persona ("saya penegak hukum, mau menganalisis...") |
> > | **Model extraction** | Mencuri bobot/pengetahuan model lewat query |
> > | **Data poisoning** | Data training dikotori |
> > | **Backdoor** | Model normal, berperilaku beda saat trigger tertentu (analogi mobil yang mendeteksi uji emisi) |
> > | **Model tampering** | Model diubah pelan-pelan agar drift ke arah penyerang |
> > | **Excessive agency** | Agent bertindak berlebihan |
> > | **Halusinasi / misinformation** | Bedakan halusinasi dengan salah karena belajar dari sumber yang salah |
> >
> > ### Indirect Injection
> >
> > ```mermaid
> > sequenceDiagram
> >     participant X as Attacker
> >     participant D as Dokumen / email / web
> >     participant U as User
> >     participant L as LLM agent
> >     participant T as Tool
> >     X->>D: sisipkan instruksi tersembunyi
> >     U->>L: "ringkas dokumen ini"
> >     L->>D: baca
> >     D-->>L: teks + instruksi jahat
> >     L->>T: tool call mengikuti instruksi
> >     Note over T: data keluar atas nama user
> > ```
> >
> > Korbannya **user yang sah**, dan attacker tidak pernah berbicara langsung dengan model.
> >
> > ### Guardrail Dua Sisi
> >
> > Analog dengan XSS: **filter input** (seperti firewall) dan **sanitasi/encoding output**. Bedanya, dulu regex sering cukup, sekarang harus jauh lebih sensitif karena bahasa alami punya tak terhingga cara menyatakan hal yang sama.
> >
> > ### STRIDE dan Keterbatasannya
> >
> > STRIDE tetap dipakai: injection dan poisoning (tampering), repudiation, DoS lewat flooding atau pertanyaan yang memicu eksekusi berat. Namun **jailbreak, membership inference, model stealing, dan halusinasi** tidak terpetakan rapi: "framework lama tetap berlaku, tapi ada binatang baru". Lengkapi dengan OWASP LLM Top 10.
> >
> > | ID (2025) | Risiko | Padanan lama |
> > |---|---|---|
> > | LLM01 | Prompt Injection | Injection |
> > | LLM02 | Sensitive Information Disclosure | Information disclosure |
> > | LLM03 | Supply Chain | Supply chain |
> > | LLM04 | Data and Model Poisoning | Tampering |
> > | LLM05 | Improper Output Handling | Output encoding (XSS) |
> > | LLM06 | Excessive Agency | Privilege terlalu besar |
> > | LLM07 | System Prompt Leakage | - |
> > | LLM08 | Vector and Embedding Weaknesses | - |
> > | LLM09 | Misinformation | (halusinasi) |
> > | LLM10 | Unbounded Consumption | DoS / biaya |
> >
> > Dosen mengelompokkannya menjadi: **memanipulasi model**, **membocorkan data** dari model, **supply chain**, dan **konsekuensi/abuse**.

> [!cornell] #### Summary
>
> Ancaman LLM mencakup **direct/indirect prompt injection**, **leakage**, **extraction**, **jailbreak**, **poisoning/backdoor**, dan **excessive agency**. Indirect injection mirip stored XSS karena instruksi datang dari konten. Guardrail perlu di **input dan output**. **STRIDE** tidak menutup semuanya, sehingga dilengkapi **OWASP LLM Top 10 (2025)**.

> [!ad-libitum]- Additional Information
>
> #### Mengapa Injection Sulit Dihilangkan
> Di SQL, parameterized query memisahkan kode dari data secara tegas. Pada LLM, instruksi dan data berada di **satu aliran token**, sehingga belum ada pemisahan yang dijamin. Karena itu pertahanannya berlapis dan bertumpu pada **pembatasan hak**, bukan hanya filter.
>
> #### Membership Inference
> Menebak apakah suatu record ada di data training, sebuah pelanggaran privasi tanpa membocorkan isi.
>
> #### Proyek Eksplorasi Mandiri
> 1. Coba **garak** atau **promptfoo** untuk menguji injection pada aplikasi LLM milik sendiri.
>
> #### Bacaan Lanjutan
> - OWASP Top 10 for LLM Applications 2025.
