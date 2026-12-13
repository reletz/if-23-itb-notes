---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF4033 Keamanan Siber]]

> [!cornell] Zero Day, Unknown Threat, dan Living off the Land
>
> > ## Questions/Cues
> >
> > - Apa itu zero day dan bagaimana APT memakainya berbeda dari malware biasa?
> > - Apa beda known-known, known-unknown, dan unknown-unknown?
> > - Mengapa XZ Utils menjadi model deteksi unknown threat?
> > - Apa itu LotL dan bagaimana melawannya?
> > - Kanal C2 sah apa yang dipakai penyerang?
> >
> > ## Reference Points
> >
> > - IF4033 — Rangkuman Cyber Security (Pages 24-26)
>
> > ### Zero Day
> >
> > **Zero day** adalah vulnerability yang **belum punya patch**. Ia adalah **aset penyerang**, bukan jenis ancaman. Malware konvensional memakainya secara boros (deploy massal membuat aset cepat "terbakar"). APT memperlakukannya sebagai **cadangan strategis**: disimpan, dipakai presisi. Harganya mahal (kelas menyebut sekitar USD 100 ribu; di pasar nyata sangat bervariasi menurut target).
> >
> > ### Tiga Jenis Pengetahuan Ancaman
> >
> > | Jenis | Arti | Yang mengeksploitasi | Pertahanan |
> > |---|---|---|---|
> > | **Known-known** | CVE publik, patch ada | Ransomware, botnet (target malas) | Patch management, scanning SBOM |
> > | **Known-unknown** | Sudah dilaporkan, belum di-patch | APT yang membelinya; ransomware elite | **Virtual patching**, WAF, postur assume-breach |
> > | **Unknown-unknown** | Belum ada yang tahu | APT kelas teratas | Deteksi perilaku dan anomali, least privilege |
> >
> > Jangan samakan **zero day, unknown threat, dan APT**. APT sering cukup memakai **known vulnerability** yang belum ditambal. Contoh known-unknown dari kelas: CVE PHP sudah terbit, tetapi patch untuk build ARM masih ditunggu. Selama window itu, **virtual patch lewat WAF** menutup pola eksploitasinya.
> >
> > ### XZ Utils (2024)
> >
> > Backdoor ditanam di library kompresi `xz`. Saat ditemukan **belum ada CVE maupun signature** (kemudian diberi `CVE-2024-3094`). Ia tertangkap karena seorang engineer menyelidiki **anomali latency SSH sekitar 500 ms**. Pelajarannya: *"If you can't know the tool, detect the action."*
> >
> > ### Living off the Land (LotL)
> >
> > Memakai **tool OS dan admin yang sah** untuk aksi jahat: `certutil.exe` (download file), `wmic.exe` (eksekusi remote), PowerShell, `mshta`, PsExec. Hampir tidak ada indikator unik (tanpa binary custom di disk) dan berbaur dengan aktivitas sysadmin.
> >
> > - **UniNus**: akun admin IT yang dikompromi menjalankan PowerShell untuk enumerasi email staf, identik dengan rutinitas helpdesk, sehingga tidak ada alert.
> > - **PT Maju Energi**: `wmic.exe` meng-query workstation OT dari network IT; tim OT mengira itu cek rutin.
> >
> > | Teknik | Pertahanan D3FEND | Implementasi |
> > |---|---|---|
> > | T1218 System Binary Proxy Execution | Script Execution Analysis (`D3-SEA`), Process Spawn Analysis (`D3-PSA`) | Script block logging, application control |
> > | T1047 WMI | Process Spawn Analysis (`D3-PSA`) | Process event logging |
> > | T1059.001 PowerShell | `D3-SEA` | Script block logging, blocklist script |
> >
> > **Koreksi:** slide memakai `D3-SBP` "Script Block Protection" dan `D3-PE` "Process Eventing". `D3-SBP` tidak ada di daftar D3FEND saat ini, sedangkan `D3-PE` adalah **Process Eviction** (menghentikan proses), bukan pencatatan event.
> >
> > **Kita tidak bisa melarang PowerShell.** Yang bisa dilakukan: logging script block dan process event, blocklist script, dan membatasi *privileged utility* (Nmap dan lainnya) untuk orang tertentu (**ISO 27002 8.18**). Kontrol ini tidak mencegah 100%, tetapi membuat aksi **meninggalkan jejak**.
> >
> > Mengapa APT menghindari custom malware? Custom berarti unik, mudah dideteksi dan diatribusi. Kadang mereka memakai malware grup lain supaya atribusi nyasar.
> >
> > ### Fileless Malware dan Kanal C2 Sah
> >
> > - **Fileless** punya dua arti: (1) memakai LotL; (2) hanya hidup di memori, sehingga forensik disk tidak menemukan apa-apa setelah restart.
> > - C2 lewat jalur sah: GitHub (sampai diblokir beberapa bank), router SOHO yang dikompromi, koneksi HTTPS panjang yang terlihat seperti streaming.
> > - **DNS tunnelling**: data atau perintah disisipkan di query dan TXT record DNS, terlihat seperti lalu lintas DNS biasa.

> [!cornell] #### Summary
>
> **Zero day** adalah celah tanpa patch yang disimpan APT sebagai aset. Ancaman dibagi **known-known** (patch), **known-unknown** (virtual patch), dan **unknown-unknown** (deteksi perilaku), seperti **XZ Utils** yang tertangkap dari anomali latency. **LotL** memakai tool sah, sehingga pertahanannya logging, pembatasan privileged utility (**8.18**), dan analisis perilaku proses.

> [!ad-libitum]- Additional Information
>
> #### LOLBAS dan GTFOBins
> Katalog binary sah yang bisa disalahgunakan di Windows (LOLBAS) dan Unix (GTFOBins). Berguna untuk menyusun rule deteksi.
>
> #### Mendeteksi DNS Tunnelling
> Cari label subdomain panjang dengan entropy tinggi, volume query TXT tidak wajar, dan banyak subdomain unik ke satu domain.
>
> #### Proyek Eksplorasi Mandiri
> 1. Aktifkan PowerShell Script Block Logging di VM lab, jalankan enumerasi, lalu temukan jejaknya di Event Viewer.
>
> #### Bacaan Lanjutan
> - lolbas-project.github.io; CISA dan mitra, panduan *Living off the Land*.
