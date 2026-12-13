---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4033 Keamanan Siber]]

> [!cornell] Serangan Software Supply Chain dan Risiko Dependensi
>
> > ## Questions/Cues
> >
> > - Mengapa supply chain menjadi attack surface kritis?
> > - Bagaimana serangan 3CX berlangsung dan apa pelajarannya?
> > - Apa contoh serangan supply chain lain?
> > - Bagaimana memprioritaskan dependensi yang berisiko, termasuk yang tanpa CVSS?
> >
> > ## Reference Points
> >
> > - IF4033 — Rangkuman Cyber Security (Pages 27, 29)
>
> > ### Mengapa Kritis
> >
> > - Aplikasi modern mengimpor ratusan paket open source, dan tiap paket mengimpor puluhan lagi (**dependensi transitif**).
> > - Serangan pada satu library populer menyebar diam-diam ke semua penggunanya.
> > - Contoh: Log4Shell (2021), XZ Utils backdoor (2024), 3CX (2023).
> > - **UniNus**: student portal punya 1 dependensi langsung (framework web Python) yang ternyata menarik 47 paket, termasuk satu dengan maintainer tunggal yang tidak commit 14 bulan.
> > - **PT Maju Energi**: ERP keuangan lapangan berjalan di platform vendor yang membundel library XML terakhir diaudit 2019.
> >
> > ### Studi Kasus 3CX (2023)
> >
> > ```mermaid
> > flowchart TB
> >     X["X_TRADER diracuni<br/>supply chain sebelumnya"] --> B["Build system 3CX<br/>dikompromi"]
> >     B --> I["DLL jahat masuk installer<br/>ber-signature"]
> >     I --> C["Pelanggan: bank, rumah sakit,<br/>manufaktur"]
> > ```
> >
> > Aplikasi desktop VoIP 3CX mendistribusikan update yang ditrojan ke pelanggannya sendiri (rangkuman menyebut 600.000+ endpoint). Karena installer **ber-signature sah**, pemeriksaan signature saja tidak membantu. Pelajaran: **satu breach supply chain memungkinkan breach berikutnya**.
> >
> > Paralel: jika repo plugin LMS yang dikelola tim kecil dikompromi, semua universitas pemakainya kena bersamaan. Jika update server vendor firmware dikompromi, 40 field site ter-update malware semalam.
> >
> > ### Contoh Lain
> >
> > | Kasus | Inti |
> > |---|---|
> > | **SolarWinds** | Update server tool network management dikompromi; berbahaya karena ia "sistem yang mengawasi sistem lain" |
> > | **Stuxnet** | Hanya aktif pada konfigurasi PLC Siemens persis milik target, agar tidak salah serang |
> > | **Log4j** | Banyak yang tidak sadar memakainya karena terbawa produk lain (Elasticsearch, Alfresco) |
> > | **Typosquatting** | Paket jahat dengan nama mirip library populer |
> >
> > Analogi: memasak sendiri tidak menjamin bebas keracunan. Beras, minyak, telur, dan pakan ayamnya dari mana? Masalah terus bergeser ke **hulu**, jadi pastikan ada kendali atas dependensi.
> >
> > ### Latihan Prioritas Dependensi (LMS UniNus)
> >
> > | Paket | Versi | Commit terakhir | Maintainer | CVSS |
> > |---|---|---|---|---|
> > | `auth-lib` | 1.2.3 | 3 tahun lalu | 1 | 9.8 Critical |
> > | `pdf-render` | 4.0.1 | 2 bulan lalu | 12 | None |
> > | `xmlparse` | 2.1.0 | 8 bulan lalu | 3 | 7.5 High |
> > | `uninus-attendance` | 2.0.1 | 26 bulan lalu | 1 | None |
> >
> > 1. **`auth-lib`**: CVSS 9.8, komponen autentikasi, maintainer tunggal, mati 3 tahun. Jelas prioritas utama.
> > 2. **`uninus-attendance`**: tanpa CVSS, tetapi satu maintainer dan 26 bulan tanpa update. **Tidak ada skor ≠ aman**, ini risiko tersembunyi (*abandoned*).
> > 3. **`xmlparse`**: CVSS 7.5 tetap di-patch, tetapi masih aktif dikelola.
> > 4. **`pdf-render`**: sehat.
> >
> > Intinya: jangan hanya mengikuti angka. Pertimbangkan **fungsi komponen, kesehatan proyek, dan jumlah maintainer**.

> [!cornell] #### Summary
>
> Dependensi **transitif** memperluas attack surface jauh melebihi yang terlihat. Kasus **3CX** menunjukkan update ber-signature pun bisa beracun jika **build system** dikompromi, dan satu serangan bisa berantai. Prioritas dependensi mempertimbangkan **CVSS, fungsi, dan kesehatan proyek**: paket tanpa skor tetapi terbengkalai tetap berisiko.

> [!ad-libitum]- Additional Information
>
> #### Catatan Terkait
> [[Attack Vectors dan Studi Kasus Serangan Supply Chain]], [[Software Supply Chain Security dan SBOM]].
>
> #### Sinyal Kesehatan Paket
> **OpenSSF Scorecard** menilai praktik repositori; **EPSS** memperkirakan probabilitas eksploitasi CVE, melengkapi CVSS.
>
> #### Proyek Eksplorasi Mandiri
> 1. Jalankan `pip-audit` atau `npm audit` pada proyek sendiri dan hitung dependensi langsung vs transitif.
>
> #### Bacaan Lanjutan
> - CISA, analisis insiden 3CX dan SolarWinds.
