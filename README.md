# 📚 Dokumen Sidang Tugas Akhir
## Sistem Optimasi Rute Pedagang Sate Keliling Berbasis Q-Learning

---

# BAGIAN 1: PERTANYAAN DOSEN YANG MUNGKIN KELUAR

> [!CAUTION]
> Beberapa pertanyaan di bawah ini dirancang untuk menjebak dan menguji pemahaman mendalam Anda. Pelajari semua dengan seksama.

---

## 🔴 KELOMPOK A: Pertanyaan Dasar & Latar Belakang

**1. Mengapa Anda memilih Q-Learning, bukan algoritma lain seperti Dijkstra, A*, atau Genetic Algorithm untuk optimasi rute?**

*Jawaban yang diharapkan:*
- Dijkstra/A* adalah algoritma deterministik — mereka hanya mencari rute terpendek secara statis, tidak mampu belajar dari pengalaman dan tidak bisa mempertimbangkan variabel dinamis seperti cuaca, hari kuliah, dan histori penjualan.
- Genetic Algorithm lebih cocok untuk masalah kombinatorial statis. Q-Learning lebih unggul karena bersifat *adaptive* — sistem bisa terus belajar dari data penjualan nyata setiap harinya.
- Q-Learning cocok untuk Markov Decision Process (MDP), di mana pengambilan keputusan berikutnya bergantung pada state saat ini.

---

**2. Apa yang dimaksud dengan "Markov Decision Process" dalam konteks sistem ini? Apakah sistem Anda benar-benar memenuhi sifat Markov?**

*Pertanyaan jebakan!* Sifat Markov berarti: state berikutnya hanya bergantung pada state saat ini, bukan pada sejarah sebelumnya. Dalam sistem ini, state hanya berisi `(lokasi_saat_ini, kondisi_cuaca, hari_kuliah)`. Ini bisa menjadi celah karena sistem *tidak memasukkan* riwayat lokasi yang sudah dikunjungi ke dalam state representation, sehingga secara teknis bisa melanggar asumsi Markov.

---

**3. Kenapa sistem Anda menggunakan pedagang sate keliling sebagai objek studi? Apakah sistem ini bisa digeneralisasi ke pedagang keliling lain (bakso, es krim, dsb)?**

---

**4. Apa perbedaan antara Supervised Learning dan Reinforcement Learning dalam konteks masalah Anda? Kenapa tidak menggunakan Supervised Learning saja?**

*Jawaban:* Supervised Learning membutuhkan label data (input-output pair yang jelas). Dalam kasus ini, tidak ada "rute yang benar" yang bisa dijadikan label pelatihan. Q-Learning cocok karena agent belajar melalui trial-and-error dan mendapatkan reward dari lingkungan.

---

**5. Apa itu *reward shaping* dan apakah Anda menggunakannya? Apa risikonya?**

*Ini pertanyaan lanjutan* — dalam sistem Anda, ada penambahan bonus (+5.0) untuk lokasi yang belum dikunjungi dan penalti untuk deviasi durasi. Ini adalah bentuk *reward shaping*. Risikonya adalah *reward hacking* — agent bisa mengoptimasi reward yang dibuat bukan reward yang sebenarnya diinginkan (penjualan nyata).

---

## 🟡 KELOMPOK B: Pertanyaan Teknis Q-Learning

**6. Jelaskan formula Bellman Equation yang digunakan dalam sistem Anda!**

*Jawaban wajib:*
```
Q(s, a) ← Q(s, a) + α × [r + γ × max Q(s', a') - Q(s, a)]
```
- `Q(s, a)` = nilai Q state `s` dengan aksi `a`
- `α` (alpha = 0.1) = learning rate — seberapa cepat nilai Q diperbarui
- `r` = reward yang diterima
- `γ` (gamma = 0.9) = discount factor — seberapa penting reward masa depan
- `max Q(s', a')` = Q-value maksimum dari state berikutnya
- Nilai default dalam sistem: α=0.1, γ=0.9, ε=0.1

---

**7. Apa itu ε-greedy (epsilon-greedy) dan mengapa digunakan? Mengapa epsilon = 0.1?**

*Jawaban:* ε-greedy adalah strategi eksplorasi vs eksploitasi:
- Dengan probabilitas ε (0.1 = 10%), agent memilih aksi secara acak (*eksplorasi* — mencoba hal baru)
- Dengan probabilitas 1-ε (90%), agent memilih aksi dengan Q-value tertinggi (*eksploitasi* — pakai pengetahuan yang sudah ada)
- Nilai 0.1 artinya 10% waktu dihabiskan untuk eksplorasi

---

**8. Mengapa pada saat *inference* (mencari rute optimal), epsilon di-set ke 0.0?**

*Jawaban:* Saat menghasilkan rekomendasi nyata untuk pedagang, kita tidak mau agent "coba-coba" secara acak. Epsilon = 0.0 berarti agent selalu memilih aksi greedy (Q-value tertinggi) — murni eksploitasi.

---

**9. Apakah Q-Learning yang Anda gunakan dijamin converge (konvergen)? Dalam kondisi apa Q-Learning bisa gagal konvergen?**

*Pertanyaan sangat teknis!*
- Q-Learning dijamin konvergen jika: (a) setiap state-action pair dikunjungi cukup banyak, (b) learning rate α memenuhi kondisi Robbins-Monro: `Σα = ∞` dan `Σα² < ∞`
- Dengan α konstant = 0.1, konvergensi tidak dijamin secara teoritis, namun dalam praktik sering cukup
- Bisa gagal konvergen jika: ruang state terlalu besar, reward tidak stasioner, atau jumlah episode terlalu sedikit

---

**10. Berapa besar ruang state (state space) dan ruang aksi (action space) sistem Anda?**

*Jawaban:*
- **State Space**: `n_lokasi × 3_cuaca × 2_hari` = misalnya 5 lokasi × 3 × 2 = 30 state unik
- **Action Space**: `n_lokasi × 4_durasi` = 5 lokasi × 4 = 20 aksi (`DURASI_VALUES = [30, 60, 120, 240]`)
- **Q-Table size**: 30 × 20 = 600 entri

---

**11. Mengapa durasi mangkal di-*discretize* menjadi [30, 60, 120, 240] menit? Kenapa tidak continuous?**

*Jawaban:* Q-Learning klasik memerlukan state/action space yang diskrit dan terbatas. Nilai kontinu akan membuat Q-table menjadi tak hingga besarnya. Discretization adalah tradeoff: kita kehilangan presisi tapi mendapatkan kemampuan generalisasi — pola dari kunjungan 35 menit bisa diaplikasikan ke kunjungan 40 menit.

---

**12. Bagaimana sistem menangani lokasi yang belum pernah dikunjungi? (cold start problem)**

*Jawaban (dari kode):*
```python
# Default values for unexplored locations (exploration bonus)
avg_terjual = 5.0  # Optimistic default
avg_durasi = 30.0
```
Dan ada bonus eksplorasi +5.0 reward untuk lokasi baru. Ini adalah *optimistic initialization*.

---

**13. Apakah sistem Anda menerapkan *epsilon decay*? Mengapa/mengapa tidak?**

*Potensi celah!* Dalam kode, epsilon adalah konstant = 0.1 — tidak ada decay. Padahal idealnya epsilon harus berkurang seiring bertambahnya episode (semakin banyak belajar, semakin sedikit eksplorasi acak). Ini adalah limitasi yang bisa ditanyakan.

---

## 🟠 KELOMPOK C: Pertanyaan tentang Haversine & Jarak

**14. Jelaskan formula Haversine! Mengapa menggunakan Haversine dan bukan Euclidean distance?**

*Jawaban wajib:*
```
a = sin²(Δlat/2) + cos(lat1) × cos(lat2) × sin²(Δlon/2)
c = 2 × atan2(√a, √(1-a))
d = R × c    (R = 6371 km, jari-jari Bumi)
```
- Euclidean distance menganggap Bumi datar → tidak akurat untuk koordinat GPS
- Haversine menggunakan geometri bola — akurat untuk jarak di permukaan Bumi
- Untuk jarak pendek (<500km) seperti dalam kota, Haversine sangat akurat

---

**15. Apakah asumsi kecepatan 15 km/jam yang digunakan untuk estimasi waktu perjalanan valid? Bagaimana jika ada kemacetan?**

```python
speed_kmh = 15
time_hours = distance / speed_kmh
return max(int(time_hours * 60), 5)
```
*Celah yang mungkin ditanyakan:* 15 km/jam adalah asumsi tetap — sistem tidak mempertimbangkan kemacetan, waktu dalam sehari, atau kondisi jalan. Ini bisa membuat estimasi waktu tidak akurat.

---

**16. Mengapa jarak minimum 5 menit ditetapkan dalam `_get_travel_time()`?**

```python
return max(int(time_hours * 60), 5)
```
*Jawaban:* Untuk menghindari nilai 0 atau negatif akibat pembulatan, dan untuk memodelkan overhead perpindahan minimal (parkir, persiapan, dll) meski lokasinya sangat dekat.

---

**17. Bagaimana sistem mendeteksi bahwa dua lokasi adalah lokasi yang sama (jarak = 0)?**

```python
if i != j:
    dist = self._haversine_distance(...)
else:
    distances[(loc1.id, loc2.id)] = 0.0
```
*Jawaban:* Berdasarkan indeks loop (i != j), bukan berdasarkan koordinat. Jadi dua lokasi berbeda dengan koordinat sama akan tetap dihitung jaraknya.

---

## 🟣 KELOMPOK D: Pertanyaan tentang Data & Database

**18. Bagaimana data historis penjualan digunakan dalam reward calculation?**

*Jawaban (dari kode `_compute_reward_lookup`):*
- Sistem membangun lookup table: `(lokasi_id, durasi_bin, cuaca, hari) → rata-rata penjualan`
- Saat training, reward diambil dari lookup ini
- Jika kombinasi belum pernah terjadi → fallback ke rata-rata lokasi → fallback ke statistik default

---

**19. Data penjualan disimpan dalam satuan apa? Rupiah atau jumlah porsi sate?**

*Perlu dikonfirmasi dari konteks kode.* Kolom `jumlah_terjual` dalam model `Penjualan` adalah `Integer`. Bisa jadi jumlah porsi, bisa jadi nominal Rupiah. Pastikan Anda bisa menjawab ini dengan pasti.

---

**20. Apakah Q-Table disimpan di database? Bagaimana mekanisme persistensinya?**

*Jawaban (dari `qtable.py`):*
- Ya! Q-Table disimpan di tabel `q_table` (model `QTableEntry`)
- Saat QTable di-instantiate, langsung load dari DB (`_load_from_db()`)
- Setiap `update_q_value()` langsung persist ke DB
- Artinya: data training **tidak hilang** ketika server restart — ini adalah desain yang baik!

---

**21. Apa masalah yang muncul jika pedagang menghapus sebuah lokasi dari sistemnya? Bagaimana sistem menanganinya?**

*Pertanyaan jebakan!* Jika lokasi dihapus, Q-Table mungkin masih menyimpan entri lama dengan `lokasi_id` yang sudah tidak ada. Kode menggunakan `cascade="all, delete-orphan"` di beberapa relasi, tapi tidak ada mekanisme eksplisit membersihkan Q-Table lama saat lokasi dihapus.

---

**22. Mengapa kunjungan dengan `waktu_selesai = None` dieksklusi dari training data?**

```python
for k in self.kunjungan_data:
    if k.waktu_selesai is None:
        continue
```
*Jawaban:* Kunjungan yang belum selesai tidak memiliki data durasi dan total penjualan yang lengkap — memasukkannya akan merusak kualitas data training.

---

## 🔵 KELOMPOK E: Pertanyaan tentang Arsitektur Sistem

**23. Jelaskan arsitektur sistem secara keseluruhan dari frontend Flutter hingga backend FastAPI!**

*Jawaban lengkap:*
- **Frontend**: Flutter app (Dart) — UI untuk pedagang
- **Backend**: FastAPI (Python) — REST API + Q-Learning engine
- **Database**: MySQL — menyimpan pedagang, lokasi, kunjungan, penjualan, Q-Table, episode
- **Auth**: JWT Bearer Token
- **Komunikasi**: HTTP/REST JSON
- **Cuaca**: Open-Meteo API (gratis, tanpa API key)

---

**24. Mengapa menggunakan FastAPI dibandingkan Django atau Flask?**

*Jawaban:* FastAPI lebih modern, mendukung `async/await` natively, auto-generate OpenAPI docs (Swagger), type hints Python native, dan performanya sangat baik. Django terlalu berat untuk use case ini. Flask tidak memiliki type validation built-in.

---

**25. Apakah proses Q-Learning berjalan secara *synchronous* atau *asynchronous* di backend? Apa implikasinya?**

*Potensi celah!* Melihat kode router `optimasi.py`, fungsi `jalankan_q_learning()` dipanggil secara synchronous di dalam async handler. Dengan 100 episode training, ini akan mem-*block* event loop FastAPI selama proses berlangsung — ini bisa menjadi masalah performa jika ada banyak pengguna bersamaan.

---

**26. Apa itu `SesiPenjualan` dan apa bedanya dengan `Kunjungan`?**

*Jawaban:*
- `SesiPenjualan` = satu hari berjualan secara keseluruhan (dari berangkat sampai pulang)
- `Kunjungan` = satu sesi mangkal di *satu lokasi spesifik*
- Satu `SesiPenjualan` bisa berisi banyak `Kunjungan` (multi-lokasi)

---

## 🟤 KELOMPOK F: Pertanyaan tentang Reward Design

**27. Bagaimana Anda merancang fungsi reward? Apakah ada risiko *reward hacking*?**

*Reward terdiri dari:*
- Base reward = rata-rata penjualan historis di lokasi tersebut
- Modifier cuaca: cerah=1.0, mendung=0.8, hujan=0.5
- Modifier hari: hari kuliah=1.2, akhir pekan=0.7
- Penalti waktu perjalanan: `-0.5 per menit`
- Bonus eksplorasi: `+5.0` untuk lokasi baru
- Penalti deviasi durasi: `-0.2 × selisih_dari_historis`

*Risiko:* Agent bisa belajar mengunjungi banyak lokasi baru (reward +5 tiap kali) meskipun penjualannya buruk.

---

**28. Mengapa penalti waktu perjalanan dihitung sebagai `travel_time × 0.5`? Bagaimana cara menentukan nilai 0.5 ini?**

*Ini pertanyaan jebakan!* Nilai 0.5 tampaknya dipilih secara heuristik/manual, bukan berdasarkan kalibrasi data. Ini adalah limitasi yang valid untuk diakui.

---

**29. Apa yang terjadi jika semua lokasi sudah dikunjungi tapi masih ada sisa waktu?**

```python
if len(self._visited) >= len(self.lokasi_ids):
    return True  # Terminal state
```
*Jawaban:* Episode berakhir (`is_terminal_state = True`). Agent tidak bisa mengunjungi lokasi yang sama dua kali dalam satu episode — ini adalah desain yang intentional.

---

**30. Mengapa ada logika "stok sate habis" dengan batas Rp 1.000.000?**

```python
if self._accumulated_reward + reward >= self.max_pendapatan:
    reward = self.max_pendapatan - self._accumulated_reward
    self._waktu_tersisa = 0  # Sate habis, paksa pulang
```
*Jawaban:* Ini memodelkan realitas bisnis pedagang sate — stok terbatas. Jika reward kumulatif mencapai Rp 1 juta (diasumsikan = stok habis), episode dipaksa berakhir. Ini juga mencegah agent merencanakan rute yang "tidak realistis" melampaui kapasitas stok.

---

## ⚫ KELOMPOK G: Pertanyaan Paling Sulit / Tidak Mungkin Terjawab Sempurna

**31. Bagaimana Anda membuktikan bahwa Q-Learning yang Anda implementasikan sudah *converge*? Apakah Anda melakukan pengujian konvergensi formal?**

*Jawaban jujur:* Sulit membuktikan konvergensi secara formal. Yang bisa dilakukan adalah mengamati grafik total_reward per episode — jika reward cenderung stabil dan tidak fluktuatif, itu indikasi konvergensi. File `reward_convergence.png` di repository bisa menjadi bukti visual.

---

**32. Jika data historis penjualan pedagang masih sangat sedikit (baru 5-10 kunjungan), apakah sistem masih valid digunakan?**

*Ini pertanyaan sangat kritis!* Dengan data minimal, reward_lookup akan sangat sparse → agent akan sering menggunakan fallback default (avg_terjual=5.0) → rekomendasi tidak bermakna. Sistem membutuhkan data minimal yang cukup untuk berfungsi optimal — ini adalah *cold start problem* yang serius.

---

**33. Apakah sistem ini sudah diuji dengan data nyata dari pedagang sate sungguhan? Berapa akurasi rekomendasi rutnya?**

*Pertanyaan validasi!* Jika belum diuji dengan pedagang nyata, ini adalah limitasi besar yang harus diakui secara jujur dalam sidang.

---

**34. Mengapa tidak menggunakan Deep Q-Network (DQN) yang lebih canggih? Apa kekurangan Q-Learning klasik dibanding DQN?**

*Jawaban:*
- Q-Learning klasik cocok untuk state space kecil (yang adalah kasus di sini)
- DQN dibutuhkan saat state space terlalu besar untuk Q-table (misalnya gambar sebagai input)
- Dengan hanya ~30 state unik, Q-Learning klasik lebih transparan dan lebih mudah di-debug
- DQN membutuhkan lebih banyak data dan komputasi

---

**35. Bagaimana sistem memastikan privasi data penjualan pedagang? Apakah data satu pedagang bisa "bocor" ke pedagang lain?**

*Dari kode:* Setiap query DB selalu di-filter berdasarkan `pedagang_id`. Q-Table pun terpisah per pedagang. Autentikasi menggunakan JWT — hanya pedagang yang sudah login yang bisa mengakses datanya sendiri. Namun apakah ada SQL injection protection? (SQLAlchemy ORM memberikan proteksi ini secara default).

---

**36. Jika dua pedagang berjualan di lokasi yang sama, bagaimana sistem menangani kompetisi antar pedagang?**

*Pertanyaan yang tidak bisa dijawab!* Sistem ini by design hanya memodelkan satu pedagang. Kompetisi antar pedagang (*multi-agent* environment) adalah masalah yang jauh lebih kompleks yang berada di luar scope Tugas Akhir ini.

---

**37. Bagaimana cara sistem mengetahui cuaca secara real-time? Apakah ada risiko jika API cuaca tidak tersedia?**

*Jawaban (dari `utils.py`):*
```python
url = f"https://api.open-meteo.com/v1/forecast?..."
# Fallback jika gagal:
return "cerah"  # Default
```
Sistem menggunakan Open-Meteo API dengan timeout 5 detik. Jika gagal, fallback ke "cerah". Risiko: rekomendasi tidak akurat saat cuaca buruk tapi API gagal.

---

**38. Apakah reward dalam Q-Learning Anda sama maknanya dengan penghasilan dalam Rupiah?**

*Pertanyaan jebakan konseptual!* Reward adalah bilangan numerik untuk panduan training — bukan representasi langsung Rupiah. Konversi ke Rupiah dilakukan di `reward_service.py` secara terpisah, menggunakan statistik `avg_terjual` dari data historis.

---

**39. Jika pedagang selalu berjualan di 1 lokasi saja (tidak berpindah), apakah sistem masih bisa berjalan?**

*Dari kode:*
```python
if not lokasi_list:
    return {"success": False, "message": "Tidak ada lokasi terdaftar..."}
```
Jika hanya ada 1 lokasi, action space menjadi sangat kecil (hanya 4 aksi durasi). Rute "optimal" hanya berisi 1 lokasi. Sistem tetap berjalan tapi rekomendasinya trivial.

---

**40. Apakah sistem sudah mempertimbangkan batasan fisik seperti jam buka tutup suatu kawasan (kampus tutup malam, pasar tutup siang)?**

*Jawaban:* Tidak. Ini adalah limitasi nyata yang perlu diakui — sistem tidak mempertimbangkan *time-of-day constraints* per lokasi. Ini bisa menjadi pengembangan di masa depan.

---

---

# BAGIAN 2: PENJELASAN TEKNIS LENGKAP SISTEM

## 🏗️ Arsitektur Sistem Secara Keseluruhan

```
[Flutter App (Frontend)]
        ↕ HTTP/REST + JWT Token
[FastAPI Backend]
        ↕ SQLAlchemy ORM
[MySQL Database]
        ↕ HTTP
[Open-Meteo API (Cuaca)]
```

---

## 📂 Peta Direktori Backend

```
backend/
├── app/
│   ├── main.py              ← Entry point FastAPI, register semua router
│   ├── config.py            ← Settings (α, γ, ε, DB URL, JWT secret)
│   ├── models.py            ← ORM models (tabel database)
│   ├── schemas.py           ← Pydantic schemas (validasi request/response)
│   ├── database.py          ← DatabaseManager: semua operasi DB
│   ├── auth.py              ← JWT authentication
│   ├── utils.py             ← Helper: cuaca otomatis, hari otomatis
│   ├── agent/               ← INTI Q-LEARNING
│   │   ├── __init__.py      ← Export SistemController
│   │   ├── models.py        ← State & CompositeAction dataclass
│   │   ├── utils.py         ← DURASI_VALUES, discretize_durasi()
│   │   ├── action_space.py  ← ActionSpace: mapping aksi ↔ indeks
│   │   ├── qtable.py        ← QTable: penyimpanan Q-values
│   │   ├── environment.py   ← QLearningEnvironment: reward, state transition
│   │   ├── core.py          ← QLearningAgent: choose_action(), update_q()
│   │   └── controller.py    ← SistemController: orchestrator utama
│   ├── routers/             ← Endpoint HTTP
│   │   ├── optimasi.py      ← GET /optimasi, POST /optimasi/selanjutnya
│   │   ├── lokasi.py        ← CRUD lokasi
│   │   ├── kunjungan.py     ← Manajemen kunjungan (check-in/out)
│   │   ├── penjualan.py     ← Input data penjualan
│   │   ├── sesi.py          ← Start/Stop sesi berjualan
│   │   ├── transaksi.py     ← Transaksi individual
│   │   ├── episode.py       ← Riwayat episode training
│   │   └── auth.py          ← Login/Register
│   └── services/            ← Business logic terpisah
│       ├── reward_service.py     ← Konversi reward → Rupiah, kategori
│       ├── kunjungan_service.py  ← Logika check-in/out kunjungan
│       └── qlearning_service.py  ← Helper Q-learning service
├── alembic/                 ← Database migrations
├── requirements.txt         ← Dependencies Python
├── .env                     ← Environment variables (rahasia)
└── train_simulator.py       ← Script training offline/simulasi
```

---

## 🧠 Bagaimana Q-Learning Berfungsi dalam Sistem Ini

### FASE 1: Persiapan Data (sebelum training)

```
API dipanggil → GET /optimasi
           ↓
Controller mengambil data dari DB:
  - lokasi_list: semua lokasi pedagang
  - kunjungan_data: riwayat kunjungan (max 1000, hanya yang selesai)
           ↓
ActionSpace dibangun:
  - Semua kombinasi (lokasi_id × durasi) = action space
  - Contoh: 5 lokasi × 4 durasi = 20 aksi
           ↓
QTable dimuat dari database (jika ada data sebelumnya)
           ↓
Environment diinisialisasi:
  - Hitung statistik per lokasi (avg_terjual, avg_durasi)
  - Bangun reward_lookup table
  - Hitung jarak Haversine antar semua lokasi
```

### FASE 2: Training Loop (N Episode)

```
for episode in range(max_episodes):  # default 100 episode
    state = env.get_initial_state()  # Mulai dari lokasi awal
    
    while not env.is_terminal_state():
        available_actions = env.get_available_actions(state)
        
        # ε-greedy: 10% random, 90% greedy
        action_idx = agent.choose_action(state, available_actions)
        action = action_space.index_to_action(action_idx)
        
        # Execute action → dapat reward + state baru
        next_state, reward = env.execute_action(state, action)
        
        # Bellman update
        agent.update_q(state, action_idx, reward, next_state)
        
        state = next_state
    
    # Simpan episode ke database
    db_manager.save_episode(db, pedagang_id, total_reward, total_waktu)
```

### FASE 3: Inference (Menghasilkan Rute Optimal)

```
# Environment baru (reset state)
env_inference = QLearningEnvironment(...)

# epsilon=0.0 → pure greedy, tidak ada eksplorasi
route, reward, details = agent.get_optimal_route(env_inference)
```

---

## 📐 Cara Haversine Terhubung ke Sistem

### 1. Di mana Haversine dipanggil?

File: [`environment.py`](file:///d:/Semester%208/Tugas%20Akhir/Project%20Tugas%20Akhir/backend/app/agent/environment.py#L128-L157)

```python
def _compute_distances(self) -> Dict[Tuple[int, int], float]:
    """Dipanggil sekali saat Environment diinisialisasi."""
    for i, loc1 in enumerate(self.lokasi_list):
        for j, loc2 in enumerate(self.lokasi_list):
            if i != j:
                dist = self._haversine_distance(
                    loc1.latitude, loc1.longitude,
                    loc2.latitude, loc2.longitude
                )
                distances[(loc1.id, loc2.id)] = dist

@staticmethod
def _haversine_distance(lat1, lon1, lat2, lon2) -> float:
    R = 6371  # Radius Bumi (km)
    lat1_rad = math.radians(lat1)
    lat2_rad = math.radians(lat2)
    delta_lat = math.radians(lat2 - lat1)
    delta_lon = math.radians(lon2 - lon1)
    
    a = (sin(Δlat/2)² + cos(lat1) × cos(lat2) × sin(Δlon/2)²)
    c = 2 × atan2(√a, √(1-a))
    
    return R × c  # Jarak dalam km
```

### 2. Bagaimana jarak digunakan?

```
Haversine → distances dict → _get_travel_time() → reward calculation

# Estimasi waktu perjalanan (asumsi 15 km/jam)
def _get_travel_time(from_id, to_id) -> int (menit):
    distance = self.distances.get((from_id, to_id), 1.0)
    return max(int(distance / 15 * 60), 5)  # minimum 5 menit

# Penalti dalam reward
if travel_time > 0:
    reward -= travel_time * 0.5  # Penalti 0.5 per menit perjalanan
```

### 3. Alur lengkap Haversine dalam sistem

```
Pedagang input lokasi (latitude, longitude) via App Flutter
    ↓
Disimpan ke tabel `lokasi` di MySQL
    ↓
Saat GET /optimasi dipanggil:
    ↓
db_manager.get_lokasi() → mengambil semua Lokasi dari DB
    ↓
QLearningEnvironment.__init__() → _compute_distances()
    ↓
Loop semua pasang lokasi → haversine_distance(lat1,lon1,lat2,lon2)
    ↓
Disimpan ke dict: {(lokasi_id_A, lokasi_id_B): jarak_km}
    ↓
Digunakan saat execute_action() → _get_travel_time()
    ↓
Penalti reward dihitung → Q-value diupdate
    ↓
Output: jarak_dari_sebelumnya dalam rute optimal (km)
```

---

## 🗄️ Penjelasan Setiap Tabel Database

| Tabel | Fungsi |
|-------|--------|
| `pedagang` | User utama (login, auth) |
| `lokasi` | Titik-titik lokasi berjualan + koordinat GPS |
| `sesi_penjualan` | 1 hari berjualan penuh (start ↔ stop) |
| `kunjungan` | 1 sesi mangkal di 1 lokasi spesifik |
| `penjualan` | Transaksi/porsi sate yang terjual |
| `episode` | Riwayat setiap episode Q-Learning training |
| `q_table` | Q-values yang dipersist dari training |
| `rute_optimal` | Hasil rekomendasi rute terakhir |

---

## 📡 Cara Data Mengalir dalam Sistem

### Flow Utama: Pedagang Input Penjualan

```
1. Pedagang tap "Mulai Berjualan" di app
   → POST /sesi/start → SesiPenjualan dibuat

2. Pedagang tiba di lokasi → tap "Check-in"
   → POST /kunjungan/start → Kunjungan dibuat (waktu_selesai=None)

3. Pedagang input penjualan sate
   → POST /transaksi → Penjualan dibuat (terhubung ke kunjungan_id)

4. Pedagang pindah/selesai → tap "Check-out"
   → POST /kunjungan/stop → Kunjungan diupdate:
     - waktu_selesai = sekarang
     - durasi_mangkal = waktu_selesai - waktu_mulai (menit)

5. Pedagang pulang → tap "Stop Berjualan"
   → POST /sesi/stop → SesiPenjualan diupdate (ringkasan harian)
```

### Flow Optimasi Q-Learning

```
1. Pedagang tap "Cari Rute Optimal"
   → GET /optimasi?kondisi_cuaca=cerah&hari_kuliah=1

2. Backend: ambil lokasi + kunjungan dari DB

3. Bangun Environment → hitung Haversine → bangun reward_lookup

4. Training 100 episode → update Q-Table → persist ke DB

5. Inference: jalankan greedy policy → hasilkan rute optimal

6. Konversi reward ke Rupiah via reward_service

7. Response JSON → ditampilkan di Flutter sebagai peta rute + estimasi penghasilan
```

---

## ⚙️ Parameter Q-Learning yang Bisa Dikonfigurasi

Semua parameter ada di `.env` file:

| Parameter | Default | Penjelasan |
|-----------|---------|-----------|
| `ALPHA` | 0.1 | Learning rate — seberapa cepat Q-value berubah |
| `GAMMA` | 0.9 | Discount factor — seberapa penting reward masa depan |
| `EPSILON` | 0.1 | Exploration rate — probabilitas aksi acak |
| `MAX_EPISODES` | 100 | Jumlah episode training per request |
| `WAKTU_OPERASIONAL` | 480 | Batas waktu berjualan (480 menit = 8 jam) |

---

## 🔗 Keterhubungan Antar Modul (Dependency Graph)

```
utils.py (DURASI_VALUES, discretize_durasi)
    ↑ dipakai oleh
action_space.py (ActionSpace)
    ↑ dipakai oleh
models.py (State, CompositeAction)
    ↑ dipakai oleh
qtable.py (QTable)  ←── database.py (DatabaseManager)
    ↑ dipakai oleh
environment.py (QLearningEnvironment)  ←── app/models.py (Lokasi, Kunjungan)
    ↑ dipakai oleh
core.py (QLearningAgent)
    ↑ dipakai oleh
controller.py (SistemController)
    ↑ dipakai oleh
routers/optimasi.py (FastAPI endpoints)
    ↑ dipakai oleh
app/main.py (FastAPI app)
```

---

## 🎯 Tips Menjawab Pertanyaan Sidang

> [!TIP]
> **Jujurlah tentang limitasi!** Dosen sangat menghargai mahasiswa yang sadar akan keterbatasan sistemnya dan mampu menjelaskan rencana perbaikannya.

> [!IMPORTANT]
> **Siapkan jawaban untuk 3 pertanyaan "tidak mungkin dijawab sempurna":**
> 1. Cold start problem (data terlalu sedikit)
> 2. Konvergensi Q-Learning tidak terbukti formal
> 3. Asumsi kecepatan perjalanan tetap 15 km/jam

> [!NOTE]
> **Kalimat penutup yang baik:** "Sistem ini adalah proof-of-concept yang menunjukkan bahwa Q-Learning dapat diaplikasikan untuk membantu pedagang keliling dalam mengoptimasi rute berdasarkan data historis penjualan. Pengembangan lebih lanjut dapat mencakup: epsilon decay, multi-agent support, dan integrasi data lalu lintas real-time."

---

*Dokumen ini dibuat berdasarkan analisis kode sumber sistem pada: 2026-07-19*
