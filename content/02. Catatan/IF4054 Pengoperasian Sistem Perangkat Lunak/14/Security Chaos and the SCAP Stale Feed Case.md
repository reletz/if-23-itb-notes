---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4054 Pengoperasian Sistem Perangkat Lunak]]

> [!cornell] Security Chaos and the SCAP Stale Feed Case
>
> > ## Questions/Cues
> >
> > - Mengapa kontrol keamanan juga perlu diuji dengan chaos?
> > - Mengapa tool chaos sendiri berbahaya?
> > - Apa beda fail open dan fail closed?
> > - Pelajaran apa dari kasus feed SCAP di pekan ujian?
> >
> > ## Reference Points
> >
> > - IF4054 Incident Response & Chaos (Slides 49-56)

> > ### Uji Kontrol, Bukan Hanya Server
> >
> > - Apakah **Kyverno** masih memblokir root pod setelah upgrade?
> > - Apakah alert lonjakan anomali menyala pukul 3 pagi?
> > - Apakah mencabut kredensial hanya merusak yang kita duga?
> > - Apakah **rate limit** tetap bekerja saat dependency lambat?
> >
> > ### Tool Chaos adalah Tool Berhak Istimewa
> >
> > Daemon-nya berjalan di **setiap node** dengan privilege tinggi. Batasi eksperimen ke namespace berlabel, lindungi dashboard dengan autentikasi, batasi pembuatan resource chaos dengan **RBAC**, dan ingat bahwa YAML eksperimen adalah sebuah **change request**.
> >
> > ### Fail Open atau Fail Closed
> >
> > | | Fail open | Fail closed |
> > |---|---|---|
> > | Saat inference lambat | Lewati cek anomali | Blokir pembacaan |
> > | Untung | Data tetap mengalir | Kualitas terlindungi |
> > | Rugi | Deteksi hilang | Data terbuang |
> >
> > Pilih **per komponen**, lalu **uji** pilihannya.
> >
> > ### Studi Kasus: SCAP di Pekan Ujian
> >
> > | Waktu (UTC) | Kejadian |
> > |---|---|
> > | 01:00 | Update firmware sensor |
> > | 01:05 | Consumer crash pada record buruk |
> > | 02:10 | Alert freshness menyala |
> > | 02:20 | Insiden dideklarasikan |
> > | 02:50 | Consumer di-restart dan mengejar ketertinggalan |
> >
> > Bahan diskusi: severity (SEV-2 masuk akal karena SLO dilanggar dan layanan terdegradasi), siapa memegang tiap peran, mitigasi aman pertama (restart consumer dengan record buruk dilewati atau dikarantina), root cause plus dua contributing factor, dan tiga action item berpemilik.
> >
> > ### Pelajaran
> >
> > - **API hijau bukan berarti user sehat.**
> > - **Crash loop** adalah eksperimen chaos yang tidak pernah dijadwalkan.
> > - Validasi harus di **perbatasan** (saat ingest), bukan hanya di batch.
> > - **70 menit untuk mendeteksi**, 40 menit lagi untuk memulihkan.

> [!cornell] #### Summary
>
> Chaos juga menguji **kontrol keamanan** (admission, alert, revocation, rate limit), sementara tool chaos sendiri harus dibatasi dengan **RBAC** dan autentikasi. Tiap komponen perlu keputusan **fail open atau fail closed** yang teruji. Kasus SCAP menunjukkan perlunya SLI data dan **validasi di batas ingest**.

> [!ad-libitum]- Additional Information
>
> #### Security Chaos Engineering
> Pendekatan ini sengaja menyuntikkan kondisi seperti port terbuka, log audit mati, atau kredensial bocor tiruan, lalu mengukur apakah deteksi dan respons berjalan. Lakukan hanya pada lingkungan yang diizinkan.
>
> #### Proyek Eksplorasi Mandiri
> 1. Rancang satu eksperimen yang membuktikan Kyverno menolak root pod, lengkap dengan hipotesis dan abort condition.
>
> #### Bacaan Lanjutan
> - Shortridge & Rinehart — *Security Chaos Engineering* (O'Reilly).
