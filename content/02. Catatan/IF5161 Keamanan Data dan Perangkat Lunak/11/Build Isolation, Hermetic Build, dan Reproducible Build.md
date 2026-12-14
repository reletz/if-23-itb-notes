---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5161 Keamanan Data dan Perangkat Lunak]]

> [!cornell] Build Isolation, Hermetic Build, dan Reproducible Build
>
> > ## Questions/Cues
> >
> > - Apa tujuan build isolation?
> > - Mengapa container saja belum cukup?
> > - Apa itu hermetic build?
> > - Apa itu reproducible build dan batasnya?
> > - Apa beda hermetic dan reproducible?
> >
> > ## Reference Points
> >
> > - IF5161 — W10 Software Supply-Chain Security (Pages 18-21)
>
> > ### Build Isolation
> >
> > | Tujuan isolasi | Evidence |
> > |---|---|
> > | satu build tidak memengaruhi build lain | identitas worker **ephemeral** |
> > | build step tidak bisa mengendalikan host | konfigurasi sandbox dan privilege |
> > | batasi network, filesystem, device | network dan mount policy |
> > | hancurkan state setelah build | log atau attestation builder independen |
> >
> > **Sebuah container saja tidak membuktikan isolasi build yang kuat.**
> >
> > ### Hermetic Build
> >
> > **Hermetic build** memakai input yang dikontrol eksplisit dan menghindari dependency tak dideklarasikan pada state host atau layanan eksternal:
> >
> > - dependency dan build tool di-pin atau content-addressed;
> > - network dan host access yang tak dideklarasikan ditolak (setiap pengecualian mengurangi klaim hermeticity);
> > - environment variable, locale, waktu, dan host state dikontrol;
> > - simpan build definition dan input; provenance saja tidak menjamin rekonstruksi lengkap.
> >
> > Nilai keamanannya: lebih sedikit input tak terlihat dan **permukaan tampering lebih kecil**. Hermeticity adalah properti tambahan, **bukan** syarat SLSA Build L3.
> >
> > ### Reproducible Build
> >
> > ```mermaid
> > flowchart LR
> >     S["Source, environment,<br/>instruksi sama"] --> A["Builder A"] --> D["Digest D"]
> >     S --> B["Builder B"] --> D
> > ```
> >
> > Pihak independen menghasilkan artifact **bit-for-bit identik**. Perbedaan menandakan input tak dideklarasikan, nondeterminism, atau kompromi. Namun reproducibility **tidak menunjukkan builder mana yang jujur**, dan dua build bisa sama-sama mereproduksi input jahat yang dideklarasikan.
> >
> > ### Dua Klaim Berbeda
> >
> > | Aspek | Hermetic | Reproducible |
> > |---|---|---|
> > | Pertanyaan utama | semua input dideklarasikan dan dikontrol? | input setara menghasilkan output identik? |
> > | Nilai utama | membatasi pengaruh saat build | memungkinkan perbandingan independen |
> > | Sinyal gagal | akses tak dideklarasikan / ambient state | digest output berbeda |
> > | Tidak membuktikan | source dan dependency jinak | builder atau input tepercaya |
> > | Gabungan | input terkontrol | konfirmasi independen output |
> >
> > Keduanya **bukan sinonim**.

> [!cornell] #### Summary
>
> **Build isolation** mencegah build saling memengaruhi dan menguasai host; container saja tidak cukup. **Hermetic build** mengendalikan input, **reproducible build** memastikan output identik antar builder. Keduanya saling melengkapi tetapi tidak membuktikan bahwa source atau dependency tidak jahat.

> [!ad-libitum]- Additional Information
>
> #### Sumber Nondeterminism
> Timestamp di binary, urutan file, path absolut, dan seed acak. Variabel `SOURCE_DATE_EPOCH` menstabilkan timestamp; **diffoscope** menunjukkan di mana dua artifact berbeda.
>
> #### Proyek Eksplorasi Mandiri
> 1. Build image yang sama dua kali, bandingkan digest, lalu cari penyebab perbedaannya.
> 2. Coba hermetic build dengan **Bazel** atau **Nix**.
>
> #### Bacaan Lanjutan
> - reproducible-builds.org
> - Ken Thompson, *Reflections on Trusting Trust*
