---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4033 Keamanan Siber]]

> [!cornell] Trust Boundary dan Defense in Depth pada Campus App
>
> > ## Questions/Cues
> >
> > - Apa kelemahan desain awal Campus App?
> > - Bagaimana defense in depth disusun per lapis?
> > - Apa itu trust boundary dan apa yang dibutuhkan di setiap crossing?
> > - Mengapa trust boundary ditentukan sebelum least privilege?
> > - Kapan kita berhenti menambah kontrol?
> >
> > ## Reference Points
> >
> > - IF4033 — Rangkuman Cyber Security (Pages 6-7)
>
> > ### Desain Awal: tanpa kontrol
> >
> > `Student device → satu service (login, enrollment, grades, payments) → data tier`
> >
> > | Masalah | Akibat |
> > |---|---|
> > | Tidak ada gateway, rate limiting, WAF | Brute force dan flooding langsung mengenai aplikasi |
> > | Tidak ada input validation, query mentah ke DB | SQL injection |
> > | Tidak ada enkripsi in transit maupun at rest | Penyadapan; DB yang dicuri langsung terbaca |
> > | Kredensial admin dipakai bersama, tanpa authorization per user | Tidak bisa ditelusuri siapa berbuat apa |
> > | Satu flat network | Tidak ada apa pun antara request dan DB |
> > | Tidak ada logging atau monitoring | Serangan tidak pernah diketahui |
> >
> > Dari diskusi kelas: satu service berarti masalah **availability** (satu overload, semua mati) dan **blast radius** besar. Masih perlu **key management** (siapa menyimpan kunci, bagaimana rotasi), zero trust dan segmentasi antar service, backup, redundancy, IDS, dan deteksi lateral movement. Firewall bisa bertingkat: **network firewall**, **WAF** (melindungi web app), dan **database firewall** (melindungi DB).
> >
> > ### Desain Defense in Depth
> >
> > ```mermaid
> > flowchart TB
> >     U["Student device"] --> E["Edge<br/>WAF + DDoS protection"]
> >     E --> G["API Gateway<br/>authentication, rate limit, schema validation"]
> >     G --> S["Services<br/>authorization per objek, input validation"]
> >     S --> D["Data tier<br/>enkripsi, akun DB least-privilege"]
> >     M["Monitoring melintang<br/>log, SIEM, alert"] -.- E
> >     M -.- G
> >     M -.- S
> >     M -.- D
> > ```
> >
> > Inti defense in depth: **setiap lapis mengasumsikan lapis sebelumnya sudah gagal**. Service tetap memvalidasi input walaupun sudah ada WAF. Tanpa monitoring berlaku *"no observability, no security"*. Analogi kelas: coretan kecil di kota yang langsung dibersihkan membuat kota tetap bersih, sedangkan yang dibiarkan membuat kota cepat penuh coretan.
> >
> > ### Trust Boundary
> >
> > **Trust boundary** adalah tempat data berpindah antar zona dengan tingkat kepercayaan berbeda, dan di situlah sebagian besar ancaman berkumpul. Contoh: Internet → API gateway, gateway → internal service, service → database, dan service → API pihak ketiga (payment, SSO, LMS).
> >
> > **Rule of thumb**: setiap panah yang melintasi boundary butuh **authentication, validation, dan logging**.
> >
> > Poin dari kelas:
> >
> > - **Urutan**: tentukan trust boundary dulu, baru least privilege. Least privilege dibutuhkan *karena* boundary-nya berbeda, jadi jangan dibalik.
> > - Dua fungsi yang diakses pihak yang sama (mahasiswa mengambil kuliah dan membayar) berada dalam **satu trust boundary**, tidak wajib disegmentasi. Kelompokkan dengan *policy group*.
> > - **App vs DB berbeda boundary**: app hanya mengekspos sebagian query, sedangkan akun DB bisa menjalankan semua query. Tanyakan apakah akun DB yang dipakai app bisa mengubah data yang tidak boleh. Bila perlu pisahkan akun (misalnya akun TU lebih kuat daripada akun mahasiswa).
> > - **TLS termination** di edge berarti di dalamnya plaintext, sehingga boundary di dalam tetap perlu kontrol.
> > - Setiap pengecekan memakan waktu, sehingga kontrol biasanya dikelompokkan. **JWT** dipilih karena verifikasinya cukup komputasi lokal tanpa query ke session store.
> >
> > ### Siklus Arsitektur dan Threat Modeling
> >
> > ```mermaid
> > flowchart LR
> >     A["Architecture<br/>yang dibangun"] --> T["Threat model<br/>apa yang bisa salah"]
> >     T --> C["Controls<br/>yang ditambahkan"]
> >     C --> V["Validation<br/>berhasil?"]
> >     V --> A
> > ```
> >
> > Threat modeling adalah **aktivitas desain yang berulang**, bukan audit sekali jalan. Berhenti menambah kontrol ketika kontrol tambahan **tidak lagi cost-effective** dibanding pengurangan risikonya. **Risiko sisa ditulis dan diterima secara sadar**. Pengecualian: risiko yang jika diterima berarti melanggar hukum. Analogi kelas: naik motor di Soekarno-Hatta dengan helm full-face, helm batok, atau tanpa helm.

> [!cornell] #### Summary
>
> Campus App tanpa kontrol (satu service, flat network, tanpa validasi, enkripsi, dan logging) diubah menjadi **defense in depth**: edge, gateway, services, data tier, dan monitoring melintang. **Trust boundary** ditentukan lebih dulu, baru **least privilege**; setiap crossing butuh **authentication, validation, logging**. Threat modeling berulang terus, dan kontrol berhenti ditambah saat tidak cost-effective, dengan **residual risk** diterima secara tertulis.

> [!ad-libitum]- Additional Information
>
> #### Trade-off JWT
> Verifikasi lokal cepat, tetapi token **sulit dicabut** sebelum kedaluwarsa. Mitigasinya: masa berlaku pendek, refresh token yang bisa dicabut, atau denylist. Lihat [[Session Management dan Token-Based Authentication]].
>
> #### Cara Menjawab di Ujian
> Untuk tiap boundary tulis tiga hal: autentikasinya apa, validasinya apa, dan log apa yang dicatat.
>
> #### Proyek Eksplorasi Mandiri
> 1. Gambar DFD aplikasi tugas besar sendiri, tandai semua trust boundary, lalu periksa tiap panah yang melintasinya.
>
> #### Bacaan Lanjutan
> - OWASP Application Security Verification Standard (ASVS).
