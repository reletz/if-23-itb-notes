---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4033 Keamanan Siber]]

> [!cornell] Security by Design dan Prinsip Desain Modern
>
> > ## Questions/Cues
> >
> > - Mengapa arsitektur menentukan keamanan lebih dari tambalan?
> > - Apa beda implementation bug dan design flaw?
> > - Apa delapan prinsip Saltzer & Schroeder?
> > - Apa beda defense in depth, zero trust, dan assume breach?
> >
> > ## Reference Points
> >
> > - IF4033 — Rangkuman Cyber Security (Pages 5-6)
>
> > ### Mengapa Arsitektur Penting
> >
> > - Memperbaiki flaw di tahap **desain** jauh lebih murah daripada di production, karena di production perbaikan desain berarti mengubah banyak komponen, data, dan integrasi sekaligus.
> > - Kebanyakan breach adalah **kelemahan desain** (flat network, identitas over-privileged) yang digabung dengan **bug implementasi**. Bug memberi pintu masuk, desain buruk memberi jalan ke mana-mana.
> > - Arsitektur menentukan **blast radius**: seberapa jauh satu kompromi menyebar.
> > - Kontrol yang ditambahkan belakangan hanya menambal gejala. Arsitektur yang benar menghapus **seluruh kelas masalah**.
> >
> > ### Implementation Bug vs Design Flaw
> >
> > | Aspek | Implementation bug | Design flaw |
> > |---|---|---|
> > | Contoh | SQL injection karena tidak memakai parameter binding; input tidak disanitasi | Authorization di tempat yang salah; tidak ada segmentasi; satu akun DB untuk semua |
> > | Banyak muncul di | OWASP Top 10 web klasik | OWASP API Security, Mobile Top 10, LLM Top 10 |
> > | Cara membereskan | Patch kode | Ubah arsitektur |
> > | Terdeteksi oleh | SAST, code review | Threat modeling, design review |
> >
> > Uji cepat: kalau kode ditulis sempurna tanpa bug dan serangannya **tetap bisa terjadi**, itu design flaw.
> >
> > ### Prinsip Klasik Saltzer & Schroeder (1975)
> >
> > | Prinsip | Arti | Catatan kelas / contoh |
> > |---|---|---|
> > | **Least privilege** | Hak minimum untuk waktu minimum | Segmentasi network juga bentuk least privilege |
> > | **Fail-safe defaults** | Deny kecuali diizinkan eksplisit | Sama dengan *secure by default* |
> > | **Complete mediation** | Setiap akses dicek, setiap saat | Model *reference monitor* di kernel |
> > | **Separation of privilege** | Tidak ada satu kredensial atau satu orang yang memutuskan sendirian | Mirip *segregation of duties* |
> > | **Economy of mechanism** | Kecil dan sederhana | Makin kecil, makin bisa diperiksa |
> > | **Open design** | Keamanan tidak bergantung pada rahasianya desain | Yang dirahasiakan kuncinya, bukan algoritmanya |
> > | **Least common mechanism** | Minimalkan komponen bersama | Komponen bersama menjadi jalur rambatan |
> > | **Psychological acceptability** | Jalur aman harus usable | Disebut *usable security*; kalau ribet, user mencari jalan pintas dan menjadi "musuh" |
> >
> > ### Prinsip Modern
> >
> > - **Defense in depth**: beberapa lapis independen, sehingga satu kegagalan tidak fatal.
> > - **Zero trust**: jangan percaya berdasarkan lokasi network; verifikasi **identitas, device, dan konteks di setiap request**.
> > - **Secure defaults**: konfigurasi bawaan sudah aman.
> > - **Assume breach**: desain untuk **deteksi, containment, dan recovery**. Bayangkan tiap komponen jebol ("kalau front-end jebol, bisa ke mana? API? mobile backend? DB?"), lalu kecilkan blast radius.
> > - **Minimize attack surface**: lebih sedikit endpoint, port, dan dependensi yang terekspos.
> >
> > ### Defense in Depth vs Zero Trust
> >
> > Dua istilah ini sering tertukar.
> >
> > | | Defense in depth | Zero trust |
> > |---|---|---|
> > | Inti | **Banyak lapis** pertahanan | **Verifikasi** di setiap lapis |
> > | Contoh | WAF, lalu firewall, lalu segmentasi | Login dicek, lalu tiap request dicek lagi konteksnya |
> >
> > Contoh dari kelas: seorang dosen boleh mengubah nilai. Tetapi jika saat itu ia sedang memakai role "tim kurikulum", aksi ubah nilai **tetap harus ditolak**, walaupun orangnya sama dan berada di jaringan kampus. WAF dan firewall melindungi, tetapi tidak memverifikasi identitas maupun konteks seperti ini.

> [!cornell] #### Summary
>
> **Security by design** menangani masalah di arsitektur, tempat perbaikan paling murah dan **blast radius** ditentukan. **Design flaw** tidak bisa dibereskan dengan patch kode. Prinsip klasik **Saltzer & Schroeder** (least privilege, fail-safe defaults, complete mediation, separation of privilege, dan lainnya) dilengkapi prinsip modern: **defense in depth** (banyak lapis), **zero trust** (verifikasi di tiap lapis), **secure defaults**, **assume breach**, dan **minimize attack surface**.

> [!ad-libitum]- Additional Information
>
> #### Catatan Terkait
> [[Prinsip Desain Keamanan - Defense in Depth hingga Fail-Secure]], [[Prinsip Desain Saltzer dan Schroeder]], [[Zero Trust dan Defense in Depth]].
>
> #### Fail-safe vs Fail-secure
> *Fail-secure*: saat gagal, sistem menolak akses. Untuk pintu darurat justru dipakai *fail-safe* secara fisik (terbuka saat listrik mati) demi keselamatan jiwa. Konteks menentukan arah kegagalan yang benar.
>
> #### Proyek Eksplorasi Mandiri
> 1. Ambil satu aplikasi buatan sendiri, tandai setiap temuan sebagai *bug* atau *flaw*, dan jelaskan alasannya.
>
> #### Bacaan Lanjutan
> - Saltzer & Schroeder, *The Protection of Information in Computer Systems*.
> - NIST SP 800-207, *Zero Trust Architecture*.
