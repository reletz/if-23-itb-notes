---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4054 Pengoperasian Sistem Perangkat Lunak]]

> [!cornell] Troubleshooting and Blameless Post-Mortems
>
> > ## Questions/Cues
> >
> > - Bagaimana troubleshooting yang sistematis dilakukan?
> > - Apa beda root cause dan contributing factor?
> > - Mengapa post-mortem harus blameless?
> > - Apa ciri action item yang benar-benar selesai?
> >
> > ## Reference Points
> >
> > - IF4054 Incident Response & Chaos (Slides 22-35)

> > ### Hypothesis Loop
> >
> > ```mermaid
> > flowchart LR
> >     O["Observe"] --> H["Hypothesize"] --> T["Test"] --> E["Eliminate / confirm"]
> >     E --> O
> > ```
> >
> > Dashboard SLO menunjuk **lapisan yang rusak**: SLI mana yang bergerak lebih dulu, lalu bandingkan dengan **perubahan terakhir** (deploy, config, data). Freshness basi sementara latensi normal berarti cari ke **upstream**.
> >
> > ```bash
> > # Apakah consumer hidup, dan seberapa tertinggal?
> > docker exec kafka /opt/kafka/bin/kafka-consumer-groups.sh \
> >   --bootstrap-server localhost:9092 --describe --group sensor-consumer
> > # Apakah objek baru masuk ke MinIO?
> > mc ls --recursive local/raw/sensor-readings/ | tail -3
> > ```
> >
> > ### Cari Kondisi, Bukan Pelaku
> >
> > **Root cause** adalah hal yang jika tidak ada akan mencegah terulangnya kejadian. **Contributing factor** menjelaskan mengapa itu mungkin terjadi atau sulit terlihat. "**Human error**" adalah gejala, bukan penyebab: tanyakan mengapa sistem mengizinkannya.
> >
> > **Five whys** untuk feed basi:
> >
> > 1. Feed basi karena consumer crash pada record buruk.
> > 2. Record buruk karena sensor mengirim okupansi sebagai teks.
> > 3. Teks lolos karena tidak ada cek schema saat ingest.
> > 4. Tidak ada cek karena expectation Week 7 hanya berjalan di batch DAG.
> > 5. Alert terlambat karena alert freshness menunggu 60 menit.
> >
> > ### Blameless Post-Mortem
> >
> > Orang menyembunyikan kesalahan jika takut dihukum, dan kesalahan tersembunyi tidak bisa diperbaiki di sistem. Asumsikan tiap orang bertindak masuk akal dengan informasi yang dimilikinya. Blameless **bukan** berarti kelalaian bebas konsekuensi.
> >
> > | Blame | Blameless |
> > |---|---|
> > | Siapa yang push config buruk? | Bagaimana config bisa di-push tanpa validasi? |
> > | Kenapa ceroboh? | Apa yang membuat risikonya sulit terlihat? |
> > | Latih ulang atau pindahkan orangnya | Tambah check, test, atau guardrail |
> >
> > Latihan: "Budi lupa mengatur replica count" menjadi "Deployment dapat diterapkan tanpa replica count eksplisit dan tidak ada pemeriksaan yang menolaknya".
> >
> > ### Isi Post-Mortem
> >
> > 1. Ringkasan, dampak, severity, durasi.
> > 2. **Timeline UTC**.
> > 3. Root cause dan contributing factors.
> > 4. Apa yang berjalan baik dan yang bisa diperbaiki.
> > 5. **Action item dengan pemilik dan tenggat**.
> >
> > ```text
> > 08:00:00  Experiment started (PodChaos, 60s)
> > 08:00:20  ApiLatencySLOBreach pending
> > 08:01:05  Alert fired, Ops acknowledged
> > 08:01:45  Pod restarted by Kubernetes
> > 08:02:10  p99 back under 200 ms
> > ```
> >
> > | Action item lemah | Action item kuat |
> > |---|---|
> > | Lebih berhati-hati | Tolak okupansi non-numerik di consumer (Dimas, sprint depan) |
> > | Tingkatkan monitoring | Alert freshness di 15 menit (Rani, sprint depan) |
> > | Tinjau retry | Tambah dead-letter topic (Sari, sprint depan) |
> >
> > Metrik insiden (time to detect, acknowledge, mitigate, jumlah per severity) dipakai untuk **belajar**, bukan memeringkat orang, dan waspadai rata-rata yang menyembunyikan insiden besar.

> [!cornell] #### Summary
>
> Troubleshooting adalah **siklus hipotesis** yang dipandu SLI dan perubahan terakhir. Penyebab dicari pada **kondisi sistem**, bukan orang, misalnya dengan **five whys**. **Post-mortem blameless** memuat timeline UTC, root cause, contributing factors, dan action item yang **spesifik, berpemilik, dan bertenggat**.

> [!ad-libitum]- Additional Information
>
> #### Batas Five Whys
> Teknik ini cenderung menghasilkan satu rantai lurus, padahal insiden biasanya punya beberapa sebab yang bertemu. Lengkapi dengan diagram *fishbone* atau daftar contributing factor terbuka.
>
> #### Proyek Eksplorasi Mandiri
> 1. Tulis post-mortem lima bagian untuk satu kegagalan lab semester ini.
>
> #### Bacaan Lanjutan
> - Google — *SRE Book*, bab *Postmortem Culture* dan *Effective Troubleshooting*.
> - John Allspaw — *Blameless PostMortems and a Just Culture*.
