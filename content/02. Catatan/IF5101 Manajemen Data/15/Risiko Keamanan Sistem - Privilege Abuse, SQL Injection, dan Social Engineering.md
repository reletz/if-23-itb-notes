---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5101 Manajemen Data]]

> [!cornell] Risiko Keamanan Sistem - Privilege Abuse, SQL Injection, dan Social Engineering
>
> > ## Questions/Cues
> >
> > - Apa saja bentuk **penyalahgunaan privilege**?
> > - Mengapa **shared account** berbahaya?
> > - Bagaimana mitigasi **SQL injection**?
> > - Apa itu **social engineering, phishing, malware**?
> >
> > ## Reference Points
> >
> > - IF5101 — Data Security (Pages 44-56)
> > - DAMA-DMBOK 2nd Edition, 2017, Chapter 7
>
> > ### System Security Risks
> >
> > Unsur yang dapat membahayakan jaringan atau database, memungkinkan karyawan sah menyalahgunakan informasi (sengaja atau tidak) dan memudahkan hacker jahat.
> >
> > | Risiko | Penjelasan | Mitigasi |
> > | --- | --- | --- |
> > | **Abuse of excessive privilege** | Hak melebihi kebutuhan pekerjaan | **Query-level access control**: batasi ke operasi SQL dan data minimum |
> > | **Abuse of legitimate privilege** | Hak sah dipakai untuk tujuan tak sah; yang **tidak disengaja lebih umum** | Sebagian: access control yang juga menegakkan kebijakan di mesin endpoint |
> > | **Unauthorized privilege elevation** | Eksploitasi celah platform untuk naik dari user biasa ke admin | **IPS** tradisional plus query-level access control yang memeriksa trafik database |
> > | **Service / shared account abuse** | Sulit melacak sumber kebocoran | Service account dibatasi tugas dan sistem tertentu, distribusi kredensial didokumentasikan dan disetujui; shared account dievaluasi cermat, **jangan jadi default** |
> > | **Platform intrusion** | Serangan pada platform | Patch rutin, **IPS** khusus, firewall; cegah sebagian besar dan tanggapi cepat yang lolos |
> > | **SQL injection** | Pernyataan tak sah disisipkan lewat stored procedure atau input web, dieksekusi seolah sah; dapat memberi akses penuh | **Sanitasi semua input** |
> > | **Default password** | Akun bawaan instalasi diincar | Buat kombinasi sendiri, hapus semua default password |
> > | **Backup data abuse** | Backup mengurangi risiko kehilangan tetapi menambah risiko keamanan | **Enkripsi semua backup**, media fisik maupun transit |
> >
> > ### Contoh SQL Injection
> >
> > ```python
> > # rentan: input digabung ke string query
> > cur.execute("SELECT * FROM users WHERE name = '" + name + "'")
> > # aman: parameterized query
> > cur.execute("SELECT * FROM users WHERE name = %s", (name,))
> > ```
> >
> > Input `' OR '1'='1` pada versi rentan membuat kondisi selalu benar.
> >
> > ```mermaid
> > flowchart LR
> >     I["Input pengguna"] --> A["Aplikasi menggabung string"]
> >     A --> D["Database mengeksekusi<br/>sebagai perintah sah"]
> >     D --> X["Akses tak terbatas"]
> > ```
> >
> > ### Hacker, Social Engineering, Malware
> >
> > - **Hacker**: orang yang menemukan operasi dan jalur tak diketahui dalam sistem kompleks, bisa baik atau buruk. **Malicious hacker** sengaja membobol untuk mencuri atau merusak.
> > - **Social engineering**: menipu orang agar memberi informasi atau akses, langsung, lewat telepon, atau internet.
> > - **Phishing**: telepon, pesan instan, atau email yang memancing korban memberi informasi berharga tanpa sadar.
> > - **Malware**: software jahat untuk merusak, mengubah, atau mengakses secara tidak sah: virus, worm, spyware, key logger, adware. Sumbernya antara lain instant messaging, jejaring sosial, dan spam.

> [!cornell] #### Summary
>
> Risiko utama sistem: penyalahgunaan **privilege berlebih atau sah**, **privilege elevation**, **shared account**, intrusi platform, **SQL injection**, **default password**, dan **backup**. Mitigasinya least privilege, IPS, patching, validasi input, enkripsi backup, serta kewaspadaan terhadap **social engineering, phishing, dan malware**.

> [!ad-libitum]- Additional Information
>
> #### Pertahanan SQL Injection
>
> Sanitasi saja tidak cukup. Pertahanan utama adalah **parameterized query / prepared statement**, ditambah akun database berhak minimum.
>
> #### Backup 3-2-1
>
> Tiga salinan, dua media berbeda, satu di luar lokasi; tambahkan salinan **immutable** terhadap ransomware.
>
> #### Proyek Eksplorasi Mandiri
>
> 1. Latih SQL injection di lingkungan legal seperti OWASP Juice Shop, lalu perbaiki kodenya.
>
> #### Bacaan Lanjutan
>
> - OWASP SQL Injection Prevention Cheat Sheet.
