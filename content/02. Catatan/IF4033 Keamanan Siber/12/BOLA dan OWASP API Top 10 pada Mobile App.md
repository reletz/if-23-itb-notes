---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4033 Keamanan Siber]]

> [!cornell] BOLA dan OWASP API Top 10 pada Mobile App
>
> > ## Questions/Cues
> >
> > - Apa saja risiko OWASP API Security Top 10 (2023)?
> > - Bagaimana serangan BOLA bekerja langkah demi langkah?
> > - Apa beda BOLA, BFLA, dan BOPLA?
> > - Bagaimana sudut pandang hukum membedakan kesalahan developer dan akses ilegal?
> >
> > ## Reference Points
> >
> > - IF4033 — Rangkuman Cyber Security (Pages 9-10)
>
> > ### OWASP API Security Top 10 (2023)
> >
> > | # | Risiko | Contoh di mobile app |
> > |---|---|---|
> > | API1 | **Broken Object Level Authorization** (BOLA) | `GET /grades/1043` mengembalikan nilai mahasiswa lain |
> > | API2 | Broken Authentication | JWT secret lemah, token tanpa expiry |
> > | API3 | **Broken Object Property Level Authorization** (BOPLA) | Client mengirim `"isAdmin": true` saat update profil |
> > | API4 | Unrestricted Resource Consumption | Endpoint search tanpa rate limit |
> > | API5 | **Broken Function Level Authorization** (BFLA) | Mahasiswa bisa mengakses `/admin/export` |
> > | API6 | Unrestricted Access to Sensitive Business Flows | Bot memborong kuota kelas saat KRS dibuka |
> > | API7 | Server Side Request Forgery | Fitur "import calendar from URL" diarahkan ke host internal |
> > | API8 | Security Misconfiguration | CORS terlalu longgar, stack trace tampil |
> > | API9 | Improper Inventory Management | Endpoint `/v1` lama yang terlupa masih hidup |
> > | API10 | Unsafe Consumption of APIs | Respons LMS dipercaya tanpa validasi |
> >
> > Contoh untuk API6, API8, dan API10 adalah tambahan untuk melengkapi daftar; rangkuman kuliah hanya mencantumkan tujuh lainnya.
> >
> > ### BOLA: flaw API paling umum
> >
> > ```mermaid
> > sequenceDiagram
> >     participant A as Student 1001
> >     participant API
> >     participant DB
> >     A->>API: GET /api/grades/1002 dengan token miliknya
> >     API->>API: Token valid? Ya
> >     Note over API: Tidak dicek apakah 1001 pemilik record 1002
> >     API->>DB: SELECT ... WHERE student_id = 1002
> >     DB-->>API: nilai 1002
> >     API-->>A: 200 OK, data orang lain
> > ```
> >
> > API hanya memeriksa **authentication** (token sah), bukan **authorization atas objek**. Perbaikannya: tegakkan **object-level authorization di setiap request, di sisi server**.
> >
> > ```sql
> > -- rentan
> > SELECT * FROM grades WHERE student_id = :id_dari_url;
> > -- aman: identitas diambil dari token yang sudah diverifikasi
> > SELECT * FROM grades WHERE student_id = :id_dari_url AND student_id = :sub_dari_token;
> > ```
> >
> > Mengganti ID berurutan dengan UUID hanya **mempersulit menebak**, bukan menggantikan pengecekan hak.
> >
> > ### Tiga "Broken Authorization"
> >
> > | Jenis | Yang dilanggar | Pertanyaan yang harus dijawab server |
> > |---|---|---|
> > | BOLA | Objek | Apakah record ini milik/hak si peminta? |
> > | BFLA | Fungsi | Apakah role ini boleh memanggil endpoint ini? |
> > | BOPLA | Properti | Apakah field ini boleh dibaca/ditulis olehnya? |
> >
> > ### Sudut Pandang Hukum
> >
> > Jika user meminta data dengan **identitas aslinya** dan sistem memberikannya tanpa cek akses, kesalahan ada di **developer**. Berbeda jika user **memalsukan token** agar lolos access control: itu tampering dan akses ilegal. Poin ini dipakai lagi pada pembahasan keamanan AI: model yang "memberikan saja" data karena diminta adalah kegagalan desain.

> [!cornell] #### Summary
>
> OWASP API Top 10 didominasi masalah **authorization**: **BOLA** (objek), **BOPLA** (properti), dan **BFLA** (fungsi). BOLA terjadi saat server hanya mengecek token valid, bukan kepemilikan record, sehingga mengganti ID sudah cukup membaca data orang lain. Perbaikannya pengecekan **per objek di server pada setiap request**.

> [!ad-libitum]- Additional Information
>
> #### Catatan Terkait
> [[OWASP API Security Top 10 dan Kerentanan Umum]], [[Broken Authentication, IDOR, dan URL Access Control]] (IDOR adalah nama lama dari pola BOLA).
>
> #### Menguji BOLA
> Buat dua akun uji. Ambil request milik akun A, ganti token dengan milik akun B. Jika respons tetap berisi data A, endpoint rentan.
>
> #### Proyek Eksplorasi Mandiri
> 1. Selesaikan **OWASP crAPI** bagian BOLA dan BFLA.
>
> #### Bacaan Lanjutan
> - owasp.org/API-Security (edisi 2023).
