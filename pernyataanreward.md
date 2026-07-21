Pertanyaan yang sangat bagus! Ini adalah konsep inti dari Reinforcement Learning (Q-Learning) yang sangat mungkin ditanyakan saat sidang untuk menguji pemahaman Anda.

Mari kita bedah satu per satu secara sederhana:

1. Apa itu total_reward di dalam Episode?
total_reward adalah total hasil (penjualan/pendapatan) yang didapatkan agen dalam SATU KALI percobaan simulasi (1 episode/1 hari berjualan).

Bayangkan 1 episode itu seperti 1 hari kerja pedagang (misal 8 jam). Dalam 1 hari itu, pedagang mungkin pindah ke 4 lokasi berbeda.

Lokasi A dapat reward 200.000
Lokasi B dapat reward 300.000
Lokasi C dapat reward 150.000
Lokasi D dapat reward 250.000 Maka total_reward untuk episode tersebut adalah 900.000.
Di awal training, karena agen masih menebak-nebak (Random/Eksplorasi), total_reward per episode biasanya rendah. Namun seiring berjalannya training (konvergensi), agen mulai tahu rute terbaik, sehingga total_reward-nya stabil di angka yang tinggi. Grafik Cumulative Reward Anda persis menggambarkan nilai ini dari episode ke episode.

2. Apa bedanya dengan q_value di tabel Q_Table?
Jika total_reward adalah hasil nyata dari satu hari kerja, maka q_value adalah nilai "kualitas" atau "harapan" dari sebuah keputusan tertentu berdasarkan PENGALAMAN MASA LALU (banyak episode).

q_value disimpan berpasangan: State (kondisi saat ini) + Action (keputusan). Rumusnya: Q(State, Action)

Misalnya, pedagang sedang di Kampus saat Cuaca Hujan (ini State). Dia punya 2 pilihan Action:

Action 1: Pergi ke Kos-kosan (STAY 60 menit) → q_value = 1.200.000
Action 2: Pergi ke Alun-alun (STAY 60 menit) → q_value = 400.000
Perbedaannya:

total_reward = Hasil akhir yang sudah terjadi dari serangkaian banyak keputusan (1 episode selesai).
q_value = Nilai prediksi cerdas sistem untuk satu keputusan spesifik saat ini, dengan memperhitungkan potensi masa depan (diambil dari perhitungan discount factor/gamma). Sistem akan selalu memilih Action dengan q_value terbesar.
3. Estimasi Pendapatan di UI (Aplikasi) itu mengambil dari mana?
Estimasi pendapatan di aplikasi TIDAK mengambil langsung dari nilai q_value tunggal, melainkan menyimulasikan rute ke depan menggunakan otak (Q-Table) yang sudah dilatih.

Proses di backend (optimasi_service.py saat endpoint GET /optimasi dipanggil) berjalan seperti ini:

Sistem melihat kondisi asli pedagang hari ini (lokasi sekarang di mana, sisa waktu jualan berapa, cuaca hari ini apa, hari kuliah/libur).
Sistem bertanya ke Q-Table: "Dari kondisi ini, aksi apa yang q_value-nya paling tinggi?"
Q-Table menjawab: "Pergi ke lokasi B, karena nilai Q-nya tertinggi!"
Sistem mencatat: "Oke, kalau ke lokasi B, secara historis (dari data rata-rata riwayat kunjungan nyata) pedagang akan dapat reward (penjualan) sekitar Rp 300.000."
Sistem mengulang langkah 2-4 untuk lokasi selanjutnya sampai waktu jualan (misal 8 jam) habis.
Sistem menjumlahkan semua reward historis dari rute yang dipilih tersebut (misal: Lokasi B (300k) + Lokasi C (400k) + Lokasi A (200k) = 900.000).
Nah, angka Rp 900.000 inilah yang dikirim ke frontend (Flutter) dan ditampilkan sebagai Estimasi Pendapatan.

💡 Tips Menjawab Dosen:

"Total reward adalah pencapaian kumulatif agen dalam satu simulasi harian (satu episode), sedangkan Q-Value adalah nilai bobot prediksi kecerdasan yang tersimpan di otak AI (Q-Table) untuk setiap kombinasi kondisi (state) dan keputusan (action). Untuk angka estimasi pendapatan yang tampil di aplikasi, sistem menghitungnya dengan cara membuat simulasi rute masa depan menggunakan panduan nilai Q-Value tertinggi tersebut, lalu menjumlahkan rata-rata historis penjualan dari rute yang direkomendasikan."
