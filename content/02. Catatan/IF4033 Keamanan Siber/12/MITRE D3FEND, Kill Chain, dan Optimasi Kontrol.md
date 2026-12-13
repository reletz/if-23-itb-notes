---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4033 Keamanan Siber]]

> [!cornell] MITRE D3FEND, Kill Chain, dan Optimasi Kontrol
>
> > ## Questions/Cues
> >
> > - Celah apa pada ATT&CK yang diisi D3FEND?
> > - Apa saja taktik D3FEND dan pertanyaan yang dijawab?
> > - Apa beda Cyber Kill Chain dan ATT&CK?
> > - Apa fungsi attack ID dan attack tree?
> > - Bagaimana memilih minimum control set dalam budget?
> >
> > ## Reference Points
> >
> > - IF4033 — Rangkuman Cyber Security (Pages 12-13)
>
> > ### MITRE D3FEND
> >
> > ATT&CK memberi tahu serangannya, **bukan perbaikannya**. Tim bisa mengatalogkan teknik tetapi bingung menjawab "jadi kita membangun apa?", sementara produk vendor dipasarkan berdasarkan fitur, bukan teknik yang dilawan. **D3FEND** (*defender playbook*) memberi kosakata pertahanan yang simetris dengan ATT&CK.
> >
> > | Tactic | Pertanyaan |
> > |---|---|
> > | **Model** | Apakah kita tahu apa yang kita punya dan bagaimana terhubung? |
> > | **Harden** | Bisakah eksploitasi dibuat lebih sulit? |
> > | **Detect** | Bisakah perilakunya terlihat? |
> > | **Isolate** | Bisakah blast radius dibatasi? |
> > | **Deceive** | Bisakah adversary dijebak atau disesatkan? |
> > | **Evict** | Bisakah adversary diusir sampai bersih? |
> > | **Restore** | Bisakah pulih setelah insiden? (ditekankan dosen: "selemah-lemahnya iman") |
> >
> > | Teknik D3FEND | ID | Tactic | Melawan |
> > |---|---|---|---|
> > | Multi-factor Authentication | D3-MFA | Harden | Kredensial dicuri (T1078, T1110) |
> > | Application Configuration Hardening | D3-ACH | Harden | App terekspos/salah konfigurasi (T1190) |
> > | Inbound Traffic Filtering | D3-ITF | Isolate | Request masuk yang tidak diinginkan |
> > | Network Traffic Filtering | D3-NTF | Isolate | Lateral movement, C2 |
> > | Process Spawn Analysis | D3-PSA | Detect | Child process mencurigakan (LotL) |
> >
> > ID dan nama **berversi**, jadi selalu cek di d3fend.mitre.org sebelum dipakai di laporan. Setiap taktik ada biayanya, sehingga dipilih lewat **cost-benefit analysis**.
> >
> > ### Cyber Kill Chain (Lockheed Martin)
> >
> > ```mermaid
> > flowchart LR
> >     R["1 Reconnaissance"] --> W["2 Weaponization"] --> D["3 Delivery"] --> E["4 Exploitation"]
> >     E --> I["5 Installation"] --> C["6 Command and Control"] --> A["7 Actions on Objectives"]
> > ```
> >
> > - *Weaponization*: menyiapkan senjata, misalnya membuat trojan.
> > - *Delivery*: cara mengantar, misalnya attachment, installer keygen, form berhadiah.
> >
> > Chain **sukses** jika sampai *action on objectives*. Memasang malware belum menimbulkan kerugian; kerugian muncul saat data dicuri, diubah, dihapus, atau layanan mati. Tetap usahakan **memutus sebelum installation**, karena malware bisa menjadi worm/virus dan menyebar.
> >
> > | | Cyber Kill Chain | MITRE ATT&CK |
> > |---|---|---|
> > | Granularitas | 7 tahap kasar | 15 taktik dan ratusan teknik |
> > | Fokus | Urutan serangan, titik memutus chain | Katalog perilaku nyata per grup/malware |
> > | Dipakai untuk | Mencari *defender opportunity* per tahap | Mapping teknik ke kontrol (D3FEND, ISO) |
> >
> > ### Attack ID, Attack Tree, dan Optimasi Kontrol
> >
> > Menentukan **attack ID** adalah cara, bukan tujuan. Tujuannya mengetahui **jalur serangan** supaya tahu kontrol apa yang perlu dibeli. Satu ancaman (tampering data customer) bisa lewat spoofing via gateway atau lewat injection: **attack ID berbeda, obat berbeda**. Model di baliknya adalah **attack tree / attack graph**.
> >
> > - Attack ID **bukan ranking**. Ranking memakai likelihood × severity, dan satu ancaman bisa mengenai beberapa aset.
> > - 20 ancaman tidak berarti 20 kontrol. Cari **minimum control set**: biaya ≤ budget dengan dampak residual minimal. Satu kontrol bisa memutus beberapa ancaman.
> >
> > ```mermaid
> > flowchart TB
> >     A["Semua hasil STRIDE, misal 25 ancaman"] --> B["Ambil 5 terpenting"]
> >     B --> C["Turunkan sampai kontrol, kira-kira 10-15"]
> >     C --> D{"Muat di budget?"}
> >     D -- "Tidak" --> C
> >     D -- "Ya" --> E["Naik lagi: ancaman lain mana yang ikut termitigasi?"]
> > ```
> >
> > Cara **teoretis**: semua 25 ancaman diturunkan menjadi attack path, lalu kontrol, lalu dioptimasi. Ini bisa meledak (25 menjadi 125 kombinasi). Cara **taktis** di atas yang diminta di tugas, tetapi cara teoretisnya tetap harus dipahami.

> [!cornell] #### Summary
>
> **D3FEND** memetakan pertahanan (Model, Harden, Detect, Isolate, Deceive, Evict, Restore) sebagai pasangan ATT&CK. **Cyber Kill Chain** memberi urutan tujuh tahap untuk mencari titik pemutusan, sedangkan ATT&CK memberi katalog teknik rinci. **Attack ID** menunjukkan jalur serangan, dan kontrol dipilih sebagai **minimum control set** yang muat di budget dengan residual risk minimal.

> [!ad-libitum]- Additional Information
>
> #### Catatan Terkait
> [[Cyber Kill Chain]], [[Attack Tree]], [[Cyber Kill Chain, MITRE ATT-CK, dan Kasus Capital One]].
>
> #### Optimasi sebagai Masalah Knapsack
> Jika tiap kontrol punya biaya dan himpunan risiko yang dikurangi, memilih kontrol adalah varian **set cover / knapsack**. Heuristik greedy (pengurangan risiko per rupiah terbesar dulu) sering cukup baik.
>
> #### Proyek Eksplorasi Mandiri
> 1. Buat tabel kontrol × ancaman di spreadsheet, lalu cari kombinasi termurah yang menutup lima risiko teratas.
>
> #### Bacaan Lanjutan
> - d3fend.mitre.org
> - Lockheed Martin, *Intelligence-Driven Computer Network Defense*.
