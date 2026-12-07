---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5101 Manajemen Data]]

> [!cornell] Konsep Arsitektur Integrasi - Coupling, EAI, ESB, SOA, CEP, dan Virtualisasi
>
> > ## Questions/Cues
> >
> > - Apa beda **tight** dan **loose coupling**?
> > - Apa itu **orchestration** dan **process control**?
> > - Apa beda **EAI, ESB, SOA**?
> > - Apa itu **CEP** dan tantangannya?
> > - Apa itu **federation, virtualization, DaaS, iPaaS**?
> >
> > ## Reference Points
> >
> > - IF5101 — Data Integration and Interoperability (Pages 35-45)
> > - DAMA-DMBOK 2nd Edition, 2017, Chapter 8
>
> > ### Application Coupling
> >
> > **Coupling** adalah derajat keterikatan dua sistem.
> >
> > - **Tight coupling**: biasanya antarmuka **sinkron**, satu menunggu respons lainnya. Lebih berisiko: bila satu mati, keduanya efektif mati, dan business continuity plan-nya harus sama.
> > - **Loose coupling**: data diteruskan tanpa menunggu respons; satu sistem boleh tidak tersedia tanpa menjatuhkan yang lain, misalnya **SOA dengan ESB**.
> >
> > ### Orchestration dan Process Control
> >
> > **Orchestration** adalah pengorganisasian dan eksekusi banyak proses; urutannya harus dikelola demi konsistensi dan kontinuitas. **Process control** memastikan pengiriman, ekstraksi, dan load akurat serta lengkap: log aktivitas database, log batch job, alert, exception log, diagram dependensi job beserta opsi perbaikan, dan informasi jam job (waktu dependensi, durasi, computing window).
> >
> > ### EAI, ESB, SOA
> >
> > - **Enterprise Application Integration (EAI)**: modul berinteraksi **hanya lewat API** yang terdefinisi. Data store diperbarui oleh modul pemiliknya; perangkat lunak lain tidak boleh masuk langsung ke datanya.
> > - **Enterprise Service Bus (ESB)**: sistem **perantara** yang meneruskan pesan antar sistem; aplikasi terenkapsulasi dari proses lain di bus.
> > - **Service-Oriented Architecture (SOA)**: layanan data disediakan lewat **service call** terdefinisi sehingga sistem dapat diganti tanpa banyak mengubah sistem lain. Layanan **tidak mengenal pemanggilnya** dan implementasinya **black box**. Dapat memakai web services, messaging, atau REST API; data service tercatat dalam **katalog layanan**.
> >
> > ```mermaid
> > flowchart TD
> >     A1["Application 1"] <--> E["Enterprise Service Bus"]
> >     A2["Application 2"] <--> E
> >     O["Process orchestration manager"] --> E
> >     E <--> S1["Service 1"]
> >     E <--> S2["Service n"]
> > ```
> >
> > ### Complex Event Processing
> >
> > **Event processing** melacak dan menganalisis aliran informasi tentang kejadian untuk menarik kesimpulan. **CEP** menggabungkan banyak sumber untuk mengenali event bermakna (peluang atau ancaman), memprediksi perilaku, dan memicu respons real-time. Contoh sumber: sales lead, klik web, order, panggilan layanan pelanggan, berita, media sosial, bursa saham, lalu lintas, cuaca.
> >
> > Tantangannya: laju event sering membuat pengambilan data tambahan untuk menafsirkannya tidak praktis, dan perlu lingkungan yang mampu mengintegrasikan data beragam dalam jumlah besar.
> >
> > ### Federation, Virtualization, DaaS, iPaaS
> >
> > | Konsep | Inti |
> > | --- | --- |
> > | **Data federation** | Akses ke gabungan data store apa pun strukturnya, tanpa integrasi fisik |
> > | **Data virtualization** | Database terdistribusi dan heterogen dilihat sebagai **satu database** |
> > | **Data-as-a-Service** | Data berlisensi dari vendor disediakan **on demand** (misal harga saham bursa); juga layanan data internal |
> > | **Cloud-based integration (iPaaS)** | Integrasi sebagai layanan cloud untuk data, proses, SOA, dan aplikasi; lahir dari kebutuhan mengintegrasikan data SaaS di luar data center, berjalan di data center vendor |

> [!cornell] #### Summary
>
> **Loose coupling** lebih tahan gagal daripada **tight coupling**. Arsitektur integrasi mencakup **orchestration** dan process control, **EAI** (lewat API), **ESB** (bus perantara), **SOA** (layanan independen), **CEP** (respons atas event), serta **federation/virtualization, DaaS, dan iPaaS**.

> [!ad-libitum]- Additional Information
>
> #### Dari ESB ke Microservices
>
> Kritik terhadap ESB adalah logika bisnis menumpuk di bus. Microservices memilih *smart endpoints, dumb pipes* dengan broker ringan dan API gateway.
>
> #### Alat Terkait
>
> Orkestrasi: **Airflow, Dagster**. CEP/stream: **Flink CEP, Kafka Streams**. iPaaS: **MuleSoft, Boomi**.
>
> #### Proyek Eksplorasi Mandiri
>
> 1. Rancang aturan CEP untuk mendeteksi transaksi kartu dari dua kota berjauhan dalam 10 menit.
>
> #### Bacaan Lanjutan
>
> - Newman, S. *Building Microservices*.
> - Kaitan: [[Tipe Arsitektur Database - Centralized, Distributed, dan Cloud]].
