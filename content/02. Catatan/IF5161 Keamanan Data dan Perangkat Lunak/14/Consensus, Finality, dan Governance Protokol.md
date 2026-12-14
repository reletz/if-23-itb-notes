---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5161 Keamanan Data dan Perangkat Lunak]]

> [!cornell] Consensus, Finality, dan Governance Protokol
>
> > ## Questions/Cues
> >
> > - Apa yang dan tidak dijamin consensus?
> > - Apa beda protocol finality dan keputusan aplikasi?
> > - Apa beda public permissionless dan permissioned?
> > - Mengapa client diversity penting?
> > - Apakah code is law?
> >
> > ## Reference Points
> >
> > - IF5161 — W13 DLT and dApp Security I (Pages 9-14)
>
> > ### Consensus adalah Kesepakatan Berscope
> >
> > Consensus membentuk kesepakatan atas urutan transaksi atau state di bawah **asumsi fault** tertentu: validity rules (transisi mana diterima), ordering, fault tolerance (berapa participant jahat ditoleransi), dan fork-choice (history kanonik). **Consensus tidak memvalidasi fakta eksternal atau niat user.** Sepakat atas data bukan bukti data menggambarkan realitas.
> >
> > ### Finality vs Penerimaan Aplikasi
> >
> > - **Probabilistic confirmation**: blok tambahan menurunkan estimasi risiko reorg.
> > - **Protocol-defined finality**: jaminan bersyarat di bawah fault assumption.
> > - Partisi bisa **menghentikan** finalisasi; history final yang saling bertentangan berarti **safety failure**.
> > - Kebijakan konfirmasi aplikasi harus mencerminkan value dan threat; sistem off-chain **tidak boleh menganggap event pending sebagai final**.
> >
> > ```mermaid
> > flowchart LR
> >     T["Transaksi"] --> I["Included"] --> F["Protocol finality"] --> A["Aplikasi memutuskan<br/>evidence cukup"] --> X["Aksi off-chain"]
> > ```
> >
> > ### Public vs Permissioned
> >
> > | Public permissionless | Permissioned |
> > |---|---|
> > | partisipasi terbuka, Sybil resistance ekonomis | organisasi dikenal, keanggotaan diatur |
> > | censorship resistance, economic security | identity, endorsement, policy, governance konsorsium |
> >
> > Keduanya tidak otomatis menjamin desentralisasi, privasi, atau availability. **Permissioned bukan berarti tepercaya; permissionless bukan berarti anonim atau tanpa pemilik.**
> >
> > ### Asumsi Validator dan Ordering
> >
> > Jaminan ledger bergantung pada siapa yang ikut consensus: admission validator, pengaruh (stake, voting power, ordering service), keragaman client dan infrastruktur, konsentrasi geografis/organisasi/cloud. Pada **Hyperledger Fabric**: endorsement mengatestasi eksekusi, ordering menetapkan urutan, peer memvalidasi sebelum commit; **Raft bersifat CFT**, **SmartBFT bersifat BFT**. Hitung **failure domain independen**, bukan jumlah node.
> >
> > ### Client Diversity
> >
> > Banyak implementasi mengurangi ketergantungan pada satu codebase, tetapi spesifikasi dan dependency bersama tetap risiko umum. Client dominan menimbulkan risiko sistemik, client berbeda bisa tidak sepakat di edge case, shared library/compiler/infra bisa mengembalikan **common-mode failure**, dan koordinasi upgrade menentukan kapan fix berlaku.
> >
> > ### Fork, Upgrade, dan Social Consensus
> >
> > Soft/hard fork mengubah kompatibilitas validasi; aktivasi butuh koordinasi maintainer, validator, operator, aplikasi; emergency recovery bisa mengalahkan ekspektasi immutability; minority chain menyimpan history alternatif; user dan pasar memengaruhi legitimasi. "**Code is law**" tidak lengkap karena kode itu sendiri dipilih, diupgrade, dan ditafsirkan secara sosial.

> [!cornell] #### Summary
>
> **Consensus** hanya kesepakatan atas urutan/state di bawah asumsi fault, bukan kebenaran. **Finality** protokol berbeda dari keputusan aplikasi untuk bertindak. Jaminannya bergantung pada independensi validator, keragaman client, dan **governance sosial** atas upgrade.

> [!ad-libitum]- Additional Information
>
> #### CFT vs BFT
> **Crash fault tolerance** (Raft) menoleransi node mati tetapi bukan node berbohong; butuh 2f+1 node. **Byzantine fault tolerance** (PBFT) menoleransi node jahat dengan 3f+1 node.
>
> #### Proyek Eksplorasi Mandiri
> 1. Pelajari fork The DAO (2016) dan jelaskan mengapa ada Ethereum dan Ethereum Classic.
> 2. Tentukan confirmation policy untuk pembayaran Rp10 ribu dan Rp10 miliar.
>
> #### Bacaan Lanjutan
> - ethereum.org, *Proof-of-Stake: Finality* dan *Client Diversity*
> - Hyperledger Fabric, *Transaction Flow*
