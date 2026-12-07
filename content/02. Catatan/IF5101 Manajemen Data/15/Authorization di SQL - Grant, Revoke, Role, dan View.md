---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5101 Manajemen Data]]

> [!cornell] Authorization di SQL - Grant, Revoke, Role, dan View
>
> > ## Questions/Cues
> >
> > - Apa saja bentuk **otorisasi**?
> > - Bagaimana sintaks **grant** dan **revoke**?
> > - Bagaimana **role** diwariskan?
> > - Bagaimana otorisasi pada **view**?
> > - Apa beda **cascade** dan **restrict**?
> >
> > ## Reference Points
> >
> > - IF5101 — Data Security (Page 35)
> > - IF5101 — Access Control in SQL (Pages 1-11)
> > - Silberschatz, Korth, Sudarshan — *Database System Concepts*, 7th Edition
>
> > ### Bentuk Otorisasi
> >
> > | Atas data | Arti | Atas skema | Arti |
> > | --- | --- | --- | --- |
> > | **Read** | Membaca saja | **Index** | Buat dan hapus indeks |
> > | **Insert** | Menambah, tidak mengubah | **Resources** | Buat relasi baru |
> > | **Update** | Mengubah, tidak menghapus | **Alteration** | Tambah atau hapus atribut |
> > | **Delete** | Menghapus | **Drop** | Hapus relasi |
> >
> > ### Grant
> >
> > ```sql
> > grant <privilege list> on <relation or view> to <user list>;
> > grant select on instructor to U1, U2, U3;
> > ```
> >
> > `<user list>` dapat berupa user-id, **public** (semua pengguna valid), atau role. Privilege: `select`, `insert`, `update`, `delete`, dan `all privileges`. Grant pada view **tidak** berarti grant pada relasi dasarnya. Pemberi harus **sudah memiliki** privilege tersebut atau seorang DBA.
> >
> > ### Revoke
> >
> > ```sql
> > revoke select on branch from U1, U2, U3;
> > ```
> >
> > - `all` mencabut seluruh privilege yang dimiliki.
> > - Revoke dari **public** menghilangkan privilege semua pengguna **kecuali** yang diberi secara eksplisit.
> > - Bila privilege sama diberikan dua kali oleh **pemberi berbeda**, pengguna dapat tetap memilikinya setelah satu pencabutan.
> > - Privilege yang **bergantung** pada privilege yang dicabut ikut tercabut.
> >
> > ### Role
> >
> > ```sql
> > create role instructor;
> > grant instructor to Amit;
> > grant select on takes to instructor;
> >
> > create role teaching_assistant;
> > grant teaching_assistant to instructor;  -- instructor mewarisi
> >
> > create role dean;
> > grant instructor to dean;
> > grant dean to Satoshi;
> > ```
> >
> > ```mermaid
> > flowchart LR
> >     TA["teaching_assistant"] --> I["instructor"] --> D["dean"] --> S["Satoshi"]
> >     I --> A["Amit"]
> > ```
> >
> > ### View
> >
> > ```sql
> > create view geo_instructor as
> >   (select * from instructor where dept_name = 'Geology');
> > grant select on geo_instructor to geo_staff;
> > ```
> >
> > `geo_staff` dapat menjalankan `select * from geo_instructor` **meski tidak punya izin** pada `instructor`, karena otorisasi diperiksa pada view. Sebaliknya, pembuat view tidak memperoleh hak atas view melebihi hak yang ia miliki pada `instructor`.
> >
> > ### References dan Transfer Privilege
> >
> > ```sql
> > grant references (dept_name) on department to Mariano;  -- membuat foreign key
> > grant select on department to Amit with grant option;   -- boleh meneruskan
> > ```
> >
> > ### Authorization Graph, Cascade, Restrict
> >
> > Grant membentuk graph berakar di DBA. Pengguna memiliki privilege **bila ada jalur dari DBA** ke dirinya.
> >
> > ```mermaid
> > flowchart LR
> >     DBA --> U1
> >     DBA --> U2
> >     DBA --> U3
> >     U1 --> U4
> >     U1 --> U5
> >     U2 --> U5
> > ```
> >
> > Bila DBA mencabut dari U1, **U4 ikut kehilangan**, tetapi **U5 tetap punya** karena masih menerima dari U2.
> >
> > ```sql
> > revoke select on department from Amit, Satoshi cascade;   -- ikut cabut turunannya
> > revoke select on department from Amit, Satoshi restrict;  -- gagal bila ada turunan
> > ```

> [!cornell] #### Summary
>
> SQL mengatur akses dengan **grant** dan **revoke** atas privilege data dan skema kepada user, **public**, atau **role** yang dapat diwariskan. **View** membatasi akses ke sebagian data, `with grant option` meneruskan hak, dan **authorization graph** menentukan efek pencabutan: **cascade** merambat, **restrict** menolak.

> [!ad-libitum]- Additional Information
>
> #### Catatan Sintaks
>
> Slide menulis `grant reference`; kata kunci standarnya `references`. Perilaku view pada slide adalah *definer's rights*; PostgreSQL 15+ menyediakan opsi `security_invoker`. Index dan resource authorization bervariasi antar DBMS.
>
> #### Proyek Eksplorasi Mandiri
>
> 1. Reproduksi authorization graph di PostgreSQL dengan `WITH GRANT OPTION`, lalu bandingkan `REVOKE ... CASCADE` dan `RESTRICT`.
>
> #### Bacaan Lanjutan
>
> - PostgreSQL Docs: GRANT, REVOKE, Row Security Policies.
> - Kaitan: [[Views dan Materialized Views]].
