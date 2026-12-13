---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4033 Keamanan Siber]]

> [!cornell] Excessive Agency, Governance Agent, dan Kontrol AI
>
> > ## Questions/Cues
> >
> > - Apa tiga penyebab excessive agency dan kontrolnya?
> > - Kontrol governance apa yang wajib untuk agent?
> > - Mengapa agent perlu derived identity?
> > - Kontrol ISO 27002 mana yang relevan untuk sistem AI?
> > - Bagaimana masking data yang benar?
> >
> > ## Reference Points
> >
> > - IF4033 — Rangkuman Cyber Security (Pages 34-35)
>
> > ### Tiga Penyebab Excessive Agency
> >
> > | Penyebab | Kontrol |
> > |---|---|
> > | **Excessive functionality** (terlalu banyak tool) | Setelah planning, buang tool tidak relevan. Jumlah tool turun **monoton** (12 → 3 → 2 → 1), tidak bisa memilih semua lagi tiap siklus |
> > | **Excessive permissions** | Token **ber-scope**: hanya dari mesin tertentu, berumur pendek, scope jelas |
> > | **Excessive autonomy** | **Human approval** untuk aksi sensitif (ubah sistem/file), seperti CSRF token untuk operasi sensitif |
> >
> > ### Kontrol Governance Agent
> >
> > ```mermaid
> > flowchart LR
> >     U["Konten untrusted"] --> A["Agent<br/>identitas turunan"]
> >     A --> Z{"Authorization<br/>per tool call"}
> >     Z -- "aksi sensitif" --> H["Human approval"]
> >     Z -- "aksi rutin" --> T["Tool"]
> >     H --> T
> >     T --> L["Trace, limit biaya, kill switch"]
> > ```
> >
> > - **Authorization setiap tool call**.
> > - **Least privilege** dan batas langkah/waktu/biaya (*cost bounded by design*: berhenti di limit).
> > - Approval untuk aksi sensitif.
> > - **Pisahkan konten untrusted dari aksi ber-privilege**.
> > - **Trace** setiap langkah (seperti trace ID di microservice) dan sediakan **kill switch**.
> > - Tool pihak ketiga (LangChain, MCP server) adalah bagian **supply chain**. Agent bertindak **atas nama kita**.
> > - **Pisahkan memory per konteks** (memory untuk review paper security jangan campur dengan paper AI).
> > - Beri **bobot kepercayaan** berbeda pada sumber (jurnal bereputasi, conference, buku; hindari publisher predator).
> >
> > ### Derived Identity
> >
> > Jangan menempelkan identitas root ke agent. Turunkan identitas khusus ("agen milik Andi, derived from Andi") dengan **verifiable credential**. Jika agent dikompromi, cukup **revoke identitas turunan**; identitas utama aman.
> >
> > Analogi: KTP hilang, NIK tetap sama dan yang lama tidak bisa dicabut (buruk). Paspor atau kartu ATM hilang, nomor lama dicabut dan terbit baru (benar). Sama seperti sertifikat: leaf hilang tinggal revoke, root CA hilang kacau. Juga login dengan ID per aplikasi vs ID global.
> >
> > ### Mental Model dan Kontrol ISO 27002
> >
> > - **Never trust the client**.
> > - Authorization sekecil mungkin (objek, properti, agent, model).
> > - Data yang melintasi boundary mana pun dianggap **hostile**.
> > - *"You cannot protect something you do not know"*: identifikasi apa yang masuk dan keluar.
> >
> > | Kontrol | Penerapan pada AI |
> > |---|---|
> > | 8.27 Secure architecture | Arsitektur model, data training/test, guardrail |
> > | 8.28 Secure coding | Penanganan output model, pemanggilan tool |
> > | 8.29 Security testing | Uji injection dan jailbreak |
> > | 5.12 Classification | Klasifikasi data training |
> > | 8.15 Logging | Trace prompt, retrieval, tool call |
> > | 8.11 Data masking | Masking output |
> >
> > Standar **ISO/IEC 42001** (AI management system) disebut sekilas. Teknologi pelindung data: sanitasi/masking output (ke user maupun ke agent), differential privacy, federated learning, synthetic data, confidential computing.
> >
> > ### Masking yang Benar
> >
> > NIK 16 digit: **6 digit kode wilayah + 6 digit tanggal lahir + 4 digit nomor urut**. Memasking 4 digit terakhir (pernah dilakukan KPU) kurang berguna karena wilayah dan tanggal lahir tetap terlihat. Yang efektif memasking **bagian tanggal lahir di tengah** (lebih baik lagi bersama nomor urut).

> [!cornell] #### Summary
>
> **Excessive agency** berasal dari terlalu banyak **fungsi**, **hak**, atau **otonomi**, dilawan dengan pemangkasan tool, token ber-scope, dan **human approval**. Agent butuh otorisasi per tool call, batas biaya, trace, kill switch, pemisahan konten untrusted, dan **derived identity** yang bisa dicabut. Kontrol dipetakan ke **ISO 27002** (8.27–8.29, 5.12, 8.15, 8.11).

> [!ad-libitum]- Additional Information
>
> #### Lethal Trifecta
> Istilah Simon Willison: bahaya besar muncul saat satu agent punya **akses data privat**, **terpapar konten untrusted**, dan **bisa mengirim ke luar**. Memutus salah satu sudah mengurangi risiko exfiltration secara drastis.
>
> #### Delegasi Token
> OAuth 2.0 Token Exchange (RFC 8693) mendukung penerbitan token turunan dengan scope lebih sempit.
>
> #### Proyek Eksplorasi Mandiri
> 1. Desain kebijakan izin untuk agent yang membaca email: tool apa, scope apa, kapan butuh approval.
>
> #### Bacaan Lanjutan
> - ISO/IEC 42001:2023.
