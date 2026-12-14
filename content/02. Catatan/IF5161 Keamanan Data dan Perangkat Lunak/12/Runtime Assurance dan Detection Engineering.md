---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5161 Keamanan Data dan Perangkat Lunak]]

> [!cornell] Runtime Assurance dan Detection Engineering
>
> > ## Questions/Cues
> >
> > - Apa beda kontrol preventif dan runtime assurance?
> > - Perilaku apa yang perlu dimodelkan?
> > - Telemetry seperti apa yang layak jadi evidence?
> > - Bagaimana menyusun detection yang berguna?
> > - Contoh serangan runtime apa yang dipantau?
> >
> > ## Reference Points
> >
> > - IF5161 — W11 Deployment and Runtime Security (Pages 32-36)
>
> > ### Runtime Assurance
> >
> > Kontrol preventif menetapkan **state awal**; runtime assurance menilai **perilaku berkelanjutan**.
> >
> > ```mermaid
> > flowchart LR
> >     E["Definisikan perilaku<br/>yang diharapkan"] --> C["Kumpulkan sinyal tepercaya"] --> D["Deteksi deviasi bermakna"] --> K["Contain dengan otoritas terbatas"] --> R["Simpan evidence &amp; recover"]
> > ```
> >
> > Deteksi runtime **melengkapi, bukan memperbaiki** admission yang lemah.
> >
> > ### Expected Behavior sebagai Claim
> >
> > Deteksi butuh model apa yang boleh dan diharapkan dilakukan workload: proses dan executable path, perubahan file/konfigurasi, network peer dan protokol, syscall dan penggunaan privilege, pola akses data/transaksi. **Anomali tidak otomatis jahat**; konteks menentukan.
> >
> > ### Telemetry dan Kualitas Evidence
> >
> > Telemetry harus cukup **lengkap, beratribusi, tepat waktu, dan terlindungi**.
> >
> > | Sumber | Menjelaskan |
> > |---|---|
> > | Control-plane audit | perubahan konfigurasi |
> > | Workload log | keputusan aplikasi |
> > | Network flow | komunikasi |
> > | Runtime sensor | proses, file, syscall |
> > | Identity dan policy log | authorization |
> >
> > Workload terkompromi **tidak boleh menjadi satu-satunya penjaga evidence-nya sendiri**.
> >
> > ### Detection Engineering
> >
> > 1. **Threat hypothesis**: kapabilitas apa yang dipakai attacker?
> > 2. **Signal**: event atau urutan apa yang mengungkapnya?
> > 3. **Context**: identity, workload, deployment mana yang dikorelasikan?
> > 4. **Threshold**: seimbangkan false positive dan serangan terlewat.
> > 5. **Response**: apa yang aman diotomasi?
> >
> > Detection tanpa **owner dan response path** hanyalah pembangkit alert.
> >
> > ### Contoh Serangan Runtime
> >
> > Shell atau package manager tak terduga; akses service account token atau **cloud metadata**; tulis ke mount sensitif atau executable path; koneksi ke tujuan eksternal tak disetujui; percobaan privilege escalation, masuk namespace, atau **container escape**. Event yang sama bisa berbeda severity pada baseline workload yang berbeda.

> [!cornell] #### Summary
>
> Runtime assurance memantau apakah perilaku workload sesuai **expected behavior** lewat telemetry yang lengkap, beratribusi, dan terlindungi. **Detection engineering** menghubungkan hipotesis ancaman, sinyal, konteks, threshold, dan response yang punya pemilik.

> [!ad-libitum]- Additional Information
>
> #### Tool Runtime
> **Falco** dan **Tetragon** memakai eBPF untuk mengamati syscall. Contoh rule Falco: *Terminal shell in container*.
>
> #### Proyek Eksplorasi Mandiri
> 1. Pasang Falco, buka shell di pod, dan baca alert-nya.
> 2. Tulis satu detection lengkap: hipotesis, signal, context, threshold, response, owner.
>
> #### Bacaan Lanjutan
> - MITRE ATT&CK for Containers
> - NIST SP 800-92, *Guide to Computer Security Log Management*
