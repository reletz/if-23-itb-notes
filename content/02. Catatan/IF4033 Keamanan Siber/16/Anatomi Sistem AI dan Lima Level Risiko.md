---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4033 Keamanan Siber]]

> [!cornell] Anatomi Sistem AI dan Lima Level Risiko
>
> > ## Questions/Cues
> >
> > - Bagaimana pengetahuan keamanan lama ditransfer ke sistem AI?
> > - Di mana "perilaku" sistem berada pada software klasik, ML, dan LLM?
> > - Apa lima level sistem AI dan risiko yang bertambah di tiap level?
> > - Mengapa RAG dipakai dan apa risiko sanitasinya?
> >
> > ## Reference Points
> >
> > - IF4033 — Rangkuman Cyber Security (Pages 32-34)
>
> > ### Transfer Knowledge
> >
> > Tidak ada yang benar-benar baru: tekniknya sama, bentuk dan trennya berbeda.
> >
> > - Buffer overflow → SQL injection → XSS → **prompt injection**: semuanya data yang diperlakukan sebagai instruksi.
> > - SQL injection yang diperluas → **information extraction**.
> > - Aset baru (bobot model) → **model extraction**.
> >
> > Tetap pakai **STRIDE, attack surface, trust boundary**, lalu petakan ke kontrol ISO 27002.
> >
> > ### Di Mana Perilaku Sistem Berada
> >
> > | | Software klasik | ML / deep learning | LLM |
> > |---|---|---|---|
> > | Ditentukan oleh | Kode, konfigurasi | Data + bobot | Data + bobot + teks runtime (prompt, konteks, tools) |
> > | Hidup di | Kode | Data pipeline + model | + prompt, context, memory, tools |
> > | Repeatable? | Ya | Mostly, bisa drift | Tidak deterministik |
> > | Input | Terstruktur | Terstruktur | Teks bebas (salah ketik pun dimengerti) |
> > | Yang memilih aksi berikutnya | Kode kita | Kode kita | **Model** (output bisa berupa tool call) |
> > | Trust boundary | Kode/infra | Data pipeline + API | + konteks, retrieved docs, tool output, agent lain |
> > | Kegagalan khas | Bug | Drift, poisoning, evasion | + injection, excessive agency, halusinasi |
> > | Assurance | Testing | Akurasi, robustness | Audit desain dan proses, mirip uji klinis obat |
> >
> > - **Concept drift**: makna label berubah seiring waktu (ukuran "sopan" dulu berbeda dengan sekarang).
> > - Yang masuk ke model bukan string kita saja, melainkan hasil **enrichment** (system prompt, memory, query enrichment) dan embedding, sehingga pertanyaan sama bisa dijawab berbeda.
> > - System prompt, instruction, memory, guardrail: **semuanya konteks**.
> > - Software dulu dijual "as-is, risiko tanggung sendiri". Dosen menilai era itu akan berakhir.
> >
> > ### Lima Level Sistem AI
> >
> > ```mermaid
> > flowchart LR
> >     A["A: LLM saja"] --> B["B: + RAG"] --> C["C: + tools,<br/>workflow tetap"] --> D["D: Agent,<br/>plan dinamis"] --> E["E: Multi-agent"]
> > ```
> >
> > Risiko level bawah **tetap ada** di level atas, ditambah risiko web/API/mobile biasa: *"we are advancing the things and keep piling the problems."*
> >
> > | Level | Risiko yang bertambah |
> > |---|---|
> > | **A** LLM (Q&A) | Bocor data, halusinasi, misuse, system prompt extraction, direct injection |
> > | **B** + RAG | Indirect injection dari dokumen, poisoned documents, retrieval mengembalikan file yang user tak berhak lihat, sitasi membocorkan chunk |
> > | **C** + tools, fixed plan | Tool berhak lebih besar dari kebutuhan; model memilih argumen lalu membaca data user lain; output model masuk ke query/command; fetch tool diarahkan ke alamat internal (SSRF) |
> > | **D** Agent, loop | Model memilih tool, argumen, urutan; satu injection mengarahkan langkah berikutnya; memory membuat serangan bertahan lintas sesi; aksi irreversible; loop tanpa review menaikkan biaya |
> > | **E** Multi-agent | Cross-agent injection; delegation claim diturunkan ke agent yang di-spawn (1 token → fan-out); sulit membuktikan agent mana berbuat apa |
> >
> > ### RAG dan Sanitasinya
> >
> > Untuk mengurangi halusinasi: **retraining** (paling mahal) > **fine-tuning** > **RAG** (context injection, paling murah).
> >
> > - Sanitasi sering hanya pada prompt user, padahal **dokumen hasil retrieve tidak disanitasi**. Sumber RAG juga belum tentu bersih (misalnya TA pasca-2024 mungkin hasil AI).
> > - Sanitasi dokumen di **database** dan/atau **konteks hasil retrieve**, bukan hanya di akhir, karena dokumen ber-injection bisa membuat retrieval mengambil dokumen yang salah.
> > - Model tidak bisa "di-scan", sehingga praktiknya **memfilter output** sebelum diteruskan ke API/tool.
> > - Access control di level model belum lazim: semua user punya akses sama ke model, dibatasi hanya lewat guardrail. Karena itu **otorisasi harus ditegakkan saat retrieval**.
> > - Agent ber-CLI lebih berisiko daripada agent yang terkungkung IDE/API. Minimal jalankan sebagai **user biasa, bukan root**.

> [!cornell] #### Summary
>
> Keamanan AI memakai kerangka lama (**STRIDE, trust boundary**) pada objek baru. Perilaku LLM ditentukan data, bobot, dan **teks runtime**, dan model ikut memilih aksi, sehingga hasilnya tidak deterministik. Risiko menumpuk dari **A** (LLM) sampai **E** (multi-agent). Pada **RAG**, dokumen hasil retrieve harus dianggap untrusted dan aksesnya diotorisasi.

> [!ad-libitum]- Additional Information
>
> #### Catatan Terkait
> [[Adversarial Testing dan Keamanan Sistem AI]].
>
> #### Permission-aware Retrieval
> Simpan ACL sebagai metadata tiap chunk dan filter **sebelum** similarity search memberi hasil ke model, sesuai identitas user yang bertanya.
>
> #### Proyek Eksplorasi Mandiri
> 1. Bangun RAG kecil, masukkan satu dokumen berisi instruksi tersembunyi, lalu amati perilakunya.
>
> #### Bacaan Lanjutan
> - MITRE ATLAS; NIST AI Risk Management Framework.
