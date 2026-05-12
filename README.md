# GoldPlan AI

GoldPlan AI adalah aplikasi simulasi finansial berbasis Streamlit dan Gemini API yang dirancang untuk membantu pengguna menyusun strategi tabungan emas secara lebih terukur. Aplikasi ini menggabungkan profil keuangan pengguna, target gram emas, jangka waktu pembelian, serta data harga emas dari beberapa penyedia untuk menghasilkan perhitungan alokasi dana dan rekomendasi rencana.

GoldPlan AI tidak hanya berfungsi sebagai chatbot, tetapi juga sebagai alat bantu perencanaan yang menggabungkan perhitungan finansial, perbandingan harga emas, target assessment, dan rekomendasi berbasis AI.

## Deskripsi Project

Project ini dikembangkan sebagai final project dengan konsep AI-assisted financial planning untuk tabungan emas. Pengguna dapat memasukkan data keuangan pribadi seperti pendapatan bulanan, pengeluaran wajib, cicilan, dana darurat, target emas, serta periode waktu yang diinginkan.

Selain itu, pengguna juga dapat memasukkan harga emas dari beberapa penyedia, seperti Antam, UBS, Galeri 24, IndoGold, Lotus Archi, dan EmasKITA. Sistem kemudian akan menghitung harga per gram, spread antara harga beli dan harga buyback, total kebutuhan dana, serta alokasi tabungan per bulan, per minggu, dan per hari.

Hasil perhitungan tersebut digunakan sebagai dasar untuk menyusun rekomendasi rencana menggunakan Gemini API. Aplikasi juga menyediakan fitur Advisor Chat yang memungkinkan pengguna bertanya lebih lanjut berdasarkan hasil simulasi terakhir.

## Tujuan Project

Tujuan utama GoldPlan AI adalah membantu pengguna:

- Menyusun strategi tabungan emas berdasarkan kemampuan keuangan pribadi
- Membandingkan harga emas dari beberapa penyedia
- Menghitung kebutuhan dana untuk mencapai target emas tertentu
- Menilai apakah target pembelian emas masih realistis atau terlalu berat
- Mendapatkan rekomendasi rencana berbasis hasil perhitungan
- Melakukan konsultasi lanjutan melalui fitur AI Advisor Chat

## Fitur Utama

### 1. Financial Profile Input

Pengguna dapat memasukkan data keuangan utama, yaitu:

- Nama pengguna
- Pendapatan bulanan
- Pengeluaran wajib bulanan
- Cicilan bulanan
- Dana darurat saat ini
- Target emas dalam gram
- Target waktu dalam bulan

Data ini digunakan untuk menghitung sisa dana bulanan dan kemampuan alokasi pengguna terhadap target tabungan emas.

### 2. Gold Price Input

Pengguna dapat memasukkan data harga emas dari beberapa penyedia, meliputi:

- Nama brand atau penyedia emas
- Pecahan gram emas
- Harga beli
- Harga buyback atau harga jual kembali

Harga dapat ditulis dalam format angka biasa maupun format Rupiah, misalnya:

    2918000

atau

    Rp 2.918.000

### 3. Gold Price Comparison

Aplikasi membandingkan harga emas berdasarkan beberapa parameter:

- Harga beli
- Harga buyback
- Harga per gram
- Spread buyback
- Persentase spread
- Ranking opsi emas yang paling efisien berdasarkan data input

Perbandingan ini membantu pengguna melihat penyedia mana yang lebih efisien dari sisi harga dan spread.

### 4. Financial Snapshot

Setelah pengguna menekan tombol Hitung Rencana Emas, aplikasi akan menampilkan ringkasan finansial berupa:

- Sisa dana bulanan
- Total dana target
- Alokasi tabungan per bulan
- Alokasi tabungan per minggu
- Alokasi tabungan per hari
- Brand atau penyedia emas yang paling efisien berdasarkan data input

### 5. Target Assessment

GoldPlan AI menilai kelayakan target berdasarkan rasio alokasi tabungan terhadap sisa dana bulanan.

Kategori assessment:

- Safe: kebutuhan tabungan kurang dari atau sama dengan 30% dari sisa dana bulanan
- Tight: kebutuhan tabungan berada di antara 30% sampai 60% dari sisa dana bulanan
- Aggressive: kebutuhan tabungan lebih dari 60% dari sisa dana bulanan
- Not Feasible: sisa dana bulanan tidak mencukupi untuk membuat alokasi

Assessment ini membantu pengguna memahami apakah target emas yang dipilih masih realistis atau perlu disesuaikan.

### 6. AI Recommendation

Aplikasi menggunakan Gemini API untuk menyusun rekomendasi rencana berdasarkan hasil perhitungan. Rekomendasi mencakup:

- Posisi keuangan pengguna
- Kelayakan target emas
- Perbandingan opsi harga emas
- Rekomendasi alokasi dana
- Catatan risiko dan pertimbangan dana darurat

### 7. Advisor Chat

Advisor Chat memungkinkan pengguna bertanya lebih lanjut berdasarkan hasil simulasi terakhir. Contoh pertanyaan:

- Apakah target saya masih realistis jika dipercepat menjadi 6 bulan?
- Brand mana yang paling efisien berdasarkan spread?
- Apakah dana darurat saya perlu diperkuat terlebih dahulu?
- Bagaimana jika saya ingin menurunkan target gram emas?

Fitur ini membuat aplikasi lebih interaktif karena rekomendasi tidak berhenti pada hasil awal, tetapi dapat dilanjutkan dalam bentuk konsultasi berbasis konteks.

## Teknologi yang Digunakan

Project ini menggunakan beberapa teknologi utama:

- Python
- Streamlit
- Pandas
- Gemini API
- Google GenAI SDK
- Pyngrok
- Pillow
- Google Colab

## Struktur Project

Struktur folder project:

    GoldPlan_FinalProject/
    ├── GoldPlan.py
    ├── README.md
    ├── requirements.txt
    └── screenshots/
        ├── 01_home.png
        ├── 02_plan_builder.png
        ├── 03_gold_price_input.png
        ├── 04_financial_snapshot.png
        ├── 05_gold_brand_ranking.png
        ├── 06_ai_recommendation.png
        └── 07_advisor_chat.png

## Cara Menjalankan Aplikasi Secara Lokal

### 1. Clone repository

    git clone https://github.com/username/GoldPlan-AI.git

Masuk ke folder project:

    cd GoldPlan-AI

### 2. Install dependency

    pip install -r requirements.txt

### 3. Jalankan aplikasi

    streamlit run GoldPlan.py

### 4. Masukkan Gemini API Key

Setelah aplikasi terbuka, masukkan Gemini API Key pada sidebar aplikasi untuk mengaktifkan fitur rekomendasi dan Advisor Chat.

## Cara Menjalankan di Google Colab

Jika aplikasi dijalankan melalui Google Colab, gunakan langkah berikut:

### 1. Install library

    pip install streamlit pyngrok google-genai pandas pillow

### 2. Jalankan Streamlit dengan ngrok

Gunakan pyngrok untuk membuat link publik menuju aplikasi Streamlit.

### 3. Buka link ngrok

Setelah link ngrok muncul, buka link tersebut di browser.

### 4. Masukkan Gemini API Key

Masukkan Gemini API Key pada sidebar aplikasi.

### 5. Jalankan simulasi

Isi data keuangan, target emas, data harga emas, lalu klik tombol Hitung Rencana Emas.

## Cara Penggunaan Aplikasi

1. Buka aplikasi GoldPlan AI.
2. Masukkan Gemini API Key pada sidebar.
3. Pilih model Gemini yang ingin digunakan.
4. Masukkan profil keuangan pengguna.
5. Tentukan target emas dan jangka waktu.
6. Masukkan atau sesuaikan data harga emas dari beberapa penyedia.
7. Klik tombol Hitung Rencana Emas.
8. Tinjau hasil Financial Snapshot, Target Assessment, Gold Brand Ranking, dan AI Recommendation.
9. Gunakan Advisor Chat untuk bertanya lebih lanjut berdasarkan hasil simulasi.

## Input Aplikasi

Input utama yang digunakan dalam aplikasi:

- Nama pengguna
- Pendapatan bulanan
- Pengeluaran wajib bulanan
- Cicilan bulanan
- Dana darurat saat ini
- Target emas dalam gram
- Target waktu dalam bulan
- Brand atau penyedia emas
- Pecahan gram emas
- Harga beli emas
- Harga buyback emas
- Sumber data harga emas
- Tanggal data harga

## Output Aplikasi

Output yang dihasilkan aplikasi:

- Sisa dana bulanan
- Total dana target
- Alokasi tabungan per bulan
- Alokasi tabungan per minggu
- Alokasi tabungan per hari
- Porsi alokasi terhadap sisa dana
- Status kelayakan target
- Ranking harga emas
- Rekomendasi rencana berbasis Gemini API
- Jawaban konsultasi lanjutan melalui Advisor Chat

## Integrasi Gemini API

Gemini API digunakan untuk menyusun rekomendasi finansial berbasis hasil perhitungan. Sistem terlebih dahulu melakukan perhitungan menggunakan Python, kemudian hasil perhitungan tersebut dikirim sebagai konteks kepada Gemini API.

Gemini API tidak digunakan untuk menghitung angka utama secara langsung. Perhitungan numerik tetap dilakukan oleh sistem agar hasil lebih konsisten, sedangkan Gemini API digunakan untuk menyusun penjelasan, rekomendasi, dan respons konsultasi.

## Keunggulan Project

GoldPlan AI memiliki beberapa keunggulan:

- Menggabungkan perhitungan finansial dan AI recommendation
- Tidak hanya berupa chatbot, tetapi memiliki sistem simulasi dan analisis data
- Mendukung perbandingan harga emas dari beberapa penyedia
- Memberikan assessment kelayakan target secara otomatis
- Menyediakan fitur konsultasi lanjutan berbasis hasil simulasi
- API Key tidak disimpan di dalam kode aplikasi
- Dapat dijalankan melalui Google Colab, ngrok, atau lokal menggunakan Streamlit

## Batasan Aplikasi

Beberapa batasan dari aplikasi ini:

- Harga emas belum diambil secara real-time dari API eksternal
- Data harga emas masih dimasukkan secara manual oleh pengguna
- Hasil rekomendasi bergantung pada keakuratan data input
- Aplikasi tidak menggantikan nasihat keuangan profesional
- Aplikasi tidak memberikan prediksi harga emas di masa depan
- Aplikasi tidak menjamin keuntungan investasi

## Pengembangan Selanjutnya

Pengembangan yang dapat dilakukan di versi berikutnya:

- Integrasi API harga emas real-time
- Penyimpanan histori simulasi pengguna
- Fitur login pengguna
- Visualisasi grafik perkembangan target tabungan
- Export hasil simulasi ke PDF
- Integrasi database untuk menyimpan data harga dan riwayat rencana
- Penambahan kategori profil risiko pengguna
- Penambahan simulasi skenario optimis, moderat, dan konservatif

## Catatan Keamanan

Gemini API Key tidak disimpan di dalam file aplikasi. API Key hanya dimasukkan melalui sidebar saat aplikasi dijalankan. Jangan membagikan API Key secara publik dan jangan menyimpannya di repository GitHub.

## Disclaimer

GoldPlan AI merupakan aplikasi simulasi finansial. Hasil yang ditampilkan bukan nasihat investasi profesional dan tidak menjamin keuntungan. Pengguna tetap perlu mempertimbangkan kondisi keuangan pribadi, validasi harga emas terbaru, biaya spread, risiko likuiditas, dan kebutuhan dana darurat sebelum mengambil keputusan pembelian emas.

## Author

Final Project - GoldPlan AI
