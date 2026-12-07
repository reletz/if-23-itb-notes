---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5101 Manajemen Data]]

> [!cornell] Proses Keamanan Four A dan E, Monitoring, serta Istilah Jaringan
>
> > ## Questions/Cues
> >
> > - Apa saja **4A + E**?
> > - Apa beda **authentication** dan **authorization**?
> > - Apa beda monitoring **aktif** dan **pasif**?
> > - Apa istilah keamanan jaringan yang penting?
> >
> > ## Reference Points
> >
> > - IF5101 — Data Security (Pages 18-21)
> > - DAMA-DMBOK 2nd Edition, 2017, Chapter 7
>
> > ### 4A + E
> >
> > | Proses | Arti |
> > | --- | --- |
> > | **Access** | Memungkinkan individu berwenang mengakses sistem **tepat waktu** |
> > | **Audit** | Meninjau tindakan keamanan dan aktivitas pengguna demi kepatuhan regulasi, kebijakan, dan standar |
> > | **Authentication** | **Memverifikasi** bahwa pengguna adalah yang ia klaim: password, security token, biometrik |
> > | **Authorization** | Memberi individu **hak** mengakses view data tertentu sesuai perannya |
> > | **Entitlement** | **Keseluruhan** elemen data yang terpapar ke pengguna oleh satu keputusan otorisasi |
> >
> > ```mermaid
> > flowchart LR
> >     U["User"] --> AuthN["Authentication"] --> AuthZ["Authorization"] --> Acc["Access"]
> >     AuthZ --> E["Entitlement"]
> >     Acc --> Au["Audit"]
> > ```
> >
> > ### Monitoring
> >
> > Sistem harus punya kontrol yang mendeteksi kejadian tak terduga, termasuk potensi pelanggaran.
> >
> > - **Active monitoring**: **real-time**, memberi alert ke security administrator atas aktivitas mencurigakan; sebagian sistem **menghentikan** aktivitas di luar profil akses.
> > - **Passive monitoring**: melacak perubahan dari waktu ke waktu lewat **snapshot berkala** lalu membandingkan tren dengan benchmark.
> >
> > ### Istilah Keamanan Jaringan
> >
> > | Istilah | Definisi |
> > | --- | --- |
> > | **Backdoor** | Jalan masuk tersembunyi yang melewati kebutuhan password |
> > | **Bot / Zombie** | Workstation yang diambil alih hacker lewat trojan, virus, phishing, atau unduhan terinfeksi |
> > | **Cookie** | File kecil dari situs untuk mengenali pengunjung dan preferensinya |
> > | **Firewall** | Software/hardware penyaring lalu lintas jaringan |
> > | **Perimeter** | Batas antara lingkungan organisasi dan sistem luar |
> > | **DMZ** | Area di tepi perimeter organisasi |
> > | **Super User account** | Akun admin/root untuk **darurat**; kredensialnya sangat dijaga, dirilis dengan dokumentasi dan persetujuan, dan cepat kedaluwarsa |
> > | **Key logger** | Software perekam ketikan yang mengirimnya ke tempat lain |
> > | **Penetration testing** | Ethical hacker mencoba membobol sistem untuk menemukan vulnerability |
> > | **VPN** | Terowongan aman ke lingkungan organisasi melalui internet yang tidak aman |

> [!cornell] #### Summary
>
> Proses keamanan dirangkum sebagai **Access, Audit, Authentication, Authorization, dan Entitlement**. **Monitoring aktif** bereaksi real-time, **monitoring pasif** membandingkan snapshot. Istilah dasar jaringan meliputi backdoor, bot, firewall, DMZ, super user, key logger, pen-test, dan VPN.

> [!ad-libitum]- Additional Information
>
> #### Privileged Access Management
>
> Akses darurat lazim dikelola dengan *just-in-time access* dan *break-glass procedure* yang seluruh sesinya direkam.
>
> #### Zero Trust
>
> Tidak mempercayai jaringan hanya karena berada di dalam perimeter; setiap permintaan diverifikasi.
>
> #### Proyek Eksplorasi Mandiri
>
> 1. Aktifkan `pgaudit` di PostgreSQL dan periksa jejak audit sebuah `SELECT`.
>
> #### Bacaan Lanjutan
>
> - NIST SP 800-207, *Zero Trust Architecture*.
