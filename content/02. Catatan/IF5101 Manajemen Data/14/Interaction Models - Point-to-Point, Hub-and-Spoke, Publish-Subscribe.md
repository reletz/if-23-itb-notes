---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5101 Manajemen Data]]

> [!cornell] Interaction Models - Point-to-Point, Hub-and-Spoke, Publish-Subscribe
>
> > ## Questions/Cues
> >
> > - Apa itu **interaction model**?
> > - Kapan **point-to-point** masuk akal dan kapan bermasalah?
> > - Apa manfaat dan biaya **hub-and-spoke**?
> > - Bagaimana **publish-subscribe** bekerja?
> >
> > ## Reference Points
> >
> > - IF5101 — Data Integration and Interoperability (Pages 31-34)
> > - DAMA-DMBOK 2nd Edition, 2017, Chapter 8
>
> > ### Interaction Model
> >
> > Cara **menghubungkan sistem** untuk memindahkan data: point-to-point, hub-and-spoke, dan publish-and-subscribe.
> >
> > ### Point-to-Point
> >
> > Sistem saling mengirim data **langsung**. Masuk akal untuk **sedikit sistem**, tetapi cepat tidak efisien dan berisiko saat banyak sistem butuh data sama dari sumber sama:
> >
> > - **Dampak pemrosesan**: beban menyuplai data dapat mengganggu sumber operasional.
> > - **Pengelolaan antarmuka**: jumlah antarmuka mendekati **kuadrat jumlah sistem (s²)**; beban mengelolanya bisa melebihi beban mendukung sistemnya.
> > - **Inkonsistensi**: sistem butuh versi atau format berbeda, dan banyak antarmuka membuat data hilir tidak konsisten.
> >
> > ### Hub-and-Spoke
> >
> > Data bersama dikonsolidasi (fisik atau virtual) di **data hub** pusat. Hub memberi **pandangan konsisten** dengan dampak kinerja terbatas pada sumber, serta meminimalkan jumlah sistem dan ekstraksi yang mengakses sumber. Kekurangannya, latency sebagian model hub tidak dapat diterima atau kinerjanya kurang, dan **hub menambah overhead**.
> >
> > ```mermaid
> > flowchart LR
> >     subgraph P2P["Point-to-point"]
> >         a((A)) --- b((B))
> >         a --- c((C))
> >         a --- d((D))
> >         b --- c
> >         b --- d
> >         c --- d
> >     end
> >     subgraph HS["Hub-and-spoke"]
> >         e((A)) --- h["HUB"]
> >         f((B)) --- h
> >         g((C)) --- h
> >         i((D)) --- h
> >     end
> > ```
> >
> > ### Publish-and-Subscribe
> >
> > Sistem penyedia **mendorong** data (publish) dan sistem lain **mengambilnya** (subscribe). Penyedia terdaftar dalam **katalog data services**, konsumen berlangganan layanan tersebut, dan saat data diterbitkan, data **otomatis dikirim** ke subscriber.
> >
> > ```mermaid
> > flowchart LR
> >     P["Publisher"] --> T["Topic"]
> >     T --> S1["Subscriber 1"]
> >     T --> S2["Subscriber 2"]
> >     T --> S3["Subscriber 3"]
> > ```
> >
> > | Model | Cocok | Kelemahan |
> > | --- | --- | --- |
> > | Point-to-point | Sedikit sistem | Antarmuka tumbuh kuadratik |
> > | Hub-and-spoke | Data dipakai bersama banyak sistem | Overhead dan latency hub |
> > | Publish-subscribe | Banyak konsumen atas data yang sama | Perlu katalog dan broker |

> [!cornell] #### Summary
>
> **Point-to-point** sederhana untuk sedikit sistem tetapi antarmukanya tumbuh sekitar **s²**. **Hub-and-spoke** memusatkan data bersama agar konsisten dengan biaya overhead. **Publish-and-subscribe** mengirim data otomatis kepada konsumen yang berlangganan.

> [!ad-libitum]- Additional Information
>
> #### Hitungan Antarmuka
>
> Point-to-point penuh dua arah butuh `s(s−1)/2` koneksi (10 sistem = 45), sedangkan hub hanya `s` (10).
>
> #### Broker Modern
>
> **Apache Kafka** menyimpan log pesan sehingga subscriber dapat membaca ulang; **RabbitMQ** unggul untuk routing antrean.
>
> #### Proyek Eksplorasi Mandiri
>
> 1. Buat publisher dan dua subscriber dengan Redis Pub/Sub, lalu amati apa yang hilang saat subscriber mati.
>
> #### Bacaan Lanjutan
>
> - Hohpe & Woolf. *Enterprise Integration Patterns*.
