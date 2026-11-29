# Klasifikasi Cacat Sel Surya pada Citra Electroluminescence

**Workshop ASLABKOM 2026 — Decoding Deep Learning: From Neurons to Predictions**

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ifwtzzzzzh/NAMA-REPO/blob/main/Praktek_peserta.ipynb)
![Python](https://img.shields.io/badge/Python-3.13.18-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.21.0%20%7C%20Keras-orange)
![Data License](https://img.shields.io/badge/Data-CC%20BY--NC--SA%204.0-lightgrey)

---

## Daftar Isi

1. [Ringkasan](#1-ringkasan)
2. [Ruang Lingkup dan Batasan](#2-ruang-lingkup-dan-batasan)
3. [Dataset](#3-dataset)
4. [Metodologi](#4-metodologi)
5. [Arsitektur Model](#5-arsitektur-model)
6. [Evaluasi](#6-evaluasi)
7. [Eksperimen Terkontrol](#7-eksperimen-terkontrol)
8. [Panduan Menjalankan](#8-panduan-menjalankan)
9. [Struktur Repositori](#9-struktur-repositori)
10. [Hasil Praktikum](#10-hasil-praktikum)
11. [Referensi dan Lisensi](#11-referensi-dan-lisensi)

---

## 1. Ringkasan

Repositori ini memuat notebook praktikum yang dikerjakan pada Workshop ASLABKOM 2026 (Aslabkom ITPLN, 29 November 2026) dengan pemateri Ir. Pristian Dwi Putra, ST., MT.

Tujuan praktikum adalah membangun model *convolutional neural network* (CNN) yang mengklasifikasikan citra electroluminescence (EL) satu sel surya ke dalam dua kelas, **Sehat** dan **Cacat**, serta menganalisis jenis kesalahan yang dihasilkan model.

| Aspek | Keterangan |
|---|---|
| Tugas | Klasifikasi biner citra |
| Data | ELPV, 2.624 citra satu sel (300 × 300 piksel, grayscale) |
| Model | CNN sederhana, 170.946 parameter |
| Kerangka kerja | TensorFlow 2.21.0 / Keras |
| Fokus analisis | Cacat lolos, alarm palsu, dan pengaruh ambang keputusan |
| Level | Pemula |

### Kompetensi yang dilatih

- Menyusun dan menjelaskan arsitektur neural network (Conv2D, Pooling, Dense, ReLU, Softmax)
- Melatih model dan membaca kurva loss dan akurasi
- Mengevaluasi model dengan confusion matrix, recall, dan tingkat alarm palsu, bukan hanya akurasi
- Merancang dan menafsirkan eksperimen dengan satu perubahan konfigurasi
- Menyatakan keterbatasan hasil secara jujur

---

## 2. Ruang Lingkup dan Batasan

- Model ini adalah **prototipe edukasi**, bukan alat inspeksi operasional.
- Cirata hanya menjadi konteks cerita dan dokumentasi lapangan dari pemateri. Data latih berasal dari **ELPV** dan tidak dinyatakan sebagai data Cirata.
- Citra EL berbeda dari foto ponsel maupun citra termal drone. Satu citra mewakili **satu sel**, bukan satu modul atau satu pembangkit.
- Pengambilan citra EL di lapangan tidak dibahas dalam praktikum ini.
- Data 20% (525 citra: 361 Sehat dan 164 Cacat) berfungsi sebagai **data evaluasi/validasi workshop**. Karena hasilnya dipantau berulang selama training dan eksperimen, data ini **bukan test set akhir yang independen**.
- Penggunaan di lokasi lain memerlukan data lokasi tersebut, test set independen, dan analisis kesalahan tambahan.

---

## 3. Dataset

**ELPV** (Electroluminescence PhotoVoltaic) memuat 2.624 citra sel surya (300 × 300 piksel, hitam-putih) dengan anotasi kemungkinan cacat pada empat tingkat: `0%` (1.508 citra), `33%` (295 citra), `67%` (106 citra), dan `100%` (715 citra).

Untuk tugas dua kelas, notebook menerapkan aturan penyederhanaan label:

| Anotasi dataset | Label | Jumlah Citra |
|:-:|:-:|-:|
| < 0,5 (0 dan 1/3) | Sehat (0) | 1.803 |
| ≥ 0,5 (2
