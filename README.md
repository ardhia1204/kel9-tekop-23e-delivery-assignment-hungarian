# Optimasi Penugasan Kurir terhadap Pesanan Menggunakan Algoritma Hungarian

## Deskripsi
Proyek ini bertujuan untuk mengoptimalkan penugasan kurir terhadap pesanan dengan meminimalkan total jarak menggunakan Algoritma Hungarian. Studi kasus menggunakan dataset pengiriman dan GPS trajectory wilayah Jilin, China.

## Dataset
- **Nama:** Cainiao-AI LaDe-D
- **Wilayah:** Jilin, China
- **Sumber:** [Hugging Face – LaDe-D](https://huggingface.co/datasets/Cainiao-AI/LaDe-D)

## Metode
1. Haversine sebagai baseline perhitungan jarak.
2. Linear Regression (LR) untuk prediksi jarak dan waktu.
3. Polynomial Regression (PR) derajat 2 dan 3.
4. Algoritma Hungarian untuk optimasi penugasan.

## Alur Pengerjaan dan Progres
1. [x] Persiapan dan preprocessing dataset.
2. [x] Pembentukan snapshot kurir dan pesanan.
3. [x] Perhitungan jarak Haversine.
4. [ ] Pembangunan model LR dan PR.
5. [x] Pembentukan cost matrix (Haversine).
6. [x] Optimasi menggunakan Algoritma Hungarian (Haversine).
7. [ ] Evaluasi dan perbandingan hasil antar metode.

**Catatan progres:** Implementasi Algoritma Hungarian from scratch telah dilakukan dan divalidasi menggunakan SciPy. Cost matrix dan optimasi yang tersedia saat ini masih menggunakan Haversine.

## Menjalankan Proyek
Install library yang dibutuhkan:

```bash
pip install -r requirements.txt
```

Kemudian jalankan notebook menggunakan Jupyter Notebook atau Google Colab.
