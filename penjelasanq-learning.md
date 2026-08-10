# ALUR KERJA TERPERINCI ALGORITMA Q-LEARNING
**Sistem Pendukung Keputusan Optimasi Alokasi & Prioritas Waktu Singgah Pedagang Sate Keliling**  
*Studi Kasus: Kecamatan Pauh, Kota Padang*

---

## 📌 Ringkasan Arsitektur File Q-Learning

Algoritma Q-Learning pada aplikasi ini diorganisir secara modular di dalam folder [backend/app/agent/](file:///d:/Semester%208/Tugas%20Akhir/Project%20Tugas%20Akhir/backend/app/agent). Berikut adalah pemetaan file utama dan perannya:

| File | Path Absolut | Peran / Fungsi Utama |
| :--- | :--- | :--- |
| **Router (Entry Point)** | [optimasi.py](file:///d:/Semester%208/Tugas%20Akhir/Project%20Tugas%20Akhir/backend/app/routers/optimasi.py) | Menerima request HTTP dari Flutter / Client dan memicu alur Q-Learning. |
| **System Controller** | [controller.py](file:///d:/Semester%208/Tugas%20Akhir/Project%20Tugas%20Akhir/backend/app/agent/controller.py) | Mengkoordinasikan siklus hidup training, ekstraksi rute optimal, dan simulasi *real-time*. |
| **Data Models** | [models.py](file:///d:/Semester%208/Tugas%20Akhir/Project%20Tugas%20Akhir/backend/app/agent/models.py) | Definisi struktur data immutable `State` dan `CompositeAction`. |
| **Action Space** | [action_space.py](file:///d:/Semester%208/Tugas%20Akhir/Project%20Tugas%20Akhir/backend/app/agent/action_space.py) | Memetakan kombinasi (Lokasi Tujuan + Durasi Mangkal) ke indeks integer. |
| **Environment** | [environment.py](file:///d:/Semester%208/Tugas%20Akhir/Project%20Tugas%20Akhir/backend/app/agent/environment.py) | Simulasi fisik lingkungan (Haversine distance, kalkulasi reward, penalti cuaca & durasi). |
| **Q-Table Memory** | [qtable.py](file:///d:/Semester%208/Tugas%20Akhir/Project%20Tugas%20Akhir/backend/app/agent/qtable.py) | Penyimpanan matriks $Q(s,a)$ di memori dan sinkronisasi ke MySQL database. |
| **Core Agent** | [core.py](file:///d:/Semester%208/Tugas%20Akhir/Project%20Tugas%20Akhir/backend/app/agent/core.py) | Implementasi strategi $\epsilon$-greedy, Bellman Update Equation, dan ekstraksi rute greedy. |
| **Offline Simulator** | [train_simulator.py](file:///d:/Semester%208/Tugas%20Akhir/Project%20Tugas%20Akhir/backend/train_simulator.py) | Script training cepat in-memory hingga 5.000 episode untuk membangkitkan grafik konvergensi. |

---

## 🔄 Diagram Sequence Alur Eksekusi End-to-End

```mermaid
sequenceDiagram
    autonumber
    actor MobileApp as Aplikasi Flutter / Client
    participant Router as optimasi.py (Router)
    participant Controller as SistemController (controller.py)
    participant ActionSpace as ActionSpace (action_space.py)
    participant QTable as QTable (qtable.py)
    participant Env as QLearningEnvironment (environment.py)
    participant Agent as QLearningAgent (core.py)
    participant DB as Database (MySQL via SQLAlchemy)

    MobileApp->>Router: GET /optimasi (cuaca, hari_kuliah, max_episodes)
    Router->>Controller: controller.jalankan_q_learning(...)
    
    Note over Controller, ActionSpace: 1. Inisialisasi Komponen Agen & Lingkungan
    Controller->>DB: Fetch lokasi_list & kunjungan_historis
    Controller->>ActionSpace: ActionSpace(lokasi_ids)
    Controller->>QTable: QTable(db, pedagang_id) -> Load Q-Value eksis dari DB
    Controller->>Agent: QLearningAgent(q_table, action_space)
    Controller->>Env: QLearningEnvironment(lokasi_list, kunjungan_data, cuaca, hari)

    Note over Controller, Agent: 2. Looping Episode Training (misal: 100 s.d. 5000 episode)
    loop Setiap Episode (range max_episodes)
        Controller->>Env: get_initial_state()
        loop Sampai Terminal State / Sisa Waktu Habis
            Controller->>Env: get_available_actions(state)
            Controller->>Agent: choose_action(state, available_actions)
            Agent-->>Controller: Return action_idx (Epsilon-Greedy)
            Controller->>Env: execute_action(state, action)
            Env-->>Controller: Return (next_state, reward)
            Controller->>Agent: update_q(state, action_idx, reward, next_state)
            Agent->>QTable: update_q_value(state, action_idx, new_q)
        end
        Controller->>DB: save_episode(total_reward, total_waktu)
    end

    Note over Controller, Agent: 3. Ekstraksi Rute Optimal (Inference Mode / Epsilon = 0.0)
    Controller->>Agent: get_optimal_route(env_inference)
    Agent-->>Controller: Return (route, total_reward, durasi_per_lokasi)
    Controller->>DB: save_rute_optimal(...)
    Controller-->>Router: Return JSON Result
    Router-->>MobileApp: Response Optimasi (Rute, Durasi, Perkiraan Omset)
```

---

## 🛠️ Detail Alur Kerja File demi File (Dimulai sampai Selesai)

### Tahap 1: Inisiasi Panggilan API (*Entry Point*)
* **File:** [app/routers/optimasi.py](file:///d:/Semester%208/Tugas%20Akhir/Project%20Tugas%20Akhir/backend/app/routers/optimasi.py#L17-L58)
* **Baris Kode:** `L17` - `L58`
* **Proses:**
  1. Pengguna membuka halaman optimasi di aplikasi mobile atau memicu HTTP GET `/optimasi`.
  2. Router menerima parameter opsional seperti `kondisi_cuaca` (cerah/mendung/hujan), `hari_kuliah` (1/0), dan `max_episodes`. Jika parameter `cuaca` atau `hari` kosong, helper `get_cuaca_otomatis()` dan `get_hari_otomatis()` di baris `L44-L47` akan mendeteksi cuaca dan hari secara otomatis.
  3. Router menginstansiasi `SistemController(db, db_manager, pedagang.id)` dan memanggil fungsi utama `controller.jalankan_q_learning()`.

---

### Tahap 2: Inisialisasi Komponen & Data State
* **File:** [app/agent/controller.py](file:///d:/Semester%208/Tugas%20Akhir/Project%20Tugas%20Akhir/backend/app/agent/controller.py#L32-L80) & [app/agent/models.py](file:///d:/Semester%208/Tugas%20Akhir/Project%20Tugas%20Akhir/backend/app/agent/models.py#L9-L53)
* **Baris Kode:** [controller.py: L32-L80](file:///d:/Semester%208/Tugas%20Akhir/Project%20Tugas%20Akhir/backend/app/agent/controller.py#L32-L80)
* **Proses:**
  1. **Mengambil Data Historis:** `db_manager.get_lokasi()` memuat daftar pangkalan sate, dan `db_manager.get_kunjungan_list()` mengambil riwayat transaksi singgah sebelumnya.
  2. **Membentuk Action Space:** [action_space.py](file:///d:/Semester%208/Tugas%20Akhir/Project%20Tugas%20Akhir/backend/app/agent/action_space.py#L26-L31) membentuk seluruh kombinasi aksi `CompositeAction(lokasi_tujuan, durasi_mangkal)`. Jika ada $N$ lokasi dan 4 pilihan durasi (15, 30, 45, 60 menit), total pasangan aksi adalah $N \times 4$.
  3. **Memuat Q-Table Memory:** [qtable.py](file:///d:/Semester%208/Tugas%20Akhir/Project%20Tugas%20Akhir/backend/app/agent/qtable.py#L27-L36) membaca entri $Q(s,a)$ yang sudah pernah tersimpan di database MySQL untuk pedagang terkait, agar pembelajaran bersambung (*incremental learning*).
  4. **Konstruksi State:** [models.py: State](file:///d:/Semester%208/Tugas%20Akhir/Project%20Tugas%20Akhir/backend/app/agent/models.py#L9-L30) mengkapsulasi state ke dalam format tuple `(lokasi_saat_ini, kondisi_cuaca, hari_kuliah)` yang dikonversi menjadi string JSON unik via `to_key()` sebagai *lookup key* pada Q-Table.

---

### Tahap 3: Siklus Pembelajaran Agen (*Training Loop*)
* **File:** [app/agent/controller.py](file:///d:/Semester%208/Tugas%20Akhir/Project%20Tugas%20Akhir/backend/app/agent/controller.py#L81-L110), [app/agent/core.py](file:///d:/Semester%208/Tugas%20Akhir/Project%20Tugas%20Akhir/backend/app/agent/core.py#L36-L62), & [app/agent/environment.py](file:///d:/Semester%208/Tugas%20Akhir/Project%20Tugas%20Akhir/backend/app/agent/environment.py#L192-L274)
* **Baris Kode:** `controller.py: L82-L110`
* **Proses Interaksi Setiap Langkah (*Step*):**
  1. **Filtering Aksi Valid:** `env.get_available_actions(state)` ([environment.py: L283](file:///d:/Semester%208/Tugas%20Akhir/Project%20Tugas%20Akhir/backend/app/agent/environment.py#L283)) memeriksa sisa waktu operasional pedagang. Aksi yang membutuhkan durasi + waktu tempuh melebihi sisa waktu akan difilter.
  2. **Pemilihan Aksi ($\epsilon$-Greedy):** `agent.choose_action(state, available_actions)` ([core.py: L36-L50](file:///d:/Semester%208/Tugas%20Akhir/Project%20Tugas%20Akhir/backend/app/agent/core.py#L36-L50)) memilih aksi:
     * Dengan probabilitas $\epsilon$: Memilih aksi acak (**Eksplorasi**).
     * Dengan probabilitas $1 - \epsilon$: Memilih aksi dengan $Q(s,a)$ tertinggi di Q-Table (**Eksploitasi**).
  3. **Eksekusi & Perhitungan Reward:** `env.execute_action(state, action)` ([environment.py: L192-L225](file:///d:/Semester%208/Tugas%20Akhir/Project%20Tugas%20Akhir/backend/app/agent/environment.py#L192-L225)):
     * **Jarak Geografis:** Menghitung jarak antar pangkalan menggunakan **Formula Haversine** (`_haversine_distance`, [environment.py: L160](file:///d:/Semester%208/Tugas%20Akhir/Project%20Tugas%20Akhir/backend/app/agent/environment.py#L160)) dan memperkirakan waktu tempuh (kecepatan 15 km/jam).
     * **Perhitungan Reward Base:** Mengambil rata-rata penjualan historis pangkalan (`reward_lookup`).
     * **Modifier Lingkungan:** Dikali $1.0$ (cerah), $0.8$ (mendung), atau $0.5$ (hujan); serta $1.2$ (hari kuliah) atau $0.7$ (hari libur).
     * **Penalti Jarak & Durasi:** Dikurangi penalti waktu tempuh `travel_time * 0.5` dan penalti deviasi durasi mangkal.
     * **Bobot Rekomendasi:** Kunjungan berlabel `"rekomendasi"` mendapat multiplier **1.2x**.
  4. **Update Nilai Q-Table (Persamaan Bellman):** `agent.update_q()` ([core.py: L52-L61](file:///d:/Semester%208/Tugas%20Akhir/Project%20Tugas%20Akhir/backend/app/agent/core.py#L52-L61)):
     $$Q(s, a) \leftarrow Q(s, a) + \alpha \left[ R + \gamma \max_{a'} Q(s', a') - Q(s, a) \right]$$
     Nilai baru $Q(s,a)$ di-update ke memori dan disinkronkan ke database MySQL ([qtable.py: L48-L60](file:///d:/Semester%208/Tugas%20Akhir/Project%20Tugas%20Akhir/backend/app/agent/qtable.py#L48-L60)).

---

### Tahap 4: Ekstraksi Rute Optimal (*Greedy Inference Mode*)
* **File:** [app/agent/core.py](file:///d:/Semester%208/Tugas%20Akhir/Project%20Tugas%20Akhir/backend/app/agent/core.py#L63-L123) & [app/agent/controller.py](file:///d:/Semester%208/Tugas%20Akhir/Project%20Tugas%20Akhir/backend/app/agent/controller.py#L112-L174)
* **Baris Kode:** [core.py: L63-L123](file:///d:/Semester%208/Tugas%20Akhir/Project%20Tugas%20Akhir/backend/app/agent/core.py#L63-L123)
* **Proses:**
  1. Setelah siklus episode selesai, agen mengeksekusi `agent.get_optimal_route(env_inference)` dalam mode eksploitasi murni ($\epsilon = 0.0$).
  2. Agen menyusuri Q-Table dari *initial state* hingga *terminal state*, memilih aksi dengan $Q(s,a)$ tertinggi di tiap langkah tanpa melakukan eksplorasi acak.
  3. Agar rute efisien dan tidak berputar-putar di tempat yang sama saat masih ada pangkalan lain, diberikan penalti `-9999.0` ([core.py: L93](file:///d:/Semester%208/Tugas%20Akhir/Project%20Tugas%20Akhir/backend/app/agent/core.py#L93)) jika AI mencoba mengunjungi kembali lokasi yang sudah ada dalam daftar rute.
  4. Fungsi mengembalikan:
     * `route`: Urutan ID lokasi pangkalan optimal.
     * `durasi_per_lokasi`: Rekomendasi durasi mangkal (dalam menit) untuk setiap pangkalan.
     * `total_reward`: Estimasi reward kumulatif terbaik.

---

### Tahap 5: Persistensi & Formatisasi Respons HTTP (*Finishing*)
* **File:** [app/agent/controller.py](file:///d:/Semester%208/Tugas%20Akhir/Project%20Tugas%20Akhir/backend/app/agent/controller.py#L175-L245) & [app/routers/optimasi.py](file:///d:/Semester%208/Tugas%20Akhir/Project%20Tugas%20Akhir/backend/app/routers/optimasi.py#L60-L112)
* **Baris Kode:** `controller.py: L192-L205` dan `optimasi.py: L92-L112`
* **Proses:**
  1. **Simpan ke Database:** `controller.simpan_hasil()` menyimpan urutan rute, total jarak (km), dan reward ke tabel `rute_optimal`.
  2. **Generate Teks Rekomendasi:** `_generate_rekomendasi()` ([controller.py: L206](file:///d:/Semester%208/Tugas%20Akhir/Project%20Tugas%20Akhir/backend/app/agent/controller.py#L206)) memformat rekomendasi ramah pengguna yang berisi urutan pangkalan, ikon cuaca, serta estimasi durasi menit.
  3. **Penghitungan Estimasi Omset:** Router memanggil `proses_reward()` ([reward_service.py](file:///d:/Semester%208/Tugas%20Akhir/Project%20Tugas%20Akhir/backend/app/services/reward_service.py)) untuk mengonversi nilai reward abstrak menjadi rupiah (misal: "Rp 430.000").
  4. **Kirim HTTP 200 OK:** Router mengembalikan JSON `OptimasiResponse` lengkap ke aplikasi Flutter untuk ditampilkan ke pengguna.

---

## ⚡ Mode Khusus: Real-Time Decision (`/optimasi/selanjutnya`)

Selain pembuatan rute di awal sesi, Q-Learning juga bekerja secara **Real-Time** di tengah operasional pedagang saat pedagang menekan tombol *"Rekomendasi Selanjutnya"*:

* **Router Entry Point:** [app/routers/optimasi.py: L115-L153](file:///d:/Semester%208/Tugas%20Akhir/Project%20Tugas%20Akhir/backend/app/routers/optimasi.py#L115-L153)
* **Controller Function:** `dapatkan_rekomendasi_selanjutnya()` ([controller.py: L247-L351](file:///d:/Semester%208/Tugas%20Akhir/Project%20Tugas%20Akhir/backend/app/agent/controller.py#L247-L351))
* **Alur Keputusan Real-Time:**
  1. **Cek Limit Pendapatan (Stok Sate):** Jika total omset hari ini sudah mencapai Rp 1.000.000, sistem secara otomatis mengembalikan keputusan **`PULANG`** (sate habis).
  2. **Evaluasi State Saat Ini:** Mengambil `lokasi_saat_ini_id`, `sisa_waktu_menit`, `cuaca`, dan `hari_kuliah`.
  3. **Evaluasi Q-Table ($\epsilon = 0.0$):** Agen mengevaluasi seluruh aksi valid dari posisi saat ini.
  4. **Keputusan STAY vs MOVE:**
     * Jika `action.lokasi_tujuan == lokasi_saat_ini_id` $\rightarrow$ Keputusan **`STAY`** (Menetap $X$ menit lagi karena pangkalan saat ini masih sangat potensial).
     * Jika `action.lokasi_tujuan != lokasi_saat_ini_id` $\rightarrow$ Keputusan **`MOVE`** (Pindah ke pangkalan target lain untuk memaksimalkan omset).

---

## 🏋️ Mode Offline Simulation (`train_simulator.py`)

Untuk keperluan pengujian mandiri dan pembuatan grafik skripsi tanpa memicu API HTTP:

* **File Script:** [train_simulator.py](file:///d:/Semester%208/Tugas%20Akhir/Project%20Tugas%20Akhir/backend/train_simulator.py#L42-L163)
* **Fungsi:** `run_simulation(pedagang_id=1, total_episodes=5000)`
* **Keunggulan:** Mematikan sinkronisasi I/O database saat siklus training berlangsung (`db=None` pada QTable), melakukan seluruh 5.000 episode training di memori RAM, lalu melakukan **Bulk Save** rekord `Episode` dan `QTableEntry` ke MySQL di akhir proses. Script ini menghasilkan data untuk pembentukan grafik `reward_convergence.png` dan `policy_comparison.png`.
