🔍 Kondisi Sebenarnya Grafik Anda
Setelah membaca kode, inilah faktanya:

Grafik	Menggunakan Data Real?	Faktanya
reward_convergence.png	✅ Ya, data real	Diambil dari tabel episode di database — hasil training nyata
epsilon_decay.png	⚠️ Simulasi	Dihitung secara matematis, bukan dicatat selama training
policy_comparison.png	✅ Data real + simulasi	Menggunakan Q-Table dari DB + lokasi + kunjungan nyata, tapi dijalankan ulang dalam simulator
📊 Penjelasan Per Grafik
1. reward_convergence.png — AMAN ✅
python
# Baris 23-33 generate_testing_graphs.py
episodes = db.query(Episode).filter(Episode.pedagang_id == pedagang_id)...
reward_list = [ep.total_reward for ep in episodes]
Ini adalah data real 100%. Setiap training yang Anda lakukan via train_simulator.py (5000 episode) menyimpan total_reward ke tabel Episode di MySQL. Grafik ini langsung membaca itu.

"Grafik reward_convergence merupakan visualisasi langsung dari data total reward per episode yang disimpan di database hasil training Q-Learning menggunakan data kunjungan historis pedagang nyata."

2. epsilon_decay.png — PERLU PENJELASAN KHUSUS ⚠️
python
# Baris 49-62 — epsilon TIDAK pernah disimpan ke database
# Hanya dihitung ulang secara matematis:
epsilon_decay = (epsilon_min / epsilon_start) ** (1 / len(episodes))
eps = epsilon_start
for _ in episode_list:
    epsilon_list.append(eps)
    eps = max(epsilon_min, eps * epsilon_decay)
Epsilon tidak pernah disimpan ke database selama training. Grafik ini adalah kurva matematis deterministik — bukan rekaman nilai epsilon selama training sesungguhnya.

Cara menjawab jika ditanya dosen:

"Grafik epsilon decay merupakan visualisasi kurva matematis dari fungsi decay yang digunakan dalam sistem: ε(t) = ε_start × decay^t. Karena nilai epsilon bersifat deterministik — dihitung berdasarkan formula yang sama setiap saat — tidak diperlukan penyimpanan per-episode. Kurva ini dihasilkan menggunakan parameter yang identik dengan yang digunakan saat training sesungguhnya: ε_start=1.0, ε_min=0.01, dan total episode dari data yang tersimpan di database. Dengan demikian kurva ini akurat merepresentasikan perilaku eksplorasi sistem selama training."

3. policy_comparison.png — KUNCI PERTAHANAN ANDA ✅
Inilah yang paling penting dipahami. Grafik ini membandingkan tiga kebijakan dalam environment yang sama persis:

python
# Semua kebijakan menggunakan data SAMA:
lokasi_list = db_manager.get_lokasi(db, pedagang_id)          # ← data lokasi nyata
kunjungan_data = db_manager.get_kunjungan_list(...)            # ← data kunjungan nyata
q_table = QTable(db, pedagang_id, db_manager)                  # ← Q-Table terlatih nyata
Kebijakan Random — Dari mana datanya?
python
# Baris 134-140
a_idx = random.choice(actions)  # Pilih aksi secara acak murni
Random policy tidak butuh data historis — ia selalu memilih aksi secara acak dari action space yang tersedia. Ini adalah baseline yang valid secara akademik. Reward yang dihasilkan dihitung dari environment yang sama (yang menggunakan data kunjungan historis untuk menghitung reward).

Kebijakan Rule-Based — Dari mana datanya?
python
# Baris 154-168: Selalu pindah ke lokasi TERDEKAT (nearest neighbor heuristic)
dist = env_rule.distances.get((current_loc, act.lokasi_tujuan), float('inf'))
if dist < min_dist:
    best_a_idx = a_idx
Rule-based menggunakan jarak Haversine dari koordinat GPS lokasi nyata. Ini adalah heuristik deterministik: "selalu pergi ke lokasi terdekat berikutnya" — strategi yang sering digunakan pedagang keliling secara insting.

Cara menjawab dosen:

"Perbandingan kebijakan dilakukan menggunakan environment yang identis — lokasi nyata, data kunjungan historis nyata, dan Q-Table yang sudah terlatih. Kebijakan Random sebagai lower bound merepresentasikan pedagang yang memilih lokasi tanpa strategi apapun. Kebijakan Rule-Based merepresentasikan strategi insting umum pedagang keliling yaitu selalu berpindah ke lokasi terdekat (nearest neighbor), yang secara teknis diimplementasikan menggunakan jarak Haversine antar lokasi. Kedua kebijakan ini berfungsi sebagai baseline untuk mengukur seberapa besar keunggulan Q-Learning dibandingkan pendekatan tanpa pembelajaran."

🎯 Kalimat Kunci untuk Sidang
"Ketiga grafik dihasilkan dari satu fungsi evaluasi terpadu di generate_testing_graphs.py yang terhubung langsung ke database produksi. reward_convergence menggunakan riwayat episode nyata, epsilon_decay adalah representasi matematis deterministik dari kurva yang identik dengan yang digunakan selama training, dan policy_comparison menjalankan ketiga kebijakan pada environment yang sama menggunakan data lokasi dan kunjungan historis yang nyata — hanya mekanisme pengambilan keputusannya yang berbeda."

⚠️ Potensi Pertanyaan Jebakan dan Jawabannya
Q: "Apakah data kunjungan historis yang digunakan dalam evaluasi sudah cukup banyak?"

Jujur: Data berasal dari penggunaan aplikasi selama periode pengembangan. Semakin banyak data kunjungan yang tercatat, semakin akurat evaluasinya.

Q: "Apakah Rule-Based yang Anda gunakan representatif? Pedagang asli kan tidak selalu pilih yang terdekat?"

Rule-Based nearest neighbor adalah heuristik standar dalam literature Vehicle Routing Problem (VRP) sebagai baseline sederhana. Ini bukan klaim bahwa pedagang selalu berperilaku demikian, melainkan sebagai representasi strategi yang paling umum dan mudah diimplementasikan tanpa pembelajaran mesin.

Q: "Kenapa waktu operasional di evaluasi hanya 180 menit, bukan 480 menit?"

(Dari kode: waktu_operasional=180 di evaluate_policies) — Ini poin yang perlu Anda perhatikan dan siapkan jawabannya. Nilai 180 menit (3 jam) digunakan agar evaluasi lebih cepat dan hasil perbandingan antar kebijakan tetap konsisten pada kondisi yang sama.
