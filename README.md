# inventory-fuel-consumption-dashboard
Interactive Fuel Consumption &amp; Inventory Dashboard built with Google Data Studio to analyze operational fuel distribution and asset consumption patterns (Aug 2026).


# ⛽ Fuel Consumption & Inventory Analysis Dashboard

## 📌 Project Overview
Proyek ini bertujuan untuk mengolah dan menganalisis data transaksi pengisian Bahan Bakar Minyak (Solar Non-Subsidi B50) operasional perusahaan periode Agustus 2026. Melalui perancangan *interactive dashboard* menggunakan **Google Data Studio**, analisis ini memvisualisasikan pola konsumsi serta efisiensi distribusi BBM berdasarkan unit aset dan project.

---

## 🛠️ Tech Stack & Tools Used
* **Data Visualization:** Google Data Studio
* **Data Processing & Spreadsheet:** Microsoft Excel / Google Sheets
* **Version Control:** GitHub

---

## 🧹 Data Cleaning & Transformation
Sebelum memvisualisasikan data, beberapa langkah pembersihan data (*data preparation*) dilakukan:
1. **Handling Missing Values:** Mengidentifikasi dan memisahkan transaksi tanpa kode *Project* (null values) untuk menjaga akurasi agregasi konsumsi per *project*.
2. **Date Parsing:** Mengubah format kolom `Date` dari *Text* (`DD.MM.YYYY`) menjadi format *Date* terstruktur menggunakan fungsi `PARSE_DATE('%d.%m.%Y', Date)` pada Looker Studio agar dapat dianalisis berdasarkan tren waktu (*Time Series*).
3. **Metric Aggregation:** Membuat agregasi *Sum of Quantity* (Liter) untuk mengukur volume konsumsi dan *Record Count* untuk menghitung frekuensi pelayanan pengisian BBM.

---

## 📊 Key Insights
* **Total Volume & Transaksi:** Akumulasi konsumsi BBM periode Agustus 2026 mencatatkan **3.140 Liter** dari total **41 kali transaksi** pengisian.
* **Top Project Support:** **`ELNUSAHDL00014`** menjadi *project* dengan tingkat dukungan operasional tertinggi, menyerap volume terbesar (**1.214 Liter**) sekaligus frekuensi pengisian terbanyak (hingga 5 kali dalam sehari)[cite: 1].
* **High-Consumption Assets:** Unit **`PM0057`** dan **`PM0042`** menjadi aset paling aktif/produktif dengan penyerapan akumulatif **33,5%** dari seluruh kuota pengisian harian.

---

## 🖼️ Dashboard Preview
![Dashboard Preview](dashboard-screenshot.png)

---

## 🔗 Live Interactive Dashboard
> 💡 *Klik link di bawah ini untuk mengakses dashboard interaktif secara langsung:*  
> [**View Interactive Dashboard on Data Studio**](https://datastudio.google.com/reporting/eb6e8d18-31ad-4fc3-9bb4-2fc2ced93ef7)
