---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5161 Keamanan Data dan Perangkat Lunak]]

> [!cornell] Remediasi, Emergency Change, Advisory, dan Closure
>
> > ## Questions/Cues
> >
> > - Mengapa patchability bagian dari risiko?
> > - Apa beda remediation, mitigation, dan compensating control?
> > - Bagaimana emergency change tanpa melepas assurance?
> > - Apa isi security advisory yang baik?
> > - Kapan case boleh ditutup?
> >
> > ## Reference Points
> >
> > - IF5161 — W12 Product Security Response (Pages 22-26)
>
> > ### Patchability
> >
> > **Fix yang tidak bisa di-deploy dengan aman tidak mengurangi risiko pelanggan.** Faktornya: kompatibilitas dan regresi, maintenance window dan availability, ketergantungan vendor, migrasi data dan rollback, deployment milik pelanggan yang lambat adopsi, dan kewajiban support lintas release branch. Rencana remediasi mencakup delivery, rollback, dan bukti adopsi.
> >
> > ### Jenis Respons
> >
> > | Respons | Klaim keamanannya |
> > |---|---|
> > | **Remediation** | menghilangkan atau memperbaiki kondisi rentan |
> > | **Mitigation** | menurunkan exploitability/dampak tanpa menghilangkan flaw |
> > | **Compensating control** | pengganti kontrol yang disyaratkan dengan perlindungan setara |
> > | **Monitoring saja** | mendeteksi, belum tentu mencegah |
> > | **Retirement** | menghapus produk/fitur terdampak |
> >
> > Nyatakan persis **kapabilitas attacker mana** yang dihapus atau dikurangi.
> >
> > ### Emergency Change
> >
> > ```mermaid
> > flowchart LR
> >     A["Workflow darurat &amp;<br/>decision authority jelas"] --> B["Perubahan minimal,<br/>traceability terjaga"]
> >     B --> C["Targeted test +<br/>omission berbasis risiko"]
> >     C --> D["Siapkan rollback &amp; monitoring"]
> >     D --> E["Deploy lalu<br/>retrospective review"]
> > ```
> >
> > Urgensi mengubah proses, tetapi evidence dan otoritas tetap wajib. **Break-glass harus menambah akuntabilitas, bukan bypass tak terlihat.**
> >
> > ### Security Advisory
> >
> > Sebutkan versi terdampak dan yang sudah fix secara presisi; jelaskan dampak dan precondition tanpa memudahkan eksploitasi; beri panduan remediasi, mitigasi, deteksi, rollback; nyatakan ketidakpastian dan komitmen update; koordinasikan identifier, supplier, peneliti, waktu rilis. **Advisory yang samar memindahkan biaya investigasi ke setiap pelanggan.**
> >
> > ### Closure dan Residual Risk
> >
> > - catat disposition: **remediated, mitigated, formally accepted, duplicate, invalid** (model ilustratif);
> > - verifikasi efektivitas fix terhadap **kondisi exploit asli**;
> > - dokumentasikan evidence, notifikasi stakeholder;
> > - lacak adopsi, pertahankan visibilitas residual exposure;
> > - risk acceptance harus diotorisasi; temporary control punya expiry dan review date;
> > - catat root cause dan aksi pencegahan.
> >
> > Case ditutup **bukan berarti semua deployment bebas residual risk**.

> [!cornell] #### Summary
>
> Patchability menentukan apakah fix benar-benar sampai ke pelanggan. **Remediation, mitigation, compensating control, monitoring, dan retirement** membuat klaim berbeda. Emergency change tetap butuh evidence, advisory harus actionable, dan closure menuntut verifikasi serta pemilik residual risk.

> [!ad-libitum]- Additional Information
>
> #### Virtual Patching
> Rule WAF dapat memblokir pola exploit sementara fix disiapkan. Ini **mitigation**, bukan remediation, dan sering bisa di-bypass.
>
> #### Proyek Eksplorasi Mandiri
> 1. Tulis advisory untuk CVE fiktif di produk payment.
> 2. Baca advisory Log4Shell dan catat bagaimana mitigasinya direvisi.
>
> #### Bacaan Lanjutan
> - FIRST PSIRT Services Framework 1.1
> - CISA Cybersecurity Incident and Vulnerability Response Playbooks
