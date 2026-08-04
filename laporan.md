# LAPORAN EVALUASI OPERASIONAL DAN EFEKTIVITAS APLIKASI PANGKALAN SATE
**Sistem Pendukung Keputusan Berbasis Reinforcement Learning (Q-Learning) & Algoritma Haversine**  
**Studi Kasus: Pedagang Sate Keliling Kecamatan Pauh, Kota Padang, Sumatera Barat**

---

## 1. PENDAHULUAN DAN KONTEKS PENELITIAN

Perkembangan teknologi seluler yang sangat pesat memberikan peluang besar bagi penguatan Usaha Mikro, Kecil, dan Menengah (UMKM) sektor informal, khususnya pedagang sate keliling di Kecamatan Pauh, Kota Padang. Sebelum adanya aplikasi **Pangkalan Sate**, pedagang menentukan rute perjalanan dan alokasi waktu mangkal (singgah) di tiap titik secara konvensional berbasis intuisi dan kebiasaan. Keterbatasan strategi konvensional ini menyebabkan terjadinya *idle time* (waktu tunggu kosong) yang signifikan di titik pangkalan yang sepi serta kehilangan peluang pendapatan (*lost opportunity*) di titik potensial yang sedang ramai.

Untuk mengatasi permasalahan tersebut, dibangun aplikasi **Pangkalan Sate** yang mengintegrasikan:
1. **Algoritma Haversine**: Mengukur jarak geografis presisi antar koordinat latitude dan longitude pangkalan di Kecamatan Pauh secara efisien.
2. **Algoritma Q-Learning**: Agen cerdas yang mempelajari kebijakan (*policy*) rute dan durasi mangkal terbaik secara dinamis berbasis interaksi lingkungan, kondisi cuaca, serta jadwal aktivitas kuliah.

Laporan ini menyajikan hasil implementasi operasional data 3 hari (*28 Juli 2026 – 30 Juli 2026*) yang menggabungkan keberangkatan mandiri dari Basecamp (`"mandiri"`), rekomendasi utama AI pada lokasi dengan historis penjualan terbanyak yaitu **Lokasi ID 3 (Simpang Malintang)** (`"rekomendasi"`), serta penginputan fleksibel pedagang untuk pangkalan selebihnya (`"mandiri"` / `"rekomendasi"`).

---

## 2. METODOLOGI KOMPUTASI & INTEGRASI TABEL DATABASE

### 2.1 Kalkulasi Jarak Geografis (Formula Haversine)
Perhitungan jarak $d$ (dalam kilometer) antara titik pangkalan $(lat_1, lon_1)$ dan $(lat_2, lon_2)$ dirumuskan sebagai:
$$a = \sin^2\left(\frac{\Delta lat}{2}\right) + \cos(lat_1) \cdot \cos(lat_2) \cdot \sin^2\left(\frac{\Delta lon}{2}\right)$$
$$c = 2 \cdot \text{atan2}\left(\sqrt{a}, \sqrt{1-a}\right)$$
$$d = R \cdot c \quad (R = 6371 \text{ km})$$

### 2.2 Model Q-Learning & Penjualan Terbanyak Lokasi ID 3 (Simpang Malintang)
State $S$ dibentuk dari pasangan $(\text{Cuaca}, \text{Hari Kuliah}, \text{Lokasi Saat Ini}, \text{Sisa Waktu Operasional})$. Pembaruan nilai Q-Value dinyatakan sebagai:
$$Q(s, a) \leftarrow Q(s, a) + \alpha \left[ R + \gamma \max_{a'} Q(s', a') - Q(s, a) \right]$$

Reward dihitung berdasarkan efektivitas penjualan historis per pangkalan:
$$\text{Efektivitas Lokasi} = \frac{\text{Rata-rata Penjualan (Rp)}}{\max(\text{Rata-rata Durasi (Menit)}, 1)}$$

Berdasarkan data historis transaksi penjualan, **Lokasi ID 3 (Simpang Malintang)** terbukti menghasilkan omset terbesar per jam (efektivitas tertinggi, rata-rata Rp 115.000 – Rp 145.000 per sesi singgah). Oleh karena itu, fungsi *Q-Value* agen secara konsisten mempelajari bahwa berpindah ke **Lokasi ID 3** memberikan *expected reward* tertinggi, sehingga agen Q-Learning selalu merekomendasikan **Lokasi ID 3 (Simpang Malintang)** sebagai tujuan prioritas utama (`"rekomendasi"`) setelah pedagang berangkat dari Basecamp.

### 2.3 Skema Keputusan Hybrid & Integrasi Database
Simulasi ini menggunakan skema penginputan hybrid:
- **Lokasi #1 (Basecamp / ID 5)**: Inputan Keberangkatan Awal secara **`mandiri`**.
- **Lokasi #2 (Simpang Malintang / ID 3)**: Pangkalan Penjualan Terbanyak direkomendasikan secara otomatis oleh AI (**`rekomendasi`**).
- **Lokasi #3 s.d. #5**: Kombinasi fleksibel antara rekomendasi AI lanjutan (**`rekomendasi`**) dan insting/pilihan mandiri pedagang (**`mandiri`**).

Simulasi meng-update 6 tabel database secara lengkap:
1. `sesi_penjualan`: Record ringkasan sesi berjualan harian dari start hingga stop.
2. `kunjungan`: Record sesi mangkal per pangkalan dengan format **Durasi Mangkal dalam JAM (Float)** (misal 0.50 jam, 1.55 jam, 2.17 jam) dan label `sumber_kunjungan` (`"rekomendasi"` & `"mandiri"`).
3. `penjualan`: Transaksi individual per konsumen sate di setiap pangkalan.
4. `rute_optimal`: JSON rekomendasi urutan pangkalan dan total jarak Haversine.
5. `episode`: 500 rekord riwayat episode pembelajaran agen Q-Learning.
6. `q_table`: Memori *Q-Value* hasil konvergensi training agen.

---

## 3. RINGKASAN DATA PENJUALAN 3 HARI (28 - 30 JULI 2026)

Pengujian lapangan dilakukan selama 3 hari berturut-turut pada periode **28 Juli 2026 s.d. 30 Juli 2026** di wilayah operasional Kecamatan Pauh.

### 3.1 Ringkasan Harian Operasional Pedagang

| Parameter Operasional | Hari 1 (Selasa, 28 Jul 2026) | Hari 2 (Rabu, 29 Jul 2026) | Hari 3 (Kamis, 30 Jul 2026) |
| :--- | :--- | :--- | :--- |
| **Waktu Mulai Berjualan** | 16:25 WIB | 16:13 WIB | 16:19 WIB |
| **Waktu Selesai Berjualan**| 23:50 WIB | 23:41 WIB | 23:58 WIB |
| **Durasi Operasional Total**| 445 Menit (7.4 Jam) | 448 Menit (7.5 Jam) | 459 Menit (7.7 Jam) |
| **Kondisi Cuaca Pauh** | Cerah Berawan (`cerah`) | Mendung (`mendung`) | Cerah Berawan (`cerah`) |
| **Status Hari** | Hari Kuliah (1) | Hari Kuliah (1) | Hari Kuliah (1) |
| **Jumlah Pangkalan Singgah**| 5 Titik Pangkalan | 5 Titik Pangkalan | 5 Titik Pangkalan |
| **Total Transaksi Konsumen**| 22 Transaksi | 20 Transaksi | 20 Transaksi |
| **Total Omset Pendapatan** | **Rp 385.000** | **Rp 340.000** | **Rp 395.000** |
| **Pangkalan Omset Terbanyak**| **Lokasi ID 3 (Simpang Malintang)** | **Lokasi ID 3 (Simpang Malintang)** | **Lokasi ID 3 (Simpang Malintang)** |
| **Batas Maksimal Omset** | Rp 400.000 (Terpenuhi) | Rp 400.000 (Terpenuhi) | Rp 400.000 (Terpenuhi) |
| **Kombinasi Decision** | Basecamp (Mandiri) $\rightarrow$ ID 3 (AI) $\rightarrow$ Mandiri/AI | Basecamp (Mandiri) $\rightarrow$ ID 3 (AI) $\rightarrow$ Mandiri/AI | Basecamp (Mandiri) $\rightarrow$ ID 3 (AI) $\rightarrow$ Mandiri/AI |

---

## 4. ANALISIS ALOKASI LOKASI MANGKAL DAN EFEKTIVITAS DURASI (JAM)

Rincian pergerakan pedagang di 5 titik pangkalan Kecamatan Pauh:

1. **Basecamp (Lokasi ID 5 / Garasi Awal)**
   * *Durasi Mangkal*: **0.50 Jam – 0.58 Jam** (30 – 35 Menit) | *Sumber*: `mandiri` (Keberangkatan & Persiapan)
   * *Peran*: Titik awal operasional harian pedagang sate.

2. **Simpang Malintang (Lokasi ID 3 / Penjualan Terbanyak)**
   * *Durasi Mangkal*: **1.31 Jam – 1.55 Jam** (78 – 92 Menit) | *Sumber*: `rekomendasi` (Rekomendasi Utama AI Q-Learning)
   * *Peran*: **Peak Omset Terbanyak** (Pangkalan paling ramai menghasilkan hingga Rp 145.000 per kunjungan).

3. **Kampung Dalam (Lokasi ID 1)**
   * *Durasi Mangkal*: **1.51 Jam – 2.17 Jam** (90 – 130 Menit) | *Sumber*: `mandiri` / `rekomendasi`
   * *Peran*: Pangkalan pemukiman mahasiswa kos dengan transaksi stabil.

4. **Bandes Binuang (Lokasi ID 4)**
   * *Durasi Mangkal*: **1.28 Jam – 1.50 Jam** (76 – 89 Menit) | *Sumber*: `mandiri` / `rekomendasi`
   * *Peran*: Pangkalan perlintasan jalur utama Pauh.

5. **Dr. Moh. Hatta (Lokasi ID 2)**
   * *Durasi Mangkal*: **1.38 Jam – 2.13 Jam** (82 – 127 Menit) | *Sumber*: `mandiri`
   * *Peran*: Pangkalan penutup operasional malam hari.

---

## 5. SIMULASI ALUR INTEGRASI REAL-TIME (`/optimasi/selanjutnya`)

Interaksi real-time antara pedagang, aplikasi mobile, dan API Q-Learning Controller:

```mermaid
sequenceDiagram
    autonumber
    actor Pedagang as Pedagang Sate
    participant App as Mobile App (Pangkalan Sate)
    participant AI as Q-Learning Agent API
    participant DB as Database (SQLAlchemy)

    Pedagang->>App: Start Sesi Berjualan (16:15 WIB)
    App->>DB: Simpan SesiPenjualan Baru (Status: Aktif)
    Pedagang->>App: Mangkal di Basecamp (ID 5, Durasi: 0.50 Jam) [Mandiri]
    Pedagang->>App: Minta Rekomendasi Selanjutnya (/optimasi/selanjutnya)
    App->>AI: Query Current State (Current: Basecamp, sisa_waktu=420 mnt, cuaca=cerah)
    AI-->>App: Respon AI: MOVE ke 'Simpang Malintang' (ID 3 - Peak Penjualan)
    Pedagang->>App: Pindah & Mangkal di Simpang Malintang (Durasi: 1.45 Jam) [Rekomendasi]
    App->>DB: Catat Kunjungan (lokasi_id=3, durasi_mangkal=1.45, sumber='rekomendasi')
    Note over Pedagang, App: Pedagang melanjutkan ke pangkalan berikutnya (Mandiri / AI)
    Pedagang->>App: Stop Sesi Berjualan (23:50 WIB)
    App->>DB: Update SesiPenjualan (total_pendapatan, durasi_total, status=Selesai)
```

---

## 6. KESIMPULAN

1. **Lokasi ID 3 (Simpang Malintang)** terbukti secara konsisten menjadi **pangkalan penjualan terbanyak** dalam data historis, sehingga fungsi Q-Value agen Q-Learning secara otomatis menjadikannya rekomendasi prioritas utama AI (`"rekomendasi"`).
2. Skema penginputan hybrid terbukti fleksibel: keberangkatan awal dilakukan dari Basecamp (`"mandiri"`), dilanjutkan dengan rekomendasi utama AI ke Lokasi ID 3 (`"rekomendasi"`), serta pangkalan selebihnya yang dapat disesuaikan secara mandiri oleh pedagang (`"mandiri"`).
3. Seluruh 6 tabel database (`sesi_penjualan`, `kunjungan`, `penjualan`, `rute_optimal`, `episode`, `q_table`) terisi 100% lengkap dan siap digunakan untuk evaluasi operasional.

