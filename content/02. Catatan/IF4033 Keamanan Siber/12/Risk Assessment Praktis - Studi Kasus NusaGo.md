---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4033 Keamanan Siber]]

> [!cornell] Risk Assessment Praktis - Studi Kasus NusaGo
>
> > ## Questions/Cues
> >
> > - Cara berpikir apa yang dinilai dalam risk assessment?
> > - Bagaimana menentukan properti CIA dari konteks bisnis?
> > - Aset apa yang sebenarnya paling bernilai bagi perusahaan ekspedisi?
> > - Bagaimana satu ancaman bisa punya dua jalur dan dua kontrol?
> > - Biaya apa saja yang harus dihitung untuk kontrol?
> >
> > ## Reference Points
> >
> > - IF4033 — Rangkuman Cyber Security (Page 14)
>
> > ### Cara Berpikir yang Diminta
> >
> > Kasus: **NusaGo**, perusahaan ekspedisi.
> >
> > - **Argumentasi lebih penting daripada benar/salah**. AI bisa membuat gambar dan tabel, tetapi nilai hilang jika kita tidak bisa mempertahankan alasannya.
> > - Gambar arsitektur dibuat agar **trust boundary** dan **attack surface** terlihat. Risiko "admin account takeover" harus bisa ditunjuk terjadi di boundary mana.
> > - Jaga **konsistensi ke atas**: jika di awal aset X penting karena integrity, analisis di bawahnya harus nyambung dengan integrity.
> >
> > ### Pola Jawaban
> >
> > ```mermaid
> > flowchart LR
> >     A["Dampak bisnis"] --> B["Penyebabnya"] --> C["Aset/proses yang dijaga"]
> >     C --> D["Properti CIA"] --> E["Ancaman"] --> F["Kontrol"]
> > ```
> >
> > Jangan melompat langsung ke "pasang firewall".
> >
> > ### Menentukan CIA dari Konteks
> >
> > | Aset | Prioritas | Alasan |
> > |---|---|---|
> > | Ledger/transaksi | **Integrity** | Angka yang berubah berarti uang yang salah |
> > | Riwayat transaksi untuk refund | **Confidentiality** | Dikhawatirkan bocor |
> > | Data shipment/order | Integrity | Alamat atau isi yang diubah membuat barang salah kirim |
> > | Customer profile | **Integrity**, bukan hanya confidentiality | Menentukan akuntabilitas pengirim |
> >
> > ### Contoh Penurunan: risiko kehilangan lisensi
> >
> > Tanyakan: **gara-gara apa** perusahaan ekspedisi ditutup pemerintah? Bukan terutama karena data bocor, melainkan karena **mengirim barang ilegal** (misalnya narkoba). Maka aset yang bernilai adalah **proses yang menjamin pengirim dan isi paket akuntabel**:
> >
> > - KYC/verifikasi identitas saat onboarding.
> > - Data shipment dan order, serta customer profile.
> > - Scanning dan penimbangan paket.
> > - Deteksi transaksi berulang.
> >
> > ### Contoh Jalur Serangan
> >
> > Ancaman: integrity database customer/order rusak lewat akun yang dikompromi.
> >
> > | Attack ID | Jalur | Kontrol |
> > |---|---|---|
> > | Spoofing | Identitas orang lain dipakai lewat API gateway. Request dan pembayarannya sah, hanya identitasnya palsu | Autentikasi kuat di gateway, bot detection, deteksi anomali request |
> > | Injection | Customer → gateway → DB | Validasi input, parameterized query, WAF |
> >
> > Dua jalur, **dua attack ID, dua obat**. MFA tidak menghentikan injection, dan WAF tidak menghentikan login sah dengan kredensial curian.
> >
> > ### Biaya Kontrol di Dunia Nyata
> >
> > - Hitung **TCO (Total Cost of Ownership)**: bukan hanya harga alat, tetapi juga training, maintenance, integrasi, tenaga operasional, dan biaya tersembunyi.
> > - Cara praktis: mulai dari budget security yang ada, lalu minta penawaran vendor. Produk IT sering punya diskon cukup besar (bisa 30–40%).

> [!cornell] #### Summary
>
> Risk assessment dinilai dari **argumentasi yang konsisten dengan kasus**. Mulai dari **dampak bisnis**, turunkan ke penyebab, aset/proses, properti **CIA**, ancaman, lalu kontrol. Pada NusaGo, risiko kehilangan lisensi membuat **akuntabilitas pengirim dan isi paket** menjadi aset penting. Jalur serangan berbeda butuh kontrol berbeda, dan biaya kontrol dihitung sebagai **TCO**.

> [!ad-libitum]- Additional Information
>
> #### Menghitung Risiko Secara Kuantitatif
> Model klasik: **SLE** (kerugian per kejadian) = nilai aset × exposure factor; **ALE** (kerugian tahunan) = SLE × ARO (frekuensi per tahun). Kontrol layak jika penurunan ALE melebihi biaya tahunannya.
>
> #### Catatan Terkait
> [[Security Control, Countermeasure, dan Manajemen Risiko]], [[Alur dan Komponen Threat Analysis]].
>
> #### Proyek Eksplorasi Mandiri
> 1. Terapkan pola enam langkah di atas pada bisnis lain (klinik, koperasi), dan periksa konsistensinya dari bawah ke atas.
>
> #### Bacaan Lanjutan
> - NIST SP 800-30, *Guide for Conducting Risk Assessments*.
> - ISO/IEC 27005.
