# 🗺️ Spatial Data Analysis: Zonal Statistics Populasi Kota Balikpapan

[![GIS Analysis](https://img.shields.io/badge/Analisis-Spasial-blue.svg)](https://github.com/username/repository)
[![Tools](https://img.shields.io/badge/Tools-QGIS%20%7C%20ArcGIS-orange.svg)](https://qgis.org)
[![Data Source](https://img.shields.io/badge/Data-GADM%20%7C%20Raster%20Popindo-green.svg)](https://gadm.org)

## 🎯 Ringkasan Eksekutif
Proyek ini merupakan **Analisis Data Spasial (*Geospatial Analytics*)** yang bertujuan untuk memetakan, menghitung, dan mengevaluasi distribusi populasi di Kota Balikpapan berdasarkan pembagian administrasi kecamatan. Dengan mengintegrasikan data vektor (batas wilayah) dan data raster (kepadatan penduduk), proyek ini berhasil mengekstraksi metrik populasi yang krusial untuk kebutuhan perencanaan wilayah, distribusi fasilitas publik, maupun analisis bisnis spasial (*geomarketing*).

---

## 🛠️ Kemampuan Teknis & Metodologi (Hard Skills)

Dalam proyek ini, saya menerapkan alur kerja *Geospatial Data Processing* sebagai berikut:

* **Prapemrosesan Data (Data Preprocessing):** Mengintegrasikan data tabular, data vektor batas administrasi dari **GADM**, dan data spasial berbasis piksel (Raster Kepadatan Penduduk Indonesia).
* **Ekstraksi Spasial (Zonal Statistics):** Menggunakan algoritma *Zonal Statistics (SUM)* untuk mengalkulasi total piksel nilai populasi ke dalam agregasi poligon wilayah tingkat kecamatan.
* **Kartografi & Visualisasi (Data Visualization):** Merancang peta *Choropleth* komprehensif menggunakan gradasi warna (*Sequential Color Ramp*) untuk menyajikan tingkat kepadatan penduduk agar mudah dipahami oleh *stakeholder* non-teknis.
* **Layouting & Diseminasi Peta:** Menyusun komponen formal peta (Skala grafis, orientasi arah mata angin, koordinat grid UTM/Geografis, dan legenda informatif).

---

## 📊 Hasil Analisis & Data Agregasi

Berdasarkan ekstraksi data spasial yang dilakukan, berikut adalah ringkasan demografi wilayah Kota Balikpapan:

| Kode Administrasi | Nama Kecamatan | Estimasi Populasi (Jiwa) | Pembulatan Akhir | Visualisasi Warna (Legenda) |
| :--- | :--- | :---: | :---: | :---: |
| `IDN.34.1.1_1` | Balikpapan Barat | 67.991,68 | **67.992** | 🟡 Krem Terang (Kepadatan Rendah) |
| `IDN.34.1.3_1` | Balikpapan Tengah | 89.355,73 | **89.356** | 🟠 Jingga Muda (Kepadatan Sedang) |
| `IDN.34.1.4_1` | Balikpapan Timur | 103.148,32 | **103.148** | 🟠 Jingga (Kepadatan Sedang-Tinggi) |
| `IDN.34.1.5_1` | Balikpapan Utara | 209.128,63 | **209.129** | 🔴 Jingga Pekat (Kepadatan Tinggi) |
| `IDN.34.1.2_1` | Balikpapan Selatan | 273.302,59 | **273.303** | 🔴 Jingga Pekat (Kepadatan Tertinggi) |

---

## 💡 Wawasan Utama & Rekomendasi (Business/Data Insights)

Sebagai seorang analis, berikut adalah poin-poin penting (*key insights*) yang berhasil ditarik dari visualisasi spasial ini:

1. **Pusat Konsentrasi Penduduk:** Wilayah **Balikpapan Selatan** dan **Balikpapan Utara** merupakan episentrum populasi dengan total akumulasi lebih dari **480.000 jiwa** (mendominasi sebagian besar total penduduk kota). Wilayah ini berpotensi tinggi untuk pengembangan sektor komersial, transportasi publik massal, dan infrastruktur utama.
2. **Kesenjangan Distribusi Wilayah:** Terdapat ketimpangan populasi yang signifikan antara wilayah Barat (**67.992 jiwa**) dengan wilayah Selatan (**273.303 jiwa**). Pemerintah daerah atau investor dapat menggunakan data ini untuk meratakan pusat pertumbuhan ekonomi baru agar tidak terjadi overload infrastruktur di bagian Selatan.

---
