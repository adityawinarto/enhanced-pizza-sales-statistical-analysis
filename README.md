# Pizza Sales EDA & Visualization

Laporan Exploratory Data Analysis (EDA) Dataset Penjualan Pizza dengan Analisis Statistik Deskriptif dan Visualisasi oleh Kelompok 14 Starterpack - Tugas Modul 4 Data Sains.

## 📊 Dataset

**Sumber:** Enhanced Pizza Sales Data (2024–2025) - Dataset Bersih  
**Link Dataset:** [Google Sheets](https://docs.google.com/spreadsheets/d/1cD9GivqakBxwsQKtR5pz5kOGYQWoddgr/export?format=xlsx)  
**Jumlah Data:** 700 entri dengan 25 variabel

Dataset ini merupakan hasil pembersihan dari Modul 3, siap untuk analisis eksplorasi mendalam.

## 🎯 Tujuan Analisis

Melakukan analisis eksplorasi data (EDA) untuk:
- Memahami distribusi dan pola data penjualan pizza
- Mengidentifikasi karakteristik pesanan dan performa operasional
- Menganalisis faktor-faktor yang mempengaruhi efisiensi pengiriman
- Menemukan insight untuk optimasi layanan delivery

## 📈 Analisis Statistik Deskriptif

### Ringkasan Data Kategorikal

| Variabel | Kategori Dominan | Frekuensi | Total Kategori |
|----------|------------------|-----------|----------------|
| Restaurant Name | Domino's | 158 pesanan | 5 restoran |
| Location | Boston, MA | 51 pesanan | 84 lokasi |
| Pizza Size | Medium | 244 pesanan | 4 ukuran |
| Pizza Type | Non-Veg | 216 pesanan | 10 jenis |
| Traffic Level | High | 263 pesanan | 3 level |
| Payment Method | Card | 211 transaksi | 6 metode |
| Order Month | August | 117 pesanan | 12 bulan |
| Payment Category | Online | 513 transaksi | 2 kategori |

### Ringkasan Data Numerik

| Variabel | Mean | Std Dev | Min | Median | Max |
|----------|------|---------|-----|--------|-----|
| Delivery Duration (min) | 29.28 | 9.27 | 20 | 25 | 50 |
| Toppings Count | 3.34 | 1.18 | 1 | 3 | 5 |
| Distance (km) | ~4.95 | ~1.95 | 2.0 | 4.5 | 10.0 |
| Pizza Complexity | 9.37 | 6.35 | 1 | 6 | 20 |
| Traffic Impact | 2.06 | 0.83 | 1 | 2 | 3 |
| Order Hour | 18.48 | 1.71 | 13 | 19 | 20 |

**Insight Utama:**
- Mayoritas pengiriman selesai dalam 20-35 menit (layanan cepat)
- Pelanggan prefer topping sedang (3-4 topping)
- Pemesanan terpusat pada jam makan malam (18:00-20:00)
- Sebagian besar pengiriman terjadi pada kondisi lalu lintas tinggi

## 📊 Analisis Visualisasi

### Visualisasi Univariat - Data Numerik

#### 1. **Delivery Duration (min)**
- **Pola:** Right-skewed dengan dominasi durasi pendek
- **Peak:** 20 menit (200+ pengiriman)
- **Insight:** Sistem pengiriman sangat efisien, 70% pesanan selesai dalam 20-30 menit

#### 2. **Toppings Count**
- **Pola:** Distribusi berbentuk gunung (bell-shaped)
- **Peak:** 3-4 topping (180-190 pesanan masing-masing)
- **Insight:** Pelanggan prefer customization sedang-tinggi, menghindari topping minimal (1 topping)

#### 3. **Distance (km)**
- **Pola:** Right-skewed, konsentrasi pada jarak pendek-menengah
- **Peak Interval:** 3-4 km (270+ pengiriman)
- **Range:** 2-10 km dengan demand signifikan hingga 10 km
- **Insight:** Model bisnis fokus pada radius 3-6 km namun tetap viable untuk jarak jauh

#### 4. **Delivery Efficiency (min/km)**
- **Pola:** Strongly right-skewed
- **Peak Interval:** 5.0-6.0 menit/km (330+ pengiriman)
- **Insight:** Mayoritas operasi mencapai efisiensi optimal 5-7 menit/km

#### 5. **Topping Density**
- **Pola:** Trimodal (3 puncak jelas)
- **Peak 1:** 0.60-0.70 (185+ data) - topping sedang
- **Peak 2:** 0.40-0.50 (125+ data) - topping ringan
- **Peak 3:** 1.00-1.10 (120+ data) - topping maksimal
- **Insight:** Segmentasi pelanggan jelas: simple, balanced, fully-loaded

#### 6. **Estimated Duration (min)**
- **Pola:** Bimodal dengan exponential decay
- **Peak 1:** 7.2 menit (pesanan simple)
- **Peak 2:** 9.6 menit (pesanan standard)
- **Insight:** Sistem estimasi realistis, mayoritas 6-12 menit namun fleksibel untuk kompleksitas tinggi (18-24 menit)

#### 7. **Delay (min)**
- **Pola:** Right-skewed dengan multimodal
- **Peak Interval:** 11-16 menit (360+ data)
- **Outlier:** Delay ekstrem 26+ menit (46 pesanan)
- **Insight:** Efisiensi operasional baik, mayoritas delay minimal namun ada kategori delay ekstrem yang perlu investigasi

### Visualisasi Univariat - Data Kategorikal

#### 1. **Restaurant Name**
- **Leader:** Domino's (158 pesanan, 22.6%)
- **Distribution:** Relatif seimbang antar 5 restoran
- **Insight:** Domino's mendominasi namun kompetisi ketat

#### 2. **Location**
- **Top Cities:** Boston MA (51), Dallas TX (50), Miami FL (49), Denver CO (46), Chicago IL (45)
- **Pattern:** Konsentrasi pada kota metropolitan besar
- **Insight:** Demand tinggi di area urban padat, peluang ekspansi di kota tier-2

#### 3. **Pizza Size**
- **Distribution:** Medium (35%) > Large (26%) > Small (20%) > XL (19%)
- **Insight:** Medium size paling praktis untuk mayoritas pelanggan

#### 4. **Pizza Type**
- **Top Types:** Non-Veg (216), Veg (148), Cheese Burst (108), Gluten-Free (78)
- **Insight:** Non-vegetarian dominan, niche market untuk diet khusus (vegan, gluten-free)

#### 5. **Traffic Level**
- **Distribution:** High (263) > Medium (220) > Low (217)
- **Insight:** Sebagian besar pengiriman terjadi saat lalu lintas padat (peak hour)

#### 6. **Payment Method**
- **Top Methods:** Card (211), Wallet (143), Cash (123), UPI (112)
- **Insight:** Digital payment dominan (Card + Wallet + UPI = 66%)

#### 7. **Order Month**
- **Peak:** August (117 pesanan)
- **Pattern:** Variasi musiman, penurunan di November (41 pesanan)
- **Insight:** Tren seasonal, perlu strategi promosi untuk bulan-bulan low season

#### 8. **Payment Category**
- **Distribution:** Online (513, 73%) vs Offline (187, 27%)
- **Insight:** Mayoritas pembayaran online, trend digitalisasi tinggi

## 💡 Key Insights & Findings

### Operational Excellence
1. **Efisiensi Tinggi:** 70% pengiriman selesai dalam 20-30 menit dengan efisiensi optimal 5-7 menit/km
2. **Coverage Luas:** Layanan viable hingga 10 km, fokus utama pada radius 3-6 km
3. **Delay Management:** Mayoritas delay minimal (11-16 menit) namun ada kategori ekstrem yang perlu perbaikan

### Customer Behavior
1. **Preferensi Topping:** Segmentasi jelas - simple, balanced, fully-loaded (pola trimodal)
2. **Peak Time:** Konsentrasi pesanan jam 18:00-20:00 (makan malam)
3. **Size Preference:** Medium size paling populer (35% market share)
4. **Payment Trend:** Digital payment mendominasi (73% online, Card sebagai top method)

### Market Dynamics
1. **Geographic Concentration:** Demand tinggi di 5-10 kota metropolitan utama
2. **Brand Competition:** Domino's leader namun margin kompetitif dengan 4 brand lain
3. **Seasonal Trend:** Variasi signifikan antar bulan (peak: August 117, low: November 41)
4. **Traffic Challenge:** 38% pesanan terjadi pada kondisi lalu lintas tinggi

### Product Portfolio
1. **Non-Veg Dominance:** 31% market share, segment terbesar
2. **Dietary Options:** Niche market untuk Vegan (7%) dan Gluten-Free (11%)
3. **Complexity Range:** Wide spectrum dari simple (1) hingga complex (20)

## 🔍 Hipotesis untuk Analisis Lanjutan

1. **H1:** Tingkat lalu lintas (Traffic Level) berkorelasi positif dengan Delay
2. **H2:** Pizza Complexity mempengaruhi Estimated Duration secara signifikan
3. **H3:** Jarak (Distance) berkorelasi positif dengan Delivery Efficiency
4. **H4:** Pesanan pada Peak Hour memiliki delay lebih tinggi
5. **H5:** Pembayaran Online berkorelasi dengan order value lebih tinggi
6. **H6:** Weekend orders memiliki kompleksitas lebih tinggi (lebih banyak topping)
