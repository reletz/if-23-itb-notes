---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5101 Manajemen Data]]

> [!cornell] Access Control - DAC, MAC Bell-LaPadula, dan RBAC
>
> > ## Questions/Cues
> >
> > - Apa beda **DAC** dan **MAC**?
> > - Apa itu **access matrix model**?
> > - Apa dua properti **Bell-LaPadula**?
> > - Bagaimana **RBAC** bekerja?
> >
> > ## Reference Points
> >
> > - IF5101 — Data Security (Pages 24-34)
> > - Elmasri & Navathe — *Fundamentals of Database Systems*, 6th Edition, Chapter 24
>
> > ### Dua Mekanisme
> >
> > DBMS umumnya punya subsistem keamanan dan otorisasi. **Discretionary** memberi privilege ke pengguna untuk mengakses file, record, atau field dalam mode tertentu. **Mandatory** menegakkan keamanan multilevel dengan mengklasifikasikan data dan pengguna.
> >
> > ### Discretionary Access Control (DAC)
> >
> > Ditegakkan lewat **grant dan revoke** pada dua level:
> >
> > - **Account level**: kemampuan akun, yaitu CREATE SCHEMA/TABLE, CREATE VIEW, ALTER, DROP, MODIFY (insert, delete, update tuple), dan SELECT.
> > - **Relation level**: kontrol akses per relasi atau view.
> >
> > **Access matrix model**: baris adalah **subject** (user, akun, program), kolom adalah **object** (relasi, record, kolom, view, operasi), dan sel `M(i,j)` adalah privilege subject i atas object j.
> >
> > | | Relation X | Relation Y | View Z |
> > | --- | --- | --- | --- |
> > | **User A** | Read | Owner | Owner |
> > | **User B** | Owner | Read | |
> > | **Program C** | Read, write | | Read, write |
> >
> > ### Mandatory Access Control (MAC)
> >
> > DAC bersifat **all-or-nothing**: pengguna punya privilege atau tidak. Banyak aplikasi butuh kebijakan tambahan berbasis **kelas keamanan**, biasanya dikombinasikan dengan DAC. Kelasnya **TS ≥ S ≥ C ≥ U** (top secret, secret, confidential, unclassified). Model **Bell-LaPadula** memberi tiap subject `class(S)` (clearance) dan tiap object `class(O)`:
> >
> > - **Simple security property**: S boleh **membaca** O hanya bila `class(S) ≥ class(O)` (*no read up*).
> > - **Star (\*) property**: S boleh **menulis** O hanya bila `class(S) ≤ class(O)` (*no write down*).
> >
> > ```mermaid
> > flowchart TD
> >     H["Objek level lebih tinggi"]
> >     S["Subject level C"]
> >     L["Objek level lebih rendah"]
> >     S -- "write boleh" --> H
> >     S -. "read dilarang" .-> H
> >     S -- "read boleh" --> L
> >     S -. "write dilarang" .-> L
> > ```
> >
> > **Relasi multilevel** menampilkan hasil berbeda menurut level. Data asli: Smith (name U, salary 40000 C, performance Fair S) dan Brown (name C, salary 80000 S, performance Good C).
> >
> > | Level pembaca | Smith | Brown |
> > | --- | --- | --- |
> > | **S** | 40000, Fair | 80000, Good |
> > | **C** | 40000, NULL | NULL, Good |
> > | **U** | NULL, NULL | tidak tampak |
> >
> > ### DAC vs MAC
> >
> > | Kebijakan | Kelebihan | Kekurangan |
> > | --- | --- | --- |
> > | **DAC** | Sangat fleksibel, cocok banyak domain | Rentan serangan seperti **Trojan horse** di program aplikasi |
> > | **MAC** | Proteksi tinggi, mencegah aliran informasi ilegal | Terlalu kaku, hanya cocok lingkungan terbatas |
> >
> > Dalam praktik DAC sering dipilih karena trade-off keamanan dan penerapan lebih baik.
> >
> > ### Role-Based Access Control (RBAC)
> >
> > Berkembang pesat 1990-an untuk sistem enterprise besar: **permission dilekatkan pada role, pengguna ditugaskan ke role**. Role dibuat dengan `CREATE ROLE` dan dihapus dengan `DESTROY ROLE`; `GRANT` dan `REVOKE` mengatur privilege-nya.
> >
> > ```sql
> > GRANT ROLE full_time TO employee_type1;
> > GRANT ROLE intern TO employee_type2;
> > ```
> >
> > - Alternatif layak bagi DAC dan MAC tradisional; banyak DBMS mendukung role.
> > - **Role hierarchy** mencerminkan garis wewenang dan tanggung jawab organisasi.
> > - Bisa ada **temporal constraint**: waktu dan durasi aktivasi role, serta pemicuan role oleh aktivasi role lain.
> > - Sangat diinginkan untuk **aplikasi web**, yang kebutuhannya tidak terpenuhi DAC dan MAC.

> [!cornell] #### Summary
>
> **DAC** fleksibel lewat grant/revoke (digambarkan **access matrix**) tetapi rentan Trojan horse. **MAC** memakai kelas keamanan **Bell-LaPadula**: *no read up* dan *no write down*, kuat tetapi kaku. **RBAC** memberi izin lewat **role** berhierarki dan berbatas waktu, cocok untuk sistem enterprise dan web.

> [!ad-libitum]- Additional Information
>
> #### Melampaui RBAC
>
> **ABAC** memutuskan akses dari atribut subjek, objek, dan konteks. **Row-level security** di PostgreSQL (`CREATE POLICY`) menerapkan filter per baris.
>
> #### Biba Model
>
> Kebalikan Bell-LaPadula untuk **integritas**: *no read down, no write up*.
>
> #### Catatan Sintaks
>
> Standar SQL memakai `DROP ROLE`; `DESTROY ROLE` adalah istilah pada buku sumber.
>
> #### Proyek Eksplorasi Mandiri
>
> 1. Implementasikan fungsi `can_read` dan `can_write` Bell-LaPadula, lalu uji semua pasangan level.
>
> #### Bacaan Lanjutan
>
> - Sandhu et al. *Role-Based Access Control Models*, IEEE Computer, 1996.
