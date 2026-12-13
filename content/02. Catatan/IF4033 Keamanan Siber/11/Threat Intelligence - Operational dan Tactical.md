---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4033 Keamanan Siber]]

> [!cornell] Threat Intelligence - Operational dan Tactical
>
> > ## Questions/Cues
> >
> > - Apa beda threat intel level operational dan tactical?
> > - Bagaimana IoC dibagikan, dan apa fungsi STIX, TAXII, serta TLP?
> > - Bagaimana CVE dan Shodan dipakai untuk keputusan strategis?
> > - Apa artinya jika sandbox dan threat intel tidak menemukan apa-apa?
> > - Mengapa "aman" tidak sama dengan "resilient"?
> >
> > ## Reference Points
> >
> > - IF4033 — Rangkuman Cyber Security (Pages 4-5)
>
> > ### Apa itu Threat Intelligence
> >
> > **Threat intelligence** adalah informasi tentang ancaman yang sudah diolah sehingga bisa dipakai untuk **mengambil keputusan**. Daftar IP mentah hanyalah data. Ia menjadi intelligence ketika kita tahu dari mana asalnya, seberapa bisa dipercaya, dan apa yang harus dilakukan terhadapnya.
> >
> > ### Level Operational: dari info langsung ke blokir
> >
> > Begitu malware baru ditemukan dan **IoC (Indicator of Compromise)** sudah didapat (hash file, IP, domain, YARA rule), IoC itu didaftarkan ke **semua kontrol yang dimiliki**: firewall, IDS, repository antivirus/EDR, dan YARA rules. Kegiatan "dapat info, langsung pakai untuk memblokir" inilah threat intel operational.
> >
> > Kata "semua" penting. Jika hash hanya didaftarkan di antivirus, tetapi domain C2-nya tidak masuk firewall, mesin yang tidak ber-antivirus (server lama, perangkat IoT) tetap bisa berkomunikasi dengan penyerang. Di organisasi matang alur ini **diotomasi**: IoC baru masuk, kontrol langsung ter-update.
> >
> > ```mermaid
> > flowchart LR
> >     S["Sumber<br/>analisis internal, feed, peer"] --> I["IoC<br/>hash, IP, domain, YARA"]
> >     I --> FW["Firewall"]
> >     I --> IDS["IDS"]
> >     I --> EDR["Antivirus / EDR"]
> >     I --> SH["Dibagikan ke peer<br/>STIX lewat TAXII, ditandai TLP"]
> > ```
> >
> > ### Berbagi Intel: STIX, TAXII, TLP
> >
> > | Standar | Fungsi | Analogi |
> > |---|---|---|
> > | **STIX** | Format/bahasa data threat intel (indikator, aktor, kampanye, relasinya) | Isi dan tata bahasa surat |
> > | **TAXII** | Protokol transport (di atas HTTPS) untuk bertukar STIX | Jasa pengiriman surat |
> > | **TLP** | Label sejauh mana informasi boleh diteruskan | Cap "rahasia" di amplop |
> >
> > | TLP 2.0 | Boleh dibagikan ke |
> > |---|---|
> > | **TLP:RED** | Hanya penerima langsung, tidak boleh diteruskan |
> > | **TLP:AMBER** | Organisasi penerima beserta kliennya, sebatas perlu tahu |
> > | **TLP:AMBER+STRICT** | Hanya internal organisasi penerima |
> > | **TLP:GREEN** | Komunitas/sektor, tidak dipublikasikan |
> > | **TLP:CLEAR** | Publik |
> >
> > Mengapa harus berbagi? Serangan bisa **khusus menarget sektor atau organisasi kita**, sehingga tidak pernah muncul di feed publik. Contoh: sebuah bank dengan banyak anak perusahaan dan bank peer. Jika satu kena, yang lain perlu segera diberi tahu karena kemungkinan menjadi target berikutnya.
> >
> > **Feed** (gratis atau berbayar) biasanya berisi IoC dan daftar IP bereputasi buruk (spammer, botnet). Feed open source harus **diperiksa kualitasnya** dulu. Feed yang buruk menghasilkan *false positive* yang memblokir layanan sah. Advisory juga sebaiknya mengalir lewat kanal threat intel dengan detail yang bisa ditindaklanjuti (versi terdampak, CVE, IoC), bukan sekadar surat edaran.
> >
> > ### Level Tactical: strategi dan pilihan desain
> >
> > Level ini bukan urusan harian, melainkan **arah keputusan**.
> >
> > - **CVE**: vulnerability yang sudah di-disclose dan diberi nomor lewat program CVE. Tidak semua celah masuk CVE; sebagian langsung di-patch vendor diam-diam.
> > - **Rate of vulnerability vendor** untuk keputusan beli (misalnya firewall Palo Alto vs Fortinet). Banyak CVE punya dua sisi: vendor responsif, tetapi juga banyak diincar. Vendor yang rajin mem-patch sering lebih baik daripada vendor yang "sepi" karena tidak pernah diperiksa.
> > - **Shodan** sebagai feed: berapa IP dan layanan organisasi yang terlihat dari internet. Itulah **attack surface**. Setiap pintu adalah vektor masuk, jadi tanyakan: apakah semua yang *public-facing* memang perlu?
> >
> > | Aspek | Operational | Tactical |
> > |---|---|---|
> > | Horizon | Jam sampai hari | Bulan sampai tahun |
> > | Bahan | IoC | Tren CVE, exposure, perilaku vendor |
> > | Tindakan | Blokir, deteksi | Pilih produk, ubah desain, kurangi exposure |
> > | Pelaku | SOC, engineer | Arsitek, CISO |
> >
> > ### Kalau Threat Intel Tidak Menemukan Apa-apa
> >
> > Malware dilempar ke sandbox, antivirus, dan threat intel, hasilnya kosong. Itu **bukan berarti aman**. Kemungkinannya:
> >
> > 1. Payload baru yang belum beredar.
> > 2. **Polymorphic**: bentuk file berubah sehingga signature/hash tidak cocok.
> > 3. **Targeted attack / APT** yang memang hanya menyerang kita, jadi jangan berharap orang lain sudah terkena lebih dulu.
> >
> > Solusinya **forensik dan malware analysis manual** (lihat [[Analisis Malware Aman, Perilaku, dan Deteksi]]).
> >
> > ### Aman vs Resilient
> >
> > Sistem bisa **tidak terlalu aman tetapi resilient**: begitu bobol, cepat pulih. Kecepatan respons insiden ikut menentukan keamanan. Jika malware sudah jelas masuk, jangan berlama-lama berdebat "ini benar malware atau bukan". Langsung lanjut: **mengapa bisa masuk, dan apa langkah berikutnya**.

> [!cornell] #### Summary
>
> **Threat intel operational** memakai **IoC** untuk langsung memblokir di semua kontrol, idealnya otomatis, dan saling berbagi lewat **STIX/TAXII** dengan batasan **TLP**. **Threat intel tactical** memakai tren **CVE**, perilaku vendor, dan exposure (misalnya dari **Shodan**) untuk keputusan desain dan pembelian. Hasil kosong dari sandbox dan feed bisa berarti malware baru, polymorphic, atau **APT**, sehingga perlu analisis manual. Selain aman, organisasi harus **resilient**.

> [!ad-libitum]- Additional Information
>
> #### Piramida Intelligence
> Literatur sering membagi tiga level: **strategic** (arah bisnis, untuk pimpinan), **operational** (kampanye dan TTP), dan **tactical** (IoC). Perhatikan bahwa penamaan tersebut **terbalik** dengan rangkuman kuliah ini untuk operational dan tactical. Saat ujian, pakai definisi kelas dan jelaskan maksudnya.
>
> Model **Pyramid of Pain** (David Bianco): memblokir hash mudah dielakkan penyerang, sedangkan mendeteksi **TTP** memaksa mereka mengubah cara kerja. Ini terkait dengan [[MITRE ATT-CK, Taktik, dan Studi Volt Typhoon]].
>
> #### Proyek Eksplorasi Mandiri
> 1. Jalankan instance **MISP** lokal, impor satu feed publik, lalu ekspor sebagai STIX.
> 2. Cari layanan milik lab sendiri di Shodan dan daftar yang tidak perlu terekspos.
>
> #### Bacaan Lanjutan
> - OASIS STIX/TAXII 2.1.
> - FIRST Traffic Light Protocol 2.0.
