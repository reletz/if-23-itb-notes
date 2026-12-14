---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5161 Keamanan Data dan Perangkat Lunak]]

> [!cornell] Konsep Insiden, Bencana, dan Fase Incident Management
>
> > ## Questions/Cues
> >
> > - Apa beda security event dan security incident?
> > - Apa beda incident handling dan incident response?
> > - Apa itu disruption dan ICT DRP?
> > - Apa tujuan dan lima fase incident management?
> > - Apa pelajaran praktis dari lapangan?
> >
> > ## Reference Points
> >
> > - IF5161 — W15 Disaster and Incident Management (Pages 2-21)
>
> > ### Definisi (ISO/IEC 27035-1:2016)
> >
> > | Istilah | Arti |
> > |---|---|
> > | **Security event** | kejadian yang mengindikasikan kemungkinan pelanggaran atau kegagalan kontrol |
> > | **Security incident** | satu atau beberapa event terkait yang bisa merusak aset atau mengganggu operasi |
> > | **Incident management** | pendekatan konsisten dan efektif menangani insiden |
> > | **Incident handling** | detect, report, assess, respond, deal with, learn |
> > | **Incident response** | aksi mitigasi/penyelesaian, termasuk melindungi dan memulihkan operasi |
> >
> > Dari **ISO 27031**: **disruption** (insiden terduga seperti badai, atau tak terduga seperti listrik padam, gempa, serangan) mengganggu operasi; **ICT disaster recovery** adalah kemampuan ICT mendukung fungsi bisnis kritis pada level dan waktu yang ditentukan; **ICT DRP** adalah rencana terdokumentasinya.
> >
> > **Contoh event**: entri boot log, system crash, jaringan melambat, 500 email dalam 5 menit, checksum `login.exe` berubah. **Contoh incident**: malware, probing, unauthorized access, DoS, misuse, espionage, phishing, akun dibajak, brute force, data loss.
> >
> > ### Tujuan
> >
> > Event dideteksi dan ditangani tepat waktu; insiden dinilai dan direspons sesuai; dampak diminimalkan (contain, eradicate, mitigate); terhubung dengan crisis management dan business continuity; vulnerability ditangani; mekanisme diperbaiki.
> >
> > ### Lima Fase
> >
> > ```mermaid
> > flowchart LR
> >     A["Plan &amp; Prepare"] --> B["Detection &amp; Reporting"] --> C["Assessment &amp; Decision"] --> D["Responses"] --> E["Lesson Learnt"]
> >     E --> A
> > ```
> >
> > 1. **Plan &amp; Prepare**: policy (user wajib segera melapor dan membantu; peran tim IR dan constituency), incident management plan, tim IR, kerja sama internal/eksternal, awareness dan training, **uji rencana**.
> > 2. **Detection &amp; Reporting**: monitor dan log, laporkan event/alarm/vulnerability, kumpulkan evidence dan situational awareness, dokumentasikan, **amankan digital evidence**, eskalasi.
> > 3. **Assessment &amp; Decision**: tentukan insiden nyata atau false alarm, semua pihak mencatat aktivitas dan keputusan, pastikan kontrol up to date.
> > 4. **Responses**: investigasi dan nilai dampak, **containment, eradication, mitigation, recovery**, eskalasi, sumber daya, log, preservasi evidence, laporan pasca-insiden.
> > 5. **Lesson Learnt**: **dokumentasikan semuanya**, sediakan beberapa kanal pelaporan, segera kumpulkan log, jaga daftar kontak IRT, belajar dari insiden lalu, perbarui prosedur.
> >
> > ### Kasus Alice
> >
> > Analis melihat di proxy log beberapa host internal terus berbicara ke IP eksternal lewat **443**. Laporan insiden dibuat, dan setelah bicara dengan client ternyata aktivitas mulai **setelah instalasi patch baru**. Pelajaran: anomali belum tentu serangan (bisa fitur/telemetry patch), tetapi juga bisa **update yang dikompromi**; assessment harus memverifikasi sebelum menyimpulkan.

> [!cornell] #### Summary
>
> **Event** menjadi **incident** bila dapat merugikan aset atau operasi. Incident management berjalan dalam **Plan, Detect, Assess, Respond, Learn**, didukung dokumentasi dan preservasi evidence, serta terhubung dengan **DRP** untuk pemulihan ICT.

> [!ad-libitum]- Additional Information
>
> #### RTO dan RPO
> **Recovery Time Objective** adalah lama maksimum layanan boleh mati; **Recovery Point Objective** adalah jumlah data (dalam waktu) yang boleh hilang. Keduanya menentukan strategi backup dan DRP.
>
> #### Proyek Eksplorasi Mandiri
> 1. Klasifikasikan sepuluh entri log nyata menjadi event atau incident.
> 2. Selesaikan kasus Alice: data apa yang perlu dicek untuk membedakan patch sah dan C2?
>
> #### Bacaan Lanjutan
> - ISO/IEC 27035-1 dan 27031
> - NIST SP 800-61
