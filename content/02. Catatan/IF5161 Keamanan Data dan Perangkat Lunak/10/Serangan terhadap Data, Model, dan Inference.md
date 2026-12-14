---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5161 Keamanan Data dan Perangkat Lunak]]

> [!cornell] Serangan terhadap Data, Model, dan Inference
>
> > ## Questions/Cues
> >
> > - Apa beda training-data poisoning dan RAG corpus poisoning?
> > - Mengapa evaluasi data bersih bisa melewatkan backdoor?
> > - Evidence apa untuk supply chain model?
> > - Apa beda model extraction, membership inference, dan data extraction?
> > - Bagaimana menghadapi adversarial input?
> >
> > ## Reference Points
> >
> > - IF5161 — W09 AI-System Security (Pages 12-15)
>
> > ### Data Poisoning
> >
> > Bedakan tahap yang terkena:
> >
> > - **Training-data poisoning**: memanipulasi data training atau fine-tuning.
> > - **RAG corpus poisoning**: memanipulasi konten yang di-retrieve; **weight model tidak perlu berubah**.
> >
> > Tujuannya bisa **availability** (menurunkan performa umum) atau **integrity** (perilaku salah yang tertarget). Mekanisme **backdoor** memakai *trigger* yang mengaktifkan perilaku pilihan attacker, sehingga **evaluasi dengan data bersih bisa melewatkannya**.
> >
> > ```mermaid
> > flowchart LR
> >     C["Clean samples"] --> T["Training / fine-tuning"]
> >     P["Poisoned samples"] --> T
> >     T --> M["Altered model behavior"]
> > ```
> >
> > ### Model Tampering dan Supply Chain
> >
> > | Input supply chain | Evidence yang dibutuhkan |
> > |---|---|
> > | pretrained model dan adapter | asal dan lisensi |
> > | dataset dan evaluation set | digest dan signature |
> > | library dan inference runtime | riwayat evaluasi |
> > | model repository dan deployment image | versi dan konfigurasi disetujui, record perubahan dan akses |
> >
> > **Model provenance mendukung identitas, bukan membuktikan perilaku aman** di semua konteks.
> >
> > ### Serangan lewat Query
> >
> > | Serangan | Tujuan | Mitigasi |
> > |---|---|---|
> > | **Model extraction** | memulihkan informasi model atau membangun tiruan fungsional | query control, rate limit, anomaly detection |
> > | **Membership inference** | menebak apakah suatu record ikut training | privacy evaluation, minimization, DP yang benar |
> > | **Training-data extraction** | memulihkan konten sensitif yang dihafal model | memorization test, data governance, filtering sebagai defense in depth |
> >
> > API bisa menjaga kerahasiaan weight tetapi tetap **membocorkan perilaku atau informasi training**.
> >
> > ### Adversarial Input saat Inference
> >
> > Kasusnya: **evasion input**, adversarial example pada classifier, **jailbreak prompt**, dan context yang sengaja dimanipulasi. *Natural distribution shift* dan input rusak adalah masalah robustness yang belum tentu serangan. Pertanyaan keamanannya: **apakah sistem membatasi efek atau gagal dengan aman ketika input/output tidak bisa dipercaya?** Evidence: adversarial test, stress test, log abstention dan fallback, serta calibrated uncertainty bila relevan.

> [!cornell] #### Summary
>
> **Poisoning** bisa menyerang data training atau korpus RAG, dan backdoor bisa lolos dari evaluasi bersih. Model dan dataset butuh **provenance**, tetapi provenance bukan bukti perilaku aman. Lewat query, attacker dapat melakukan **extraction** dan **membership inference**; terhadap adversarial input, sistem harus membatasi efek dan fail safely.

> [!ad-libitum]- Additional Information
>
> #### Format Model Berbahaya
> File model berbasis **pickle** dapat mengeksekusi kode saat di-load. Format seperti **safetensors** hanya menyimpan tensor sehingga lebih aman.
>
> #### Proyek Eksplorasi Mandiri
> 1. Sisipkan backdoor trigger pada classifier gambar kecil dan bandingkan akurasi bersih dengan attack success rate.
> 2. Coba library Adversarial Robustness Toolbox untuk membuat evasion example.
>
> #### Bacaan Lanjutan
> - NIST AI 100-2e2025, *Adversarial Machine Learning: A Taxonomy and Terminology*
> - Gu et al., *BadNets*
