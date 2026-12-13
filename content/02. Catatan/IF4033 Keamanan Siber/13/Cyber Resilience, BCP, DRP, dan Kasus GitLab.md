---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4033 Keamanan Siber]]

> [!cornell] Cyber Resilience, BCP, DRP, dan Kasus GitLab
>
> > ## Questions/Cues
> >
> > - Apa beda cybersecurity dan cyber resilience?
> > - Apa itu business continuity, BCP, dan DRP?
> > - Mengapa lima sistem backup GitLab gagal semua?
> > - Pelajaran proses apa yang diambil dari insiden itu?
> >
> > ## Reference Points
> >
> > - IF4033 — Rangkuman Cyber Security (Pages 15-16)
>
> > ### Assume Breach dan Resilience
> >
> > Desain kita **eventually akan jebol**. *Eventually* berarti pasti terjadi suatu saat, bukan "mungkin".
> >
> > | | Cybersecurity | Cyber resilience |
> > |---|---|---|
> > | Orientasi | Pencegahan | Menerima bahwa breach pasti terjadi |
> > | Pertanyaan inti | *How do we keep threats out?* | *How do we keep operating, and recover, when something gets through?* |
> > | Fokus | Melindungi sistem, network, data dari akses tidak sah | Cybersecurity + incident response, recovery planning, kemampuan beradaptasi dan belajar |
> >
> > Resilience **bukan alasan untuk tidak aman**, dan sistem bisa aman tetapi tidak resilient.
> >
> > Analogi kelas: SIREKAP versi pertama menegakkan integrity begitu ekstrem sampai salah input tidak bisa dikoreksi, sehingga orang tidak percaya sistem. Bandingkan dengan bank: salah tulis saldo **tidak ditimpa**, melainkan dikoreksi lewat **jurnal balik**. Koreksinya eksplisit, punya justifikasi, dan bisa diawasi.
> >
> > ### Business Continuity, BCP, DRP
> >
> > **Business continuity** adalah sekumpulan rencana dan kemampuan untuk:
> >
> > - menjaga fungsi bisnis kritis tetap beroperasi di level yang bisa diterima saat disrupsi (banjir, listrik mati, ransomware, orang kunci tidak ada);
> > - meminimalkan downtime serta dampak finansial, reputasi, dan regulasi;
> > - memulihkan operasi normal dalam waktu yang bisa diterima.
> >
> > Cakupannya **people, process, facilities, dan technology**. Standar formalnya **ISO 22301** (BCMS), saudara ISO 27001.
> >
> > | Rencana | Pertanyaan |
> > |---|---|
> > | **BCP** | *How do we keep the business running when something breaks?* |
> > | **DRP** (subset IT dari BCP) | *How do we restore systems and data?* |
> >
> > Bisnis kadang bisa jalan tanpa IT: bank tetap melayani tarik tunai di teller, ATC bekerja dengan komputer offline. Syaratnya operator **dilatih** supaya tidak lumpuh tanpa IT.
> >
> > ### Kasus GitLab.com (31 Januari 2017)
> >
> > Saat menangani insiden, DBA menjalankan `rm -rf` di **server yang salah**. Sekitar 300 GB database PostgreSQL production hilang dalam hitungan detik. Ada lima mekanisme backup/redundansi:
> >
> > | Mekanisme | Yang terjadi |
> > |---|---|
> > | Backup S3 rutin | **Gagal diam-diam** berbulan-bulan, tidak pernah diverifikasi |
> > | Snapshot disk DB | Tidak diaktifkan untuk database itu |
> > | Snapshot untuk kebutuhan staging/monitoring | Tertinggal sekitar 24 jam |
> > | Azure DR site | Tidak tersinkron tepat waktu |
> > | DB replica | Ikut terhapus bersama primary sebelum ada yang sadar |
> >
> > *"A backup you have never tested restoring from is not a backup. It is a hope."*
> >
> > Tiga akar masalah, semuanya **kegagalan proses**:
> >
> > 1. Tidak ada **automated restore testing**. Notifikasi "sukses" tidak berarti apa-apa.
> > 2. Tidak ada **runbook** untuk skenario itu.
> > 3. Tidak ada **monitoring** bahwa backup selesai dengan data yang valid.
> >
> > Catatan kelas: **backup ≠ restore** (menghapus 300 GB sedetik, restore bisa berjam-jam). Pekerjaan rutin memakai akun **read-only**, bukan admin. Jika sistem terlalu mahal untuk diuji restore sendiri, minta vendor mengetes restore dari backup kita secara berkala.

> [!cornell] #### Summary
>
> **Cyber resilience** menerima bahwa breach pasti terjadi dan fokus pada tetap beroperasi serta pulih. **BCP** menjaga bisnis berjalan (people, process, facilities, technology), sedangkan **DRP** adalah bagian IT-nya. Insiden **GitLab 2017** membuktikan lima mekanisme backup bisa gagal sekaligus tanpa **restore testing**, **runbook**, dan **monitoring**.

> [!ad-libitum]- Additional Information
>
> #### Blameless Postmortem
> GitLab mempublikasikan postmortem terbuka dan bahkan menyiarkan proses pemulihannya. Fokus **blameless** pada proses (mengapa mudah salah server?) menghasilkan perbaikan, misalnya prompt terminal berwarna berbeda untuk production.
>
> #### Proyek Eksplorasi Mandiri
> 1. Tulis runbook satu halaman "database production terhapus" untuk aplikasi sendiri, lalu jalankan di salinan.
>
> #### Bacaan Lanjutan
> - GitLab, *Postmortem of database outage of January 31*.
> - ISO 22301; NIST SP 800-34.
