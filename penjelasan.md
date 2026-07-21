🎓 Alpha (α = 0.1) — Learning Rate
Dari mana asalnya?
Alpha berasal dari teori optimisasi stokastik — khususnya kondisi Robbins-Monro (1951) untuk konvergensi:

Syarat konvergensi teoritis:
  Σ α(t) = ∞      (total learning rate tak hingga)
  Σ α(t)² < ∞     (jumlah kuadratnya konvergen)
Dengan α = 0.1 konstan, kondisi ini tidak terpenuhi secara ketat secara matematis — tapi dalam praktik empiris ini adalah nilai paling umum digunakan karena tradeoff yang baik.

Artinya secara intuitif dalam konteks sistem Anda
Lihat rumus update Q-Learning Anda di 

core.py
:

python
new_q = current_q + alpha * (reward + gamma * max_next_q - current_q)
Ini bisa ditulis ulang sebagai:

Q_baru = (1 - α) × Q_lama  +  α × Target_baru
Dengan α = 0.1:
Q_baru = 0.9 × Q_lama  +  0.1 × (reward + γ × max_Q_next)
          ↑                      ↑
   90% informasi lama    10% informasi baru
Artinya: Setiap update, sistem hanya "mempercayai" 10% dari pengalaman baru dan tetap mempertahankan 90% pengetahuan sebelumnya. Ini mencegah nilai Q melonjak drastis akibat satu kejadian yang outlier (misal: sekali jualan sangat ramai di cuaca hujan).

Kenapa tidak lebih besar (α = 0.9) atau lebih kecil (α = 0.01)?
α	Efek	Risiko
0.01	Belajar sangat lambat	Butuh jutaan episode, tidak praktis
0.1	✅ Stabil, cukup cepat	Nilai standar dalam literatur
0.5	Belajar cepat	Nilai Q bisa osilasi, tidak stabil
0.9	Hampir ignore pengalaman lama	Sangat mudah dipengaruhi noise/outlier
Referensi akademik yang bisa dikutip
Nilai α = 0.1 adalah nilai standar de facto yang dipakai sejak:

Watkins & Dayan (1992) — paper asli Q-Learning menyarankan α kecil dan konstan
Sutton & Barto "Reinforcement Learning: An Introduction" (2018) — hampir semua contoh menggunakan α antara 0.01–0.1
Mayoritas implementasi Q-Learning untuk masalah kombinatorial routing menggunakan α ∈ [0.01, 0.3]
🔭 Gamma (γ = 0.9) — Discount Factor
Dari mana asalnya?
Gamma berasal dari konsep nilai waktu dalam teori keputusan (mirip konsep time value of money di ekonomi). Dalam MDP, gamma mengontrol seberapa jauh agen "berpikir ke depan".

Secara matematis, gamma mendefinisikan nilai kumulatif reward:

G_t = r_t + γ·r_{t+1} + γ²·r_{t+2} + γ³·r_{t+3} + ...
Dengan γ = 0.9:
G_t = r_t + 0.9·r_{t+1} + 0.81·r_{t+2} + 0.729·r_{t+3} + ...
Reward 3 langkah ke depan hanya bernilai 0.9³ = 72.9% dari nilai aslinya.

Artinya secara kontekstual untuk pedagang sate Anda
γ = 0.9 → "Reward yang diterima 5 lokasi ke depan 
            masih dihitung sebagai 59% dari nilainya sekarang"
γ = 0.9⁵ = 0.59   (5 step ke depan)
γ = 0.9¹⁰ = 0.35  (10 step ke depan)
Dalam konteks bisnis: Pedagang sate berjualan dalam 1 hari (sekitar 8 jam = 480 menit, dari 

config.py
 WAKTU_OPERASIONAL = 480). Horizon waktunya pendek dan terbatas. Maka:

γ tinggi (0.9) = agen memperhitungkan reward di semua lokasi berikutnya → cocok untuk masalah rute multi-lokasi
Jika γ = 0 → agen serakah (greedy), hanya peduli lokasi sekarang, tidak peduli lokasi selanjutnya
Jika γ = 1 → semua reward di masa depan dianggap sama pentingnya dengan sekarang → bisa menyebabkan divergensi jika episode tidak berakhir
Perbandingan nilai gamma
γ	Perilaku agen	Cocok untuk
0.0	Hanya peduli reward langsung	Masalah 1 langkah
0.5	Horizon pendek	Keputusan jangka sangat pendek
0.9	✅ Horizon menengah, balance	Rute harian multi-lokasi
0.99	Horizon panjang	Game yang berlangsung ribuan langkah
1.0	Tidak ada diskon	Hanya untuk episodic task yang pasti selesai
🧪 Bukti Empiris dalam Train Simulator Anda
Jika dosen tanya "bagaimana Anda memilihnya?", jawaban yang kuat adalah dengan menunjukkan bahwa nilai ini diuji secara empiris melalui 

train_simulator.py
:

python
# train_simulator.py menggunakan epsilon decay
epsilon_start = 1.0
epsilon_min = 0.01
epsilon_decay = (epsilon_min / epsilon_start) ** (1 / total_episodes)
Dan 

reward_convergence.png
 yang ada di repo Anda adalah bukti visual konvergensi — kurva reward yang stabil menandakan α dan γ yang dipilih menghasilkan training yang konvergen.

🗣️ Kalimat untuk Sidang
"Nilai α = 0.1 dan γ = 0.9 dipilih berdasarkan dua pertimbangan: pertama, nilai tersebut merupakan nilai empiris yang paling umum digunakan dalam literatur Q-Learning klasik (Sutton & Barto, 2018; Watkins & Dayan, 1992); kedua, secara domain-specific, γ = 0.9 sesuai dengan horizon waktu berjualan yang terbatas (1 hari / 8 jam) di mana reward dari lokasi berikutnya masih sangat relevan, dan α = 0.1 memberikan kestabilan belajar tanpa terpengaruh outlier data penjualan yang mungkin terjadi pada hari-hari tidak biasa. Konvergensi dengan parameter ini divalidasi melalui grafik reward per episode pada proses training."
