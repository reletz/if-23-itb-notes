---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5161 Keamanan Data dan Perangkat Lunak]]

> [!cornell] Trusted Execution Environment dan Residual Risk
>
> > ## Questions/Cues
> >
> > - Apa definisi confidential computing menurut CCC?
> > - Apa yang dijamin dan tidak dijamin TEE?
> > - Apa beda process TEE, confidential VM, dan device TEE?
> > - Apa itu TCB dan mengapa ukurannya penting?
> > - Risiko apa yang tersisa walau memakai TEE?
> >
> > ## Reference Points
> >
> > - IF5161 — W08 Confidential Computing Part 1 (Pages 11-16, 23-26)
>
> > ### Definisi
> >
> > **Confidential computing** menurut *Confidential Computing Consortium* (CCC) adalah perlindungan **data in use** melalui komputasi di dalam **Trusted Execution Environment (TEE)** yang berbasis hardware dan ter-**attest**. Ada dua properti wajib: **isolasi berbasis hardware** untuk kode dan data, serta **attestation** yang memberi bukti tentang environment tersebut.
> >
> > ### Tujuan Keamanan TEE
> >
> > - **Confidentiality**: software host tidak bisa membaca protected memory secara langsung; secret masuk hanya setelah policy menyetujui.
> > - **Integrity**: host tidak bisa diam-diam mengubah protected state; **measurement** mengidentifikasi workload yang diluncurkan; tampering seharusnya membuat eksekusi atau attestation gagal.
> > - **Availability umumnya di luar klaim**: host jahat tetap bisa menunda, menghentikan, atau membuat workload kelaparan resource.
> >
> > ### Model Deployment
> >
> > | Model | Yang dilindungi | Trade-off |
> > |---|---|---|
> > | **Process TEE** (enclave) | proses terpilih; aplikasi dipecah trusted/untrusted | TCB kecil, integrasi berat |
> > | **Confidential VM** | seluruh VM dari host/hypervisor | migrasi mudah, TCB besar |
> > | **Device TEE** | layanan di mobile, IoT, edge, accelerator | interface dan trust spesifik platform |
> >
> > ### Trusted Computing Base
> >
> > ```mermaid
> > flowchart TB
> >     W["Approved workload"] --> R["TEE runtime &amp; firmware"]
> >     R --> P["Processor &amp; hardware root of trust"]
> >     H["Host OS, hypervisor, administrator<br/>(di luar trusted boundary)"] -.-> W
> > ```
> >
> > **TCB** adalah semua komponen yang harus dipercaya agar klaim berlaku. TCB kecil berarti lebih sedikit yang perlu diaudit, tetapi partisi aplikasi menjadi lebih sulit.
> >
> > ### Residual Risk
> >
> > | Di dalam boundary | Melintasi boundary |
> > |---|---|
> > | logika aplikasi rentan | cache dan timing side channel |
> > | dependency tidak aman | rollback dan replay |
> > | TCB berlebihan | denial of service |
> > | secret bocor lewat output | malicious input |
> > | key lifecycle lemah | attestation service terkompromi |
> >
> > TEE **mempersempit** trust boundary, tidak menghapus kebutuhan secure software engineering. Pada **side channel**, komputasi yang bergantung pada secret meninggalkan pola yang bisa diamati (waktu, akses page, shared resource) lalu disimpulkan secara statistik; enkripsi isi memory tidak menyembunyikan pola eksekusi. Mitigasinya: *constant-time code*, partitioning, noise, dan kontrol arsitektur.
> >
> > ### Checklist Keputusan
> >
> > 1. **Siapa pemilik host?** Menentukan apakah isolasi dari privileged host memberi nilai.
> > 2. **Apa yang masuk TCB?** Menentukan cakupan audit dan paparan vulnerability.
> > 3. **Measurement mana yang penting?** Menentukan policy attestation dan update.
> > 4. **Siapa yang memverifikasi evidence?** Menentukan dependensi trust, availability, dan governance.
> > 5. **Bagaimana secret dilepas?** Mencegah TEE yang valid menjadi endpoint ekstraksi key.

> [!cornell] #### Summary
>
> **TEE** memberi confidentiality dan integrity terhadap host lewat **isolasi hardware + attestation**, dalam bentuk process TEE, confidential VM, atau device TEE dengan trade-off ukuran **TCB**. Availability, kebenaran aplikasi, side channel, rollback, dan kebocoran output tetap menjadi **residual risk**.

> [!ad-libitum]- Additional Information
>
> #### Contoh Teknologi
> Process TEE: **Intel SGX**. Confidential VM: **AMD SEV-SNP**, **Intel TDX**, **Arm CCA**. Cloud: AWS Nitro Enclaves, Azure Confidential VM, Google Confidential VM.
>
> #### Proyek Eksplorasi Mandiri
> 1. Bandingkan TCB SGX dengan SEV-SNP: komponen apa yang harus dipercaya pada masing-masing?
> 2. Tulis fungsi perbandingan password yang tidak constant-time, ukur waktunya, lalu perbaiki.
>
> #### Bacaan Lanjutan
> - CCC, *Common Terminology for Confidential Computing*
> - Anderson, *Security Engineering*, bab side channels
