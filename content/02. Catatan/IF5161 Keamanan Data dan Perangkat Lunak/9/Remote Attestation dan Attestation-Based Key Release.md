---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5161 Keamanan Data dan Perangkat Lunak]]

> [!cornell] Remote Attestation dan Attestation-Based Key Release
>
> > ## Questions/Cues
> >
> > - Mengapa isolasi saja tidak membuktikan identitas workload?
> > - Apa peran Attester, Verifier, dan Relying Party?
> > - Klaim apa yang ada dalam attestation evidence?
> > - Bagaimana key release diikat ke kondisi workload?
> > - Apa failure mode attestation?
> >
> > ## Reference Points
> >
> > - IF5161 — W08 Confidential Computing Part 1 (Pages 16-22); Part 2 (Pages 4-5)
>
> > ### Isolasi Tidak Membuktikan Identitas
> >
> > Hardware bisa mengisolasi workload, tetapi data owner masih perlu tahu: workload **mana** yang berjalan, konfigurasi dan firmware apa yang menopangnya, apakah evidence **masih segar**, siapa yang menandatanganinya, dan policy apa yang mendefinisikan kondisi yang dapat diterima. Rumusnya: **Isolation + Attestation = policy-based trust**.
> >
> > ### Arsitektur RATS (RFC 9334)
> >
> > ```mermaid
> > flowchart LR
> >     A["Attester<br/>(TEE workload)"] -->|"Evidence"| V["Verifier"]
> >     REF["Reference values &amp;<br/>appraisal policy"] --> V
> >     V -->|"Attestation result"| R["Relying Party<br/>(key broker)"]
> >     R -->|"Key bila policy lolos"| A
> > ```
> >
> > RATS memisahkan **produksi evidence**, **penilaian evidence**, dan **keputusan trust**. Evidence tidak menafsirkan dirinya sendiri; verifier butuh reference values, endorsement, dan appraisal policy.
> >
> > ### Isi Attestation Evidence
> >
> > - identitas hardware dan tipe TEE;
> > - versi firmware dan security version;
> > - **measurement** kode, VM image, atau konfigurasi;
> > - status debug dan fitur keamanan;
> > - **nonce/challenge** untuk freshness;
> > - public key yang terikat ke workload ter-attest.
> >
> > ### Attestation-Based Key Release
> >
> > 1. TEE menghasilkan evidence bertanda tangan tentang platform dan state workload.
> > 2. Verifier memeriksa authenticity, freshness, reference values, dan appraisal policy.
> > 3. Relying party memakai attestation result untuk keputusan otorisasi.
> > 4. Barulah **data-decryption key** diberikan ke environment yang disetujui.
> >
> > Akses kini terikat pada **kondisi workload**, bukan sekadar akun mesin. Pertanyaan kritisnya: **siapa yang menentukan reference values dan acceptance policy?**
> >
> > ### Freshness, Identity, Policy
> >
> > **Freshness** (nonce) mencegah pemakaian ulang evidence lama; **identity** (measurement dan sertifikat) mengikat evidence ke TEE dan workload; **policy** (reference values) menentukan versi dan konfigurasi yang masih diterima. Attestation mendukung keputusan **pada satu waktu tertentu**, bukan jaminan permanen.
> >
> > ### Failure Mode
> >
> > - menerima evidence basi tanpa cek freshness;
> > - mempercayai signing chain tanpa cek revocation atau security version;
> > - mengukur loader tetapi **tidak** konfigurasi aplikasi;
> > - melepas secret sebelum mengikatnya ke attested channel;
> > - policy yang masih menerima versi rentan;
> > - menganggap attestation valid membuktikan **logika aplikasi benar**.
> >
> > Attestation adalah **evidence pipeline**: tiap mata rantai butuh validasi eksplisit dan pemilik.
> >
> > ### Tiga Pembedaan Penting
> >
> > | Pembedaan | Artinya | Yang tidak berarti |
> > |---|---|---|
> > | Encryption vs computation protection | enkripsi melindungi representasi/channel tertentu | TLS/disk encryption melindungi plaintext saat eksekusi |
> > | Isolation vs identity | isolasi memisahkan workload dari komponen host | workload terisolasi otomatis adalah workload yang disetujui |
> > | Evidence vs guarantee | attestation memberi klaim untuk dinilai terhadap policy | workload bebas bug dan side channel |

> [!cornell] #### Summary
>
> **Remote attestation** (RATS) membuat pihak luar bisa menilai TEE: Attester mengirim **evidence**, Verifier menilainya terhadap reference values dan policy, Relying Party memutuskan, misalnya melepas **decryption key**. Nilainya bergantung pada freshness, identity, dan policy; attestation valid **tidak** membuktikan aplikasi bebas bug.

> [!ad-libitum]- Additional Information
>
> #### Secure Key Release di Cloud
> Layanan seperti AWS KMS dengan Nitro attestation atau Azure Key Vault *secure key release* menulis kondisi measurement langsung di **key policy**, sehingga image yang tidak disetujui tidak bisa mendekripsi.
>
> #### Proyek Eksplorasi Mandiri
> 1. Rancang appraisal policy: measurement, minimum firmware version, debug flag, dan umur nonce.
> 2. Simulasikan replay attack pada protokol attestation tanpa nonce, lalu perbaiki.
>
> #### Bacaan Lanjutan
> - IETF RFC 9334, *Remote ATtestation procedureS (RATS) Architecture*
> - NIST SP 800-207, *Zero Trust Architecture*
