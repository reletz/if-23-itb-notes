---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5161 Keamanan Data dan Perangkat Lunak]]

> [!cornell] Root-Cause Analysis, Security Debt, dan Metrik Product Security
>
> > ## Questions/Cues
> >
> > - Mengapa human error bukan root cause?
> > - Bagaimana root cause menjadi kontrol preventif?
> > - Bagaimana mengelola exception dan security debt?
> > - Apa beda leading dan lagging indicator?
> > - Apa anti-pattern metrik keamanan?
> >
> > ## Reference Points
> >
> > - IF5161 — W12 Product Security Response (Pages 28-33)
>
> > ### Root-Cause Analysis
> >
> > RCA bertanya mengapa **sistem organisasi** membiarkan vulnerability masuk, lolos, dirilis, dan tetap terekspos:
> >
> > | Jenis sebab | Contoh |
> > |---|---|
> > | technical | asumsi tak aman, cacat desain/implementasi |
> > | detection gap | requirement, test, analisis, telemetry hilang |
> > | process | review, ownership, supplier gagal |
> > | systemic | insentif, arsitektur, platform, kapabilitas lemah |
> > | escape path | mengapa kontrol yang ada tidak mencegah/mendeteksi |
> >
> > "**Human error**" mengakhiri penyelidikan tepat di titik pembelajaran seharusnya dimulai.
> >
> > ### Dari Root Cause ke Kontrol Preventif
> >
> > Perbarui security requirement/abuse case; tambah **invariant, regression test, static rule, fuzz target**; perkeras framework, template, safe default; ubah ownership review dan release policy; **variant analysis** di produk lain; tetapkan owner, deadline, ukuran efektivitas. Pelajaran belum dipelajari sampai pengulangan menjadi lebih kecil kemungkinannya atau dampaknya.
> >
> > ### Security Debt dan Exception
> >
> > Catat requirement yang tak terpenuhi dan aset terdampak, alasan remediasi belum layak, compensating control beserta limitasinya, risk owner dan review date, kondisi yang memaksa eskalasi/penutupan, dan dependensi antar exception. **Exception tanpa expiry berubah menjadi keputusan desain tak terdokumentasi.**
> >
> > ### Leading vs Lagging
> >
> > | Leading (memengaruhi hasil mendatang) | Lagging (hasil yang sudah terjadi) |
> > |---|---|
> > | cakupan ownership disclosure/response | vulnerability tereksploitasi yang sampai ke pelanggan |
> > | % produk kritis dengan kemampuan patch dan rollback | exposure duration, pengulangan root cause |
> > | % exception aktif direview tepat waktu | insiden akibat kelemahan yang diketahui tetapi tak ditangani |
> >
> > Aktivitas saja **tidak membuktikan efektivitas**.
> >
> > ### Anti-Pattern Metrik
> >
> > Menutup tiket tanpa remediasi efektif, menurunkan severity demi SLA, mengeluarkan produk sulit dari denominator, mean time yang menyembunyikan long tail, menghargai jumlah temuan alih-alih pengurangan risiko, membandingkan tim dengan exposure berbeda. Metrik butuh **definisi, denominator, provenance, interpretasi, dan anti-gaming review**.
> >
> > ### Dashboard Praktis
> >
> > Case tervalidasi per risk tier; waktu dari report ke validasi, keputusan, fix tersedia, dan remediasi efektif; exposure KEV dan status mitigasi; exception per umur dan owner; adopsi fix; pengulangan root cause. **Setiap chart harus mengarah ke satu pertanyaan manajemen.**

> [!cornell] #### Summary
>
> RCA mencari sebab **sistemik** dan menghasilkan kontrol preventif terukur. Exception harus punya **owner dan expiry**. Metrik menggabungkan leading dan lagging indicator, tahan terhadap **gaming**, dan mengarah ke keputusan.

> [!ad-libitum]- Additional Information
>
> #### 5 Whys dan Blameless Postmortem
> Teknik *5 Whys* dan budaya **blameless** (Google SRE) mendorong orang melaporkan fakta tanpa takut, sehingga sebab sistemik terlihat.
>
> #### Proyek Eksplorasi Mandiri
> 1. Lakukan RCA atas satu bug keamanan lama kamu sampai level systemic.
> 2. Rancang tiga metrik dengan denominator eksplisit dan sebut cara meng-game masing-masing.
>
> #### Bacaan Lanjutan
> - OWASP SAMM, *Strategy and Metrics*
> - NIST SP 800-218, RV.3
