---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5161 Keamanan Data dan Perangkat Lunak]]

> [!cornell] Oracle, DeFi Composability, Flash Loan, dan MEV
>
> > ## Questions/Cues
> >
> > - Mengapa oracle disebut decision authority?
> > - Bagaimana spot price dimanipulasi?
> > - Apakah flash loan akar masalah?
> > - Apa invariant lending, AMM, dan liquidation?
> > - Apa itu composability dan MEV?
> >
> > ## Reference Points
> >
> > - IF5161 — W14 DLT and dApp Security II (Pages 19-27)
>
> > ### Oracle sebagai Decision Authority
> >
> > Protokol yang bertindak atas data eksternal **mendelegasikan sebagian security policy** ke penyedia data. Harga bertanda tangan **belum tentu layak pakai**: cek **freshness** (timestamp), batas **deviasi**, sumber independen, dan tentukan **fail-safe** (pause, tolak, atau fallback) bila data basi atau menyimpang.
> >
> > ### Spot Price Manipulation dan Flash Loan
> >
> > ```mermaid
> > flowchart LR
> >     F["Flash loan"] --> S["Swap besar di DEX<br/>harga spot bergeser"]
> >     S --> L["Protokol membaca harga palsu<br/>pinjam berlebih"]
> >     L --> R["Swap balik &amp; bayar flash loan"]
> > ```
> >
> > Protokol bisa membaca harga on-chain **yang nyata** tetapi sementara digeser attacker. Gunakan **TWAP** atau oracle agregat. **Flash loan adalah penguat, bukan akar masalah**: likuiditas sementara atomik memperbesar kapabilitas tanpa modal; akarnya adalah asumsi harga atau accounting yang lemah.
> >
> > ### Invariant DeFi
> >
> > | Mekanisme | Inti |
> > |---|---|
> > | **Lending** | masalah accounting dan market risk sebagai state transition: collateral × factor ≥ debt |
> > | **AMM** | harga mengikuti relasi cadangan (mis. x·y=k) dan kebijakan fee |
> > | **Liquidation** | menjaga solvency dengan menutup posisi tak sehat sebelum rugi membesar; insentif harus cukup dan tak bisa disalahgunakan |
> >
> > ### Composability dan Transitive Trust
> >
> > Protokol mewarisi asumsi setiap protokol dan token yang dipanggilnya ("money legos"). Kegagalan hulu merambat ke hilir, sehingga daftar dependensi dan asumsinya bagian dari threat model.
> >
> > ### Transaction Ordering dan MEV
> >
> > Transaksi pending publik **mengungkap niat sebelum urutan final**. **MEV** (maximal extractable value) memungkinkan front-running, back-running, dan **sandwich**. Mitigasi: batas slippage dan deadline, commit-reveal, batch auction, private relay (dengan asumsi trust baru).

> [!cornell] #### Summary
>
> **Oracle** ikut memutuskan keamanan sehingga butuh freshness, deviation, dan fail-safe. **Flash loan** hanya memperkuat manipulasi harga spot atau accounting lemah. DeFi bergantung pada **invariant** lending, AMM, dan liquidation, mewarisi **transitive trust**, dan rentan **MEV**.

> [!ad-libitum]- Additional Information
>
> #### TWAP
> *Time-weighted average price* merata-ratakan harga dalam suatu jendela sehingga manipulasi satu blok menjadi mahal, tetapi lebih lambat bereaksi terhadap pergerakan nyata.
>
> #### Proyek Eksplorasi Mandiri
> 1. Fork mainnet dengan Foundry dan demonstrasikan manipulasi harga pool kecil.
> 2. Hitung dampak sandwich pada swap dengan slippage 5% vs 0,5%.
>
> #### Bacaan Lanjutan
> - Daian et al., *Flash Boys 2.0*
> - Dokumentasi Chainlink dan Uniswap TWAP
