---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5161 Keamanan Data dan Perangkat Lunak]]

> [!cornell] Trust Boundary Off-chain pada Ekosistem dApp
>
> > ## Questions/Cues
> >
> > - Apa yang diletakkan on-chain dan off-chain?
> > - Bagaimana RPC, frontend, oracle menjadi titik trust?
> > - Apa risiko relayer, indexer, dan storage terdesentralisasi?
> > - Apa yang diasumsikan bridge?
> > - Apa konsekuensi immutability bagi privasi?
> >
> > ## Reference Points
> >
> > - IF5161 — W13 DLT and dApp Security I (Pages 27-36)
>
> > ### dApp Itu Hybrid
> >
> > Jalur kritis dApp melintasi ledger: frontend dan wallet, RPC, eksekusi contract dan event, oracle/relayer, indexer, storage, proses bisnis off-chain, governance. **Ledger hanya mengamankan state dan transisi yang benar-benar masuk consensus boundary-nya.**
> >
> > ### Penempatan On-chain vs Off-chain
> >
> > On-chain: direplikasi dan divalidasi consensus, durable dan bisa diamati luas. Off-chain: lebih murah, privat, mudah diubah, tetapi butuh kontrol integrity, availability, sinkronisasi. **Commitment** (hash) mengikat data off-chain tanpa mempublikasikan isi. Letakkan **minimum security-critical** on-chain dan definisikan cara klaim off-chain diverifikasi.
> >
> > ### Titik Trust
> >
> > | Komponen | Risiko utama | Kontrol |
> > |---|---|---|
> > | **RPC/node** | censor, delay, state palsu, log menautkan IP-address | verifikasi client, multi-provider, node sendiri |
> > | **Frontend &amp; naming** | DNS/hosting/CDN kompromi, permission persisten | content hash, signature, tampilan transaksi independen |
> > | **Oracle** | sumber tak autentik, data basi, manipulasi | agregasi, node independen, freshness, circuit breaker |
> > | **Relayer/keeper** | ketersediaan, insentif ordering | delegasi berscope, fallback actor |
> > | **Indexer** | reorg, blok terlewat, DB korup, filtering | rekonsiliasi dan rebuild dari canonical state |
> > | **Storage (IPFS)** | availability, metadata, naming mutable | pinning, replikasi, enkripsi dan key distribution |
> >
> > Catatan: contract immutable **tidak melindungi interface mutable** yang meminta user memanggilnya. Ledger boleh benar sementara **tampilan yang dilihat user salah**. IPFS **CID bukan sekadar checksum file**, dan verifikasi hash menjamin integritas, bukan kebenaran atau availability.
> >
> > **ERC-2771**: trusted forwarder memverifikasi signature/nonce, recipient mempercayai forwarder yang disetujui dan tetap menegakkan permission bisnis. Perantara harus bisa mengeksekusi aksi yang dimaksud, **tidak bisa mengarang aksi baru**.
> >
> > ### Bridge
> >
> > ```mermaid
> > flowchart LR
> >     A["Source chain<br/>event final"] --> P["Proof / attestation<br/>&amp; relayer"] --> B["Destination chain<br/>verifikasi &amp; aksi"]
> > ```
> >
> > Asumsinya: finality sumber, proof/attestation validator, ketersediaan relayer dan watcher, custody key/threshold, logika verifikasi tujuan, replay/ordering/rate limit/emergency, governance dua domain. Keamanan lintas domain **dibatasi jalur verifikasi dan governance yang lebih lemah**.
> >
> > ### Immutability dan Privasi
> >
> > Plaintext dan metadata bisa direplikasi luas; enkripsi tak menjawab kompromi key di masa depan; data pribadi bisa muncul di payload/event; hash bisa tetap terkait record identifiable; koreksi berupa record pengganti append-only; hapus key/off-chain mengubah tetapi **tidak menghapus** evidence ledger. **Rancang data lifecycle sebelum publikasi.**

> [!cornell] #### Summary
>
> Sebagian besar risiko dApp ada di **luar contract**: RPC, frontend, oracle, relayer, indexer, storage, bridge. Tiap komponen punya asumsi dan kontrolnya sendiri, dan data yang masuk on-chain bersifat permanen sehingga **data lifecycle dan privasi** harus dirancang di awal.

> [!ad-libitum]- Additional Information
>
> #### Light Client
> **Light client** memverifikasi header dan Merkle proof sendiri sehingga tidak perlu percaya penuh pada RPC, contohnya Helios.
>
> #### Proyek Eksplorasi Mandiri
> 1. Buat script yang membandingkan jawaban dua RPC provider pada blok yang sama.
> 2. Bangun indexer kecil lalu uji perilakunya saat reorg di devnet.
>
> #### Bacaan Lanjutan
> - ethereum.org, *Oracles*, *Bridges*, *Nodes and Clients*
> - IPFS Docs, *Content Identifiers*
