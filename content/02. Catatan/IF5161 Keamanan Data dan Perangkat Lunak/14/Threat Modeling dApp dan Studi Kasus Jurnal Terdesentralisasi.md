---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5161 Keamanan Data dan Perangkat Lunak]]

> [!cornell] Threat Modeling dApp dan Studi Kasus Jurnal Terdesentralisasi
>
> > ## Questions/Cues
> >
> > - Komponen apa yang harus masuk DFD dApp?
> > - Pertanyaan apa untuk tiap trust boundary?
> > - Claim apa pada dApp jurnal?
> > - Bagaimana menguji klaim arsitektur?
> > - Apa yang dibawa ke Week 14?
> >
> > ## Reference Points
> >
> > - IF5161 — W13 DLT and dApp Security I (Pages 37-44)
>
> > ### DFD dApp
> >
> > Ikuti **pengiriman transaksi dan informasi yang kembali** ke user: user dan wallet, frontend dan naming/hosting, RPC/node, contract dan ledger state, oracle/relayer/bridge/automation, indexer dan storage, serta administrator, governance, recovery actor. Gambar aliran **authority dan evidence**, bukan hanya koneksi jaringan.
> >
> > ### Checklist Trust Boundary
> >
> > | Aspek | Pertanyaan |
> > |---|---|
> > | identity | key, role, organisasi, atau contract mana yang bertindak? |
> > | content | message, state, kode persis apa yang diandalkan? |
> > | freshness/ordering | bisakah data valid di-replay atau ditunda? |
> > | policy | siapa menentukan aturan penerimaan dan threshold? |
> > | evidence | siapa penghasilnya dan bisakah ia juga memalsukan event? |
> > | recovery | siapa bisa pause, upgrade, reverse, atau kompensasi? |
> >
> > Boundary bermakna bila melewatinya **mengubah apa yang harus dipercaya**.
> >
> > ### Kasus: dApp Jurnal
> >
> > Author dan reviewer memakai wallet atau privacy-preserving credential; manuskrip off-chain dengan integrity commitment; contract mengoordinasi transisi dan reward; oracle/relayer mengimpor DOI/hasil cek; indexer menyajikan workflow; governance mengendalikan upgrade, dispute, pause, key recovery. Sistem hanya sedesentralisasi **otoritas yang dibutuhkan untuk hasil kritisnya**.
> >
> > Target assurance (belum terbukti oleh arsitektur):
> >
> > - tak ada editor tunggal yang bisa diam-diam menulis ulang history final;
> > - eligibility reviewer diverifikasi tanpa pengungkapan berlebih;
> > - byte manuskrip cocok dengan commitment;
> > - hasil cek eksternal dari sumber berwenang dan segar;
> > - upgrade dan emergency butuh approval threshold akuntabel;
> > - user bisa mendeteksi indexed view yang tidak lengkap/inkonsisten.
> >
> > Claim hanya berguna bila **asumsi dan counter-evidence**-nya dinyatakan.
> >
> > ### Latihan dan Debrief
> >
> > Untuk satu aksi berdampak tinggi: aset dan outcome bisnis, signer/delegated actor/relying party, minimal empat trust boundary, satu claim, satu **attack chain tanpa membobol kriptografi**, kontrol dan evidence, residual risk dan recovery owner.
> >
> > Enam pertanyaan uji: **scope** (seluruh jalur user ke outcome), **assumption** (validator, key, oracle, RPC, governance), **capability** (bisakah outcome dicapai tanpa merusak signature/consensus), **control** (apakah menghilangkan kapabilitas), **evidence** (bisa diverifikasi independen), **recovery** (siapa bertindak bila asumsi gagal). Bila otoritas recovery tak terdefinisi, arsitektur belum lengkap.
> >
> > ### Takeaways
> >
> > Consensus adalah kesepakatan berscope, bukan kebenaran; finality dan desentralisasi bergantung asumsi; signature bukan intent; wallet dan layanan off-chain tetap trust boundary kritis; penempatan on-chain punya trade-off privasi, lifecycle, recovery; assurance end-to-end melampaui contract.

> [!cornell] #### Summary
>
> Threat model dApp menelusuri **authority dan evidence** dari user sampai outcome. Setiap boundary diuji dari identity, content, freshness, policy, evidence, dan recovery. Serangan terkuat sering memanfaatkan **boundary yang dipercaya**, bukan primitif ledger.

> [!ad-libitum]- Additional Information
>
> #### Latihan Attack Chain
> Pada dApp jurnal: akun relayer dicuri → relayer mengirim hasil plagiarism check palsu yang sah formatnya → contract merilis reward. Kontrol: multi-source attestation dan challenge period.
>
> #### Proyek Eksplorasi Mandiri
> 1. Gambar DFD lengkap dApp jurnal dengan trust boundary.
> 2. Uji arsitektur temanmu dengan enam pertanyaan debrief.
>
> #### Bacaan Lanjutan
> - NISTIR 8202 dan 8301
> - OWASP Threat Modeling Cheat Sheet
