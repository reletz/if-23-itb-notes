---
type: Note
cssclasses:
  - cornell-notes
---

_Back to_ [[IF5101 Manajemen Data]]

> [!cornell] Data Profiling, Cleansing, dan Enhancement
>
> > ## Questions/Cues
> >
> > - Apa itu **data profiling** dan apa yang diukurnya?
> > - Apa beda **cleansing**, **enhancement**, dan **enrichment**?
> > - Apa itu **parsing** dan **standardization**?
> >
> > ## Reference Points
> >
> > - IF5101 — Data Quality (Pages 38-43)
> > - DAMA-DMBOK 2nd Edition, 2017, Chapter 13

> > ### Data Profiling
> >
> > **Data profiling** adalah analisis data untuk memeriksa dan menilai kualitas. Ia memakai statistik untuk menemukan **struktur, isi, dan kualitas** sebenarnya dari kumpulan data.
> >
> > | Pemeriksaan | Yang ditemukan |
> > | --- | --- |
> > | **Counts of nulls** | Nilai kosong dan apakah diperbolehkan |
> > | **Max/min value** | Outlier seperti angka negatif |
> > | **Max/min length** | Nilai invalid untuk field dengan panjang tertentu |
> > | **Frequency distribution** | Nilai yang terlalu sering atau jarang, seperti kode negara pada transaksi |
> > | **Data type and format** | Ketidaksesuaian format, misal jumlah desimal, spasi tertanam, nilai default |
> >
> > Profiling mengungkap pola dan membantu analis mengonfirmasi relasi yang sudah diketahui sekaligus menemukan karakteristik tersembunyi, termasuk aturan bisnis dan batasan validitas. Namun profiling baru **langkah pertama**: ia membantu mengidentifikasi potensi masalah, tetapi belum memperbaikinya.
> >
> > ### Cleansing
> >
> > **Data cleansing** atau *scrubbing* mengubah data agar sesuai standar dan aturan domain, dengan mendeteksi dan memperbaiki kesalahan hingga mencapai level kualitas yang dapat diterima. Kebutuhannya dapat dipenuhi dengan: mencegah kesalahan entri, memperbaiki data di **sistem sumber**, dan memperbaiki proses yang membuat data.
> >
> > ### Enhancement dan Enrichment
> >
> > Menambah atribut ke dataset untuk meningkatkan kualitas dan kegunaannya:
> >
> > - **Timestamp**: waktu dibuat, diubah, atau dinonaktifkan, untuk melacak kejadian historis.
> > - **Audit data**: mendokumentasikan **lineage**, penting untuk pelacakan dan validasi.
> > - **Reference vocabularies**: istilah, ontologi, dan glosarium bisnis.
> > - **Contextual information**: lokasi, lingkungan, metode akses, serta tag untuk ditinjau.
> > - **Geographic information**: standardisasi alamat, geocoding, koordinat.
> > - **Demographic information**: usia, status pernikahan, gender, penghasilan, pengkodean etnis.
> > - **Psychographic information**: perilaku, kebiasaan, preferensi produk dan merek, keanggotaan organisasi.
> > - **Valuation information**: untuk penilaian aset, inventaris, dan penjualan.
> >
> > ### Parsing, Formatting, Standardization
> >
> > - **Data parsing** menganalisis data dengan **aturan yang ditentukan** untuk mengenali isinya. Analis mendefinisikan pola yang masuk ke **rule engine** untuk membedakan nilai valid dan tidak valid.
> > - Banyak masalah muncul karena variasi penulisan konsep yang sama. Alat parsing mengenali pola-pola itu dan mengubahnya ke **bentuk standar** agar lebih mudah dianalisis.
> > - **Rule-based transformation** memetakan nilai dari format dan pola asal ke representasi target. **Standardization** adalah kasus khusus, yaitu aturan yang menangkap konteks, linguistik, dan idiom yang sudah lazim.
> >
> > ```mermaid
> > flowchart LR
> >     R["Data mentah<br/>'Jl. Ganesha 10' / 'JL GANESHA 10'"] --> P["Parsing<br/>(pola)"] --> ST["Standardization<br/>'Jalan Ganesha 10'"] --> E["Enrichment<br/>+ koordinat, + wilayah"]
> > ```

> [!cornell] #### Summary
>
> **Profiling** mengukur null, rentang, panjang, frekuensi, dan format untuk menemukan masalah, tetapi belum memperbaikinya. **Cleansing** memperbaiki data agar sesuai standar dan sebaiknya dilakukan di sumber atau proses. **Enrichment** menambah atribut seperti timestamp, lineage, geografi, dan demografi. **Parsing** dan **standardization** mengubah variasi penulisan menjadi bentuk standar.

> [!ad-libitum]- Additional Information
>
> #### Contoh Standardisasi Alamat
>
> Di Indonesia, variasi seperti "Jl.", "JL", dan "Jalan" dapat dinormalisasi lewat kamus singkatan. Alat geocoding seperti Nominatim atau Google Geocoding dapat menambahkan koordinat, dengan catatan batas penggunaan dan privasi.
>
> #### Profiling dengan Alat
>
> Pandas (`df.describe()`, `isna().sum()`), **ydata-profiling**, dan **Great Expectations** menyediakan pemeriksaan ini secara otomatis.
>
> #### Proyek Eksplorasi Mandiri
>
> 1. Profilkan dataset publik dengan ydata-profiling dan tulis tiga temuan kualitas yang paling penting.
>
> #### Bacaan Lanjutan
>
> - Olson, J. *Data Quality: The Accuracy Dimension*.
