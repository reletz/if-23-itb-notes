---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5161 Keamanan Data dan Perangkat Lunak]]

> [!cornell] Pemilihan PET dan Studi Kasus Analitik Kesehatan
>
> > ## Questions/Cues
> >
> > - Teknologi mana cocok untuk requirement tertentu?
> > - Evidence apa yang harus disiapkan tim engineering?
> > - Apa alternatif desain kasus rumah sakit?
> > - Bagaimana menulis architecture decision record?
> > - Apa yang masih belum terbukti setelah attestation?
> >
> > ## Reference Points
> >
> > - IF5161 — W08 Confidential Computing Part 1 (Pages 37-45); Part 2 (Pages 6-11)
>
> > ### Seleksi Berdasarkan Requirement
> >
> > | Requirement | Kandidat |
> > |---|---|
> > | Cloud host tidak boleh membaca plaintext saat komputasi | TEE atau FHE |
> > | Beberapa organisasi menghitung bersama tanpa menyatukan data | MPC atau FL + secure aggregation |
> > | Statistik publik harus membatasi privacy loss individu | differential privacy |
> > | User membuktikan eligibility tanpa identitas penuh | ZKP atau selective-disclosure credential |
> > | Data training tetap lokal | federated learning + kontrol privasi |
> > | Verifier publik memeriksa komputasi mengikuti aturan | ZKP, verifiable computation, attested execution |
> > | Software stack lama berjalan di host tidak dipercaya | confidential VM + attestation-based key release |
> >
> > ### Alternatif Kasus Healthcare
> >
> > | Alternatif | Kelebihan | Keterbatasan |
> > |---|---|---|
> > | Cloud pusat + enkripsi | operasional sederhana | cloud melihat plaintext saat proses |
> > | Confidential VM | stack analitik lama tetap jalan | trust ke hardware dan attestation |
> > | Federated learning | tanpa pooling data | update bocor, poisoning |
> > | FL + secure aggregation + DP | privasi participant lebih kuat | utility dan operasional |
> > | MPC analytics | tidak ada pihak menerima semua input | komunikasi dan kompleksitas |
> > | FHE inference | evaluator tanpa decryption key | performa, operasi terbatas |
> >
> > ### Architecture Decision Record
> >
> > - **Decision**: confidential VM untuk inference, DP untuk laporan agregat.
> > - **Context**: data pasien rahasia dari operator cloud; laporan keluar dari protected boundary.
> > - **Alternatives**: VM biasa, MPC, FHE inference, on-premises.
> > - **Assumptions**: attestation service, approved measurement, firmware ter-patch, output schema terkontrol.
> > - **Evidence**: attestation test, key-release log, penetration test, DP accounting, benchmark.
> >
> > ### Security Claim dan yang Belum Terbukti
> >
> > Klaim yang bisa dipertahankan: *rekam medis rahasia dari cloud host selagi approved analytics code memprosesnya, dan key dilepas hanya setelah environment memenuhi attestation policy rumah sakit*. Yang **belum** terbukti: kode analitik bebas vulnerability, output tidak mengungkap data pasien, tidak ada side channel, dependency tepercaya, policy dan reference values benar, serta rollback tidak mungkin.
> >
> > ### Evidence dari Tim Engineering
> >
> > **Design evidence**: threat model dan trust boundary, security/privacy claim, decision record, data dan key lifecycle, perilaku failure/fallback. **Verification evidence**: test policy attestation, analisis side channel dan rollback, accounting privacy budget, review parameter kripto, evaluasi performa dan utility. Semua evidence harus menyebut **scope, asumsi, freshness, dan limitasi**.
> >
> > ### Exit Ticket: Empat Pernyataan
> >
> > ```mermaid
> > flowchart LR
> >     T["Threat model"] --> C["Security claim"]
> >     C --> M["Mechanism + evidence"]
> >     M --> D["Decision + residual risk"]
> > ```
> >
> > **Claim** (melindungi apa, dari siapa), **mechanism** (teknologi apa), **evidence** (bukti apa yang membenarkan rilis), **residual risk** (apa yang di luar klaim). Arsitektur yang dapat dipertahankan menjelaskan jaminan **sekaligus batasnya**.

> [!cornell] #### Summary
>
> Pemilihan PET dimulai dari **adversary, asumsi trust, dan output yang diizinkan**, bukan dari label teknologi. Untuk kasus healthcare, gabungan seperti **confidential VM + DP** dicatat dalam ADR beserta alternatif, asumsi, dan evidence. Klaim yang kredibel selalu menyatakan apa yang belum terbukti dan siapa pemilik residual risk.

> [!ad-libitum]- Additional Information
>
> #### Latihan Kasus Fraud
> Bank dan e-commerce ingin mendeteksi pola fraud bersama tanpa berbagi record pelanggan. Kandidat utama: **Private Set Intersection** atau MPC; pelengkap: DP pada statistik keluaran. Residual leakage: keanggotaan irisan itu sendiri.
>
> #### Proyek Eksplorasi Mandiri
> 1. Jawab: kapan TEE hanya memindahkan trust dari software ke vendor hardware?
> 2. Buat ADR satu halaman untuk kasus fraud di atas.
>
> #### Bacaan Lanjutan
> - ENISA, *Data Protection Engineering*
> - CCC, *Basics of Trusted Execution Environments*
