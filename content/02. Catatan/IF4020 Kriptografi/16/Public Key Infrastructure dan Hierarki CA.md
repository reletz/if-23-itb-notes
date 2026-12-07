---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4020 Kriptografi]]

> [!cornell] Public Key Infrastructure dan Hierarki CA
>
> > ## Questions/Cues
> >
> > - Apa itu PKI dan mengapa dibutuhkan?
> > - Apa komponen PKI dan tanggung jawab masing-masing?
> > - Mengapa CA disusun hierarkis?
> > - Bagaimana browser mempercayai sebuah sertifikat?
> >
> > ## Reference Points
> >
> > - IF4020 Kriptografi — Public Key Infrastructure (Slides 2-16)
>
> > ### Definisi
> >
> > Pemakaian kriptografi kunci publik yang luas membutuhkan infrastruktur untuk **membuat, menyimpan, memverifikasi, dan membuang** sertifikat digital sekaligus mengatur CA dan kebijakan. **PKI** adalah gabungan **hardware, software, aturan, kebijakan, dan prosedur** untuk mengelola sertifikat digital sepanjang siklus hidupnya. Tujuannya memfasilitasi transaksi elektronik yang aman (perbankan, e-commerce, surat elektronik) melalui saluran tidak aman.
> >
> > PKI **bukan satu produk atau satu server**: ia mencakup teknologi, kebijakan, personel, proses, dan pengawasan, sehingga pihak yang belum saling mengenal dapat membangun kepercayaan.
> >
> > ### Komponen dan Peran
> >
> > | Komponen | Tanggung jawab |
> > |---|---|
> > | **CA** | menerbitkan, menandatangani, memperbarui, mencabut sertifikat |
> > | **RA** | memeriksa identitas dan kelayakan pemohon |
> > | **Subscriber** | subjek sertifikat; wajib menjaga kunci privat |
> > | **Relying party** | memutuskan apakah sertifikat dipercaya untuk suatu transaksi (bank, toko online) |
> > | **Repository** | menyediakan sertifikat, CRL, dan metadata |
> > | **Policy Authority** | menetapkan kebijakan, standar, profil, persyaratan operasional |
> >
> > Alur pada slide: pemohon mengajukan permohonan, identitasnya diverifikasi, CA menerbitkan sertifikat dan memperbarui informasi di repositori; Bob mengirim pesan bertanda tangan beserta sertifikatnya; penerima memverifikasi tanda tangan dan dapat meminta pemeriksaan ke **VA (Validation Authority)**, istilah yang menurut slide khusus di Amerika.
> >
> > ### Masalah yang Diselesaikan
> >
> > **Autentikasi** identitas, **integritas** data lewat tanda tangan, **kerahasiaan** (pertukaran kunci untuk kanal terenkripsi), dan **akuntabilitas** (sertifikat, kebijakan, log untuk audit).
> >
> > ### Hierarki CA
> >
> > ```mermaid
> > flowchart TD
> >     R["Root CA<br/>idealnya offline"] --> I1["Intermediate CA 1"]
> >     R --> I2["Intermediate CA 2"]
> >     I1 --> A["Alice"]
> >     I1 --> B["Bob"]
> >     I2 --> S["CA lebih kecil"]
> >     S --> F["Freddy"]
> > ```
> >
> > - **Root CA** menetapkan kebijakan manajemen sertifikat dan dipercaya semua pengguna. Ia mensertifikasi CA aras satu dengan **root key** (kunci privat root).
> > - **Intermediate CA** lebih kecil atau lebih spesifik, sehingga PKI bisa berkembang tanpa membebani root.
> > - Struktur pohon menghasilkan lintasan yang disebut **certificate path / certificate chain**: tanda tangan diverifikasi dari daun hingga root.
> >
> > Contoh hierarki lain pada slide dipakai untuk sertifikat kartu kredit Visa dan Mastercard.
> >
> > ### CA di Web Browser
> >
> > Browser menyimpan **daftar Root CA tepercaya**. Sertifikat yang rantainya ditandatangani salah satu root itu dapat dipercaya. Jadi organisasinya berupa **beberapa pohon** (Root CA1, CA2, ..., CAn), masing-masing dengan intermediate dan sertifikat domain di bawahnya.

> [!cornell] #### Summary
>
> **PKI** adalah kerangka teknologi, kebijakan, dan prosedur untuk mengelola sertifikat digital. Pelakunya **CA, RA, subscriber, relying party, repository, dan policy authority**. CA disusun sebagai **pohon**: **Root CA** yang sangat dilindungi mensertifikasi **intermediate CA**, membentuk **certificate chain**. Browser mempercayai sertifikat bila rantainya berujung pada root di daftar tepercayanya.

> [!ad-libitum]- Additional Information
>
> #### Web of Trust sebagai Alternatif
>
> PGP tidak memakai CA pusat; pengguna saling menandatangani kunci (*web of trust*). Lebih terdesentralisasi, tetapi sulit diskalakan.
>
> #### Titik Lemah Model Browser
>
> Setiap Root CA di *trust store* dapat menerbitkan sertifikat untuk domain apa pun. Pada 2011 peretasan **DigiNotar** menghasilkan sertifikat palsu untuk Google, dan CA itu akhirnya dihapus dari browser. Mitigasinya: Certificate Transparency dan *CAA record* pada DNS.
>
> #### Proyek Eksplorasi Mandiri
> 1. Buka daftar root CA di browser atau `/etc/ssl/certs`, hitung jumlahnya, dan cari yang berasal dari Indonesia.
>
> #### Bacaan Lanjutan
> - RFC 4158, *Certification Path Building*.
> - CA/Browser Forum, *Baseline Requirements*.
