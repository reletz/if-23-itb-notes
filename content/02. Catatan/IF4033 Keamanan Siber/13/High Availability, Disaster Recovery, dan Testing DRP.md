---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4033 Keamanan Siber]]

> [!cornell] High Availability, Disaster Recovery, dan Testing DRP
>
> > ## Questions/Cues
> >
> > - Apa beda HA dan DR?
> > - Skenario mana yang ditangani HA, mana yang butuh DR?
> > - Bagaimana memilih lokasi site DR dan menghindari jebakan DNS?
> > - Apa lima level testing BCP/DRP?
> > - Apa yang dimaksud recovery time trap?
> >
> > ## Reference Points
> >
> > - IF4033 — Rangkuman Cyber Security (Pages 20-21)
>
> > ### HA vs DR
> >
> > | | High Availability | Disaster Recovery |
> > |---|---|---|
> > | Melindungi dari | Kegagalan **komponen** | Kegagalan tingkat **site** |
> > | Lokasi | Di dalam site yang sama | Lintas lingkungan yang terpisah geografis |
> > | Tujuan | Menghilangkan single point of failure | Memulihkan layanan saat site utama tidak bisa dipulihkan |
> > | Failover | Otomatis, tanpa intervensi | **Disengaja**, manusia men-*declare* DR |
> >
> > | Skenario | HA? | DR? |
> > |---|---|---|
> > | 1 dari 3 web server crash | Ya | Tidak perlu |
> > | Disk database rusak | Ya (RAID/replica) | Tidak perlu |
> > | Data center kampus banjir | Tidak | Ya |
> > | Ransomware mengenkripsi semua server | Tidak (replica ikut terinfeksi) | Ya, **jika DR site terisolasi** |
> > | DBA menghapus database | Tidak | Ya (point-in-time restore) |
> >
> > Dua baris terakhir penting: **replikasi menyalin kesalahan secepat ia menyalin data**.
> >
> > ### Memilih Site DR
> >
> > - **Failure mode** adalah kejadian yang membuat sistem gagal bersamaan. Site DR harus berbeda failure mode: Bekasi–Karawang atau Batam–Singapura dinilai terlalu dekat.
> > - Perhitungkan **mobilitas orang**: RTO 2 jam tetapi engineer butuh 3 jam ke lokasi berarti gagal. Solusinya engineer standby dekat site.
> > - Anti-DDoS **anycast** yang tersebar di banyak lokasi tetap **HA** (satu sistem), bukan DR.
> >
> > ### Jebakan DNS
> >
> > Cerita kelas (Dukcapil): DC di Jakarta dan DR di Batam, tetapi jika DNS dan routing menuju Batam ada di Jakarta, maka saat Jakarta gelap **DR tidak bisa dicapai**. Solusinya: **name server tersebar** di lokasi berbeda, idealnya ada NS di luar domain utama (antisipasi BGP poisoning), dan **TTL DNS moderat** (sekitar 2–3 jam).
> >
> > ### Testing BCP/DRP
> >
> > | Level | Yang terjadi | Peserta |
> > |---|---|---|
> > | 1. **Document review** | Membaca rencana, mencari celah dan info basi | Pemilik rencana |
> > | 2. **Tabletop exercise** | Diskusi skenario simulasi secara verbal, dengan *inject* | Manajemen + lead IT |
> > | 3. **Walkthrough test** | Mengikuti prosedur DR tanpa menyentuh production | Tim IT |
> > | 4. **Parallel test** | DR site dinyalakan, production tetap jalan | Seluruh tim IT |
> > | 5. **Full interruption** | Failover sengaja, production dimatikan | Semua orang |
> >
> > Makin tinggi level, makin meyakinkan buktinya, tetapi makin mahal dan berisiko. GitLab bahkan tidak pernah mencapai level 1 untuk prosedur restore-nya.
> >
> > **Recovery time trap**: RTO yang tertulis adalah **target, bukan jaminan**. Banyak organisasi mendapati MTTR nyata **3–5×** RTO yang ditulis. Satu-satunya cara tahu MTTR ≤ RTO adalah **mengukur waktu restore sungguhan**. Belum pernah tes restore berwaktu berarti RTO hanyalah tebakan.
> >
> > ### Key Takeaways Resilience
> >
> > 1. **BIA** menggerakkan semuanya: RTO/RPO diturunkan dari dampak bisnis.
> > 2. **0 error** berarti tes restore.
> > 3. Ransomware mengincar backup dulu (`T1490`); vault immutable adalah pertahanannya.
> > 4. **HA ≠ DR**.
> > 5. Cakupan BCDR meluas: PVC, Terraform state, SBOM.
> > 6. Rencana yang tidak diuji adalah asumsi.
> >
> > | ISO 27002 | Judul | Kaitan |
> > |---|---|---|
> > | 5.29 | Information security during disruption | Kontrol keamanan tetap aktif saat failover DR |
> > | 5.30 | ICT readiness for business continuity | Sistem ICT dirancang memenuhi kebutuhan BCP |
> > | 8.13 | Information backup | Frekuensi, testing, retention, offsite, proteksi ransomware |

> [!cornell] #### Summary
>
> **HA** menangani kegagalan komponen secara otomatis di satu site; **DR** menangani kegagalan site atau data lewat keputusan manusia. Site DR harus beda **failure mode**, dan **DNS** tidak boleh bergantung pada site utama. Rencana diuji bertahap dari **document review** sampai **full interruption**; tanpa pengukuran, **RTO** hanya tebakan. Kontrol terkait: ISO 27002 **5.29, 5.30, 8.13**.

> [!ad-libitum]- Additional Information
>
> #### Chaos Engineering
> Menyuntikkan kegagalan terkendali di production (Chaos Monkey) untuk menguji HA secara terus-menerus.
>
> #### Failback
> Kembali ke site utama setelah pulih juga harus direncanakan, termasuk sinkronisasi balik data yang ditulis di DR.
>
> #### Proyek Eksplorasi Mandiri
> 1. Susun skenario tabletop "ransomware H-1 UAS" dengan tiga inject, lalu jalankan bersama teman.
>
> #### Bacaan Lanjutan
> - NIST SP 800-84, *Guide to Test, Training, and Exercise Programs*.
