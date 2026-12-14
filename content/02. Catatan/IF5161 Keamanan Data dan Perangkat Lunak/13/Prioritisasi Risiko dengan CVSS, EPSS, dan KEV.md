---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5161 Keamanan Data dan Perangkat Lunak]]

> [!cornell] Prioritisasi Risiko dengan CVSS, EPSS, dan KEV
>
> > ## Questions/Cues
> >
> > - Apa yang diukur CVSS v4.0?
> > - Apa yang diprediksi dan tidak diprediksi EPSS?
> > - Apa arti CVE masuk KEV?
> > - Dimensi apa dalam prioritisasi?
> > - Dari tiga vulnerability, mana didahulukan dan mengapa?
> >
> > ## Reference Points
> >
> > - IF5161 — W12 Product Security Response (Pages 16-21)
>
> > ### Dari Severity ke Aksi
> >
> > Deskripsikan severity konsisten → estimasi likelihood eksploitasi → tambahkan exposure, reachability, dampak, compensating control → nilai patchability → pilih **remediate, mitigate, accept, transfer, atau retire**. **Priority adalah keputusan**, bukan skor yang disalin dari database.
> >
> > ### CVSS v4.0
> >
> > | Metric group | Isi |
> > |---|---|
> > | **Base** | karakteristik intrinsik exploit dan dampak |
> > | **Threat** | exploit maturity yang peka waktu |
> > | **Environmental** | penyesuaian dengan konteks konsumen |
> > | **Supplemental** | konteks tambahan, tidak mengubah skor |
> >
> > Publikasikan versi, vector, dan tipe skor (**CVSS-B, -BT, -BE, -BTE**). **Base score saja bukan prioritas patch.**
> >
> > ### EPSS
> >
> > **EPSS** memprediksi aktivitas eksploitasi teramati atas CVE yang sudah publik dalam **30 hari** ke depan. Ia diperbarui harian, tidak tahu apakah organisasi memakai produknya, tidak mengestimasi kerusakan, tidak memperhitungkan compensating control, dan harus digabung dengan impact serta exposure. **Jangan kalikan EPSS dengan CVSS lalu menyebutnya risiko.**
> >
> > ### CISA KEV
> >
> > Katalog **Known Exploited Vulnerabilities** adalah evidence **eksploitasi historis**, bukan forecast. Kehadirannya sangat menaikkan urgensi bila produk applicable; ketiadaannya tidak membuktikan tak pernah dieksploitasi. Pemetaan tetap butuh inventory dan versi.
> >
> > ### Model Multidimensi
> >
> > ```mermaid
> > flowchart LR
> >     S["Severity"] --> D["Keputusan prioritas"]
> >     T["Threat"] --> D
> >     E["Exposure"] --> D
> >     B["Business impact"] --> D
> >     C["Control strength"] --> D
> >     R["Remediation cost &amp; safety"] --> D
> > ```
> >
> > Jaga dimensi tetap terlihat, jangan dilebur terlalu dini. Prioritisasi yang baik **menjelaskan mengapa** satu kasus didahulukan.
> >
> > ### Contoh Tiga Vulnerability
> >
> > | | Fakta |
> > |---|---|
> > | **A** | CVSS 9.8, fitur tidak reachable, tanpa eksploitasi |
> > | **B** | CVSS 7.5, internet-facing, **KEV-listed**, service sensitif |
> > | **C** | CVSS 6.5, internal, EPSS tinggi, segmentasi kuat |
> >
> > **B biasanya pertama**, tetapi keputusan harus menyatakan applicability, impact, dan confidence.

> [!cornell] #### Summary
>
> **CVSS** mengomunikasikan severity, **EPSS** probabilitas eksploitasi 30 hari, **KEV** eksploitasi yang sudah terbukti. Tak satu pun adalah risiko. Prioritas lahir dari gabungan **severity, threat, exposure, impact, control, dan patchability** yang dijelaskan secara eksplisit.

> [!ad-libitum]- Additional Information
>
> #### SSVC
> **Stakeholder-Specific Vulnerability Categorization** memakai decision tree (exploitation, exposure, mission impact) dengan output seperti *Track, Attend, Act*, alternatif terhadap ranking skor.
>
> #### Proyek Eksplorasi Mandiri
> 1. Ambil lima CVE, kumpulkan CVSS vector, EPSS (api.first.org), dan status KEV, lalu urutkan beserta alasannya.
> 2. Hitung CVSS-BE untuk satu CVE pada lingkunganmu.
>
> #### Bacaan Lanjutan
> - FIRST CVSS v4.0 Specification
> - FIRST EPSS FAQ
