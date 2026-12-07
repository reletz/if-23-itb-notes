---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5101 Manajemen Data]]

> [!cornell] Pemodelan Data Query-Driven dengan Apache Cassandra
>
> > ## Questions/Cues
> >
> > - Apa arti pemodelan **query-driven**?
> > - Apa beda **partition key** dan **clustering key**?
> > - Apa saja tahap pemodelan data Cassandra?
> > - Bagaimana query diterjemahkan menjadi **tabel**?
> >
> > ## Reference Points
> >
> > - IF5101 — Column Family Databases (Pages 57-66)
> > - Apache Cassandra — https://cassandra.apache.org
>
> > ### Query-Driven Modeling
> >
> > Cassandra menyimpan data dalam tabel berisi baris dan kolom, diakses dengan **CQL**. Pemodelannya digerakkan oleh query: sebuah query idealnya mengakses **satu tabel saja**, sehingga semua entitas yang terlibat harus berada di tabel tersebut agar baca sangat cepat. Satu tabel dimodelkan untuk satu atau sekumpulan query.
> >
> > Karena **join tidak didukung**, semua field yang dibutuhkan dikelompokkan dalam satu tabel dan data **diduplikasi** ke beberapa tabel. Tujuan pemilihan primary key:
> >
> > - Data **tersebar merata** di klaster.
> > - Jumlah **partisi yang dibaca** per query seminimal mungkin.
> >
> > ### Partition Key dan Clustering Key
> >
> > ```sql
> > CREATE TABLE magazine_publisher (
> >     publisher text,
> >     id int,
> >     name text,
> >     publicationFrequency text,
> >     PRIMARY KEY (publisher, id)
> > ) WITH CLUSTERING ORDER BY (id DESC);
> > ```
> >
> > - **Partition key**: field pertama primary key (`publisher`), menentukan **node** tempat data disimpan.
> > - **Clustering key**: field kedua dan seterusnya (`id`), dipakai untuk **mengurutkan** data di dalam partisi.
> > - **Keyspace**: wadah tabel sekaligus pengaturan replikasi.
> >
> > ### Tahapan Pemodelan
> >
> > ```mermaid
> > flowchart LR
> >     A["Conceptual<br/>data modeling (ER)"] --> B["Definisikan<br/>query aplikasi"]
> >     B --> C["Logical data model<br/>(Chebotko)"]
> >     C --> D["Physical<br/>data model"]
> >     D --> E["Evaluasi &amp;<br/>perbaikan"]
> >     E --> F["Definisi<br/>database"]
> > ```
> >
> > ### Studi Kasus Reservasi Hotel
> >
> > Model konseptual ER memuat Hotel, Room, Reservation, Guest, Point of Interest, Amenity, dan Room Availability. Query aplikasi dan tabel logisnya (K = partition key, C = clustering key):
> >
> > | Query | Tabel | Primary key |
> > | --- | --- | --- |
> > | Q1 hotel di dekat suatu POI | `hotels_by_poi` | ((poi_name), hotel_id) |
> > | Q2 informasi suatu hotel | `hotels` | id |
> > | Q3 POI di dekat suatu hotel | `pois_by_hotel` | ((hotel_id), poi_name) |
> > | Q4 kamar tersedia pada rentang tanggal | `available_rooms_by_hotel_date` | ((hotel_id), date, room_number) |
> > | Q5 tarif dan amenity kamar | `amenities_by_room` | ((hotel_id, room_number), amenity_name) |
> >
> > ```sql
> > CREATE KEYSPACE hotel WITH replication =
> >   {'class': 'SimpleStrategy', 'replication_factor': 3};
> >
> > CREATE TYPE hotel.address (
> >   street text, city text, state_or_province text,
> >   postal_code text, country text);
> >
> > CREATE TABLE hotel.hotels_by_poi (
> >   poi_name text, hotel_id text, name text, phone text,
> >   address frozen<address>,
> >   PRIMARY KEY ((poi_name), hotel_id)
> > ) WITH CLUSTERING ORDER BY (hotel_id ASC);
> > ```
> >
> > ### CQL sebagai DML
> >
> > ```sql
> > SELECT name, occupation FROM users WHERE userid IN (199, 200, 207);
> > SELECT JSON name, occupation FROM users WHERE userid = 199;
> > SELECT time, value FROM events
> >   WHERE event_type = 'myEvent'
> >     AND time > '2011-02-03' AND time <= '2012-01-01';
> > SELECT COUNT(*) AS user_count FROM users;
> > ```

> [!cornell] #### Summary
>
> Cassandra dimodelkan **query-driven**: satu query satu tabel, tanpa join, dengan **duplikasi** data. **Partition key** menentukan distribusi antar-node dan **clustering key** menentukan urutan dalam partisi. Alurnya dari model **ER**, daftar query, model logis **Chebotko**, model fisik, evaluasi, hingga definisi database.

> [!ad-libitum]- Additional Information
>
> #### Notasi Chebotko
>
> Diagram Chebotko menggambar tiap tabel dengan penanda **K** (partition key), **C↑/C↓** (clustering key dan arahnya), serta panah berlabel query yang menunjukkan alur akses aplikasi.
>
> #### Jebakan Umum
>
> - Partisi tak terbatas (misal semua event dalam satu partisi) menjadi terlalu besar; tambahkan *bucket* waktu.
> - `ALLOW FILTERING` biasanya tanda tabel tidak sesuai query.
> - `SimpleStrategy` hanya untuk latihan; produksi memakai `NetworkTopologyStrategy`.
>
> #### Proyek Eksplorasi Mandiri
>
> 1. Buat kelima tabel hotel di Cassandra lokal dan jalankan Q1-Q5.
> 2. Tambahkan query "reservasi milik seorang tamu" dan rancang tabelnya.
>
> #### Bacaan Lanjutan
>
> - Chebotko, Kashlev, Lu. *A Big Data Modeling Methodology for Apache Cassandra*.
> - Apache Cassandra: Data Modeling.
