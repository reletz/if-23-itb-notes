---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5100 Pemrograman untuk Data Analitik]]

> [!cornell] Konsep Dasar Machine Learning - Supervised dan Unsupervised
>
> > ## Questions/Cues
> >
> > - Apa definisi **machine learning** menurut Arthur Samuel, dan apa bedanya dengan pemrograman tradisional?
> > - Apa beda belajar lewat **memorization** dan **generalization**?
> > - Apa tiga langkah paradigma dasar ML (training data, inference, test data)?
> > - Apa beda **supervised**, **unsupervised**, dan **reinforcement learning**?
> > - Apa saja komponen yang dibutuhkan semua metode ML?
> >
> > ## Reference Points
> >
> > - IF5100 — Introduction to Machine Learning (Pages 1-23, 34)
>
> > ### Apa itu Machine Learning?
> >
> > Menurut pelopor AI **Arthur Samuel (1959)**, machine learning adalah cara memprogram yang memberi komputer **"kemampuan untuk belajar tanpa diprogram secara eksplisit"**. Dengan kata lain, kita memprogram komputer agar mengekstrak **pola bermakna dari contoh**, lalu memakai pola itu untuk membuat keputusan atau prediksi.
> >
> > Perbedaannya dengan pemrograman biasa ada pada apa yang menjadi masukan dan keluaran:
> >
> > - **Traditional programming**: data + program → komputer → **output**.
> > - **Machine learning**: data + output → komputer → **program** (model).
> >
> > ```mermaid
> > flowchart LR
> >     D1["Data"] --> C1["Komputer"]
> >     P1["Program"] --> C1
> >     C1 --> O1["Output"]
> >     D2["Data"] --> C2["Komputer<br/>(learning)"]
> >     O2["Output"] --> C2
> >     C2 --> P2["Program / model"]
> > ```
> >
> > Contoh: untuk filter spam, cara tradisional menulis aturan `if` satu per satu. Cara ML memberi ribuan email yang sudah ditandai spam/bukan, lalu aturannya dipelajari sendiri.
> >
> > ### Bagaimana Sesuatu Dipelajari?
> >
> > - **Memorization**: mengumpulkan fakta satu per satu (**declarative knowledge**). Dibatasi oleh waktu untuk mengamati fakta dan memori untuk menyimpannya.
> > - **Generalization**: menyimpulkan fakta baru dari fakta lama (**imperative knowledge**). Dibatasi oleh akurasi proses deduksinya. Pada dasarnya ini aktivitas **prediktif** yang mengasumsikan **masa lalu bisa memprediksi masa depan**.
> >
> > Yang diinginkan dari ML adalah program yang bisa menarik informasi berguna dari **pola implisit** dalam data, jadi fokusnya pada generalisasi.
> >
> > ### Paradigma Dasar
> >
> > 1. Amati sekumpulan contoh: **training data** (misalnya pemain American football beserta posisi, tinggi, dan berat).
> > 2. **Inferensi** tentang proses yang menghasilkan data itu (misalnya mencari model kanonik tiap posisi secara statistik).
> > 3. Pakai hasil inferensi untuk memprediksi contoh yang **belum pernah dilihat**: **test data** (menebak posisi pemain baru).
> >
> > ### Jenis-Jenis Machine Learning
> >
> > - **Supervised learning**: diberi pasangan **fitur/label**, cari aturan yang memprediksi label untuk input baru.
> > - **Unsupervised learning**: diberi fitur **tanpa label**, kelompokkan menjadi **natural clusters** (atau buatkan label untuk tiap kelompok).
> > - **Reinforcement learning**: model berinteraksi dengan lingkungan demi **reward**. Di luar cakupan kuliah ini.
> >
> > ### Contoh Data: Receiver vs Lineman
> >
> > | Posisi | Nama | Tinggi (inci) | Berat (lbs) |
> > | --- | --- | --- | --- |
> > | receiver | edelman | 70 | 200 |
> > | receiver | hogan | 73 | 210 |
> > | receiver | gronkowski | 78 | 265 |
> > | receiver | amendola | 71 | 190 |
> > | receiver | bennet | 78 | 275 |
> > | lineman | cannon | 77 | 335 |
> > | lineman | solder | 80 | 325 |
> > | lineman | mason | 73 | 310 |
> > | lineman | thuney | 77 | 305 |
> > | lineman | karras | 76 | 305 |
> >
> > Catatan: slide menuliskan tinggi dalam "ft", tetapi nilai 70-80 jelas berskala **inci**.
> >
> > **Tanpa label (clustering)**: kemiripan didefinisikan sebagai **ukuran jarak**. Jika diketahui ada $k = 2$ kelompok:
> >
> > 1. Pilih $k$ sampel (acak) sebagai **exemplar**.
> > 2. Masukkan setiap sampel lain ke kelompok dengan exemplar terdekat. **Objective function**-nya meminimalkan jarak antar sampel dalam cluster yang sama.
> > 3. Cari contoh **median** di tiap cluster sebagai exemplar baru.
> > 4. Ulangi sampai tidak ada perubahan.
> >
> > Hasilnya bergantung pada atribut yang dipakai: clustering berdasarkan berat saja, tinggi saja, atau keduanya bisa memberi kelompok berbeda. Dengan kedua atribut, dua cluster yang muncul adalah kelompok ringan (4 pemain) dan kelompok berat (6 pemain). Padahal **gronkowski dan bennet** berlabel receiver tetapi masuk kelompok berat. **Cluster alami belum tentu sama dengan label yang kita pedulikan.**
> >
> > **Dengan label (classification)**: cari **permukaan pemisah (classifier surface)** di ruang fitur, dengan batasan pada kerumitannya. Di ruang 2D, ini berupa garis atau rangkaian segmen garis. Jika kelompok berlabel saling tumpang tindih, kita harus menukar **false positive** dengan **false negative**.
> >
> > Setelah model receiver vs lineman terbentuk, pemain baru bisa diuji: **blount** (72, 250) dan **white** (70, 205). white jelas dekat receiver, sedangkan blount berada di daerah antara kedua kelompok sehingga keputusannya bergantung pada model yang dipakai.
> >
> > ### Supervised vs Unsupervised
> >
> > | | Unsupervised | Supervised |
> > | --- | --- | --- |
> > | Data | Tanpa label | Berlabel |
> > | Yang dipelajari | Cluster contoh yang berdekatan | Permukaan yang paling baik memisahkan label |
> > | Definisi kelas | **Centroid** tiap cluster | Daerah ruang fitur yang dibatasi permukaan |
> > | Data baru | Masuk ke cluster terdekat | Kelas sesuai daerah tempat ia jatuh |
> >
> > ### Yang Dibutuhkan Semua Metode ML
> >
> > 1. Pemilihan **training data** dan **metode evaluasi**.
> > 2. **Representasi fitur**.
> > 3. **Distance metric** untuk vektor fitur.
> > 4. **Objective function** dan **constraint**.
> > 5. **Metode optimasi** untuk mempelajari model.
> >
> > Kuliah ini terutama membahas representasi fitur dan metrik jarak (lihat [[Representasi Fitur dan Metrik Jarak]]).

> [!cornell] #### Summary
>
> **Machine learning** membuat komputer belajar pola dari contoh tanpa diprogram eksplisit: masukannya data dan output, keluarannya **model**. Intinya adalah **generalization**, bukan sekadar menghafal. Paradigmanya: amati **training data**, lakukan **inferensi**, prediksi **test data**. **Supervised learning** memakai data berlabel untuk mencari permukaan pemisah, sedangkan **unsupervised learning** mengelompokkan data tanpa label ke cluster alami yang belum tentu sama dengan label sebenarnya. Semua metode butuh data dan evaluasi, representasi fitur, metrik jarak, objective function, dan metode optimasi.

> [!ad-libitum]- Additional Information
>
> #### k-means vs k-medoids
> Prosedur di slide memakai **contoh median** sebagai exemplar, yang secara semangat dekat dengan **k-medoids** (pusat selalu titik data nyata). **k-means** yang umum dipakai memakai **rata-rata (centroid)** anggota cluster, sehingga pusatnya belum tentu titik data. k-medoids lebih tahan terhadap outlier.
>
> #### Lanjutan Mata Kuliah
> Materi ML yang lebih dalam ada di IF5171 (Machine Learning for DSAI) dan IF6080 (Probabilistic Machine Learning).
>
> #### Proyek Eksplorasi Mandiri
> 1. Plot data receiver/lineman dengan matplotlib dan gambar sendiri garis pemisahnya.
> 2. Implementasikan algoritma clustering di atas untuk $k = 2$ tanpa library, lalu coba beberapa exemplar awal berbeda.
>
> #### Bacaan Lanjutan
> - Guttag, *Introduction to Computation and Programming Using Python*, 3rd ed., bab 24-26
> - MIT OCW 6.0002 (Fall 2016), Lecture 11: Introduction to Machine Learning
