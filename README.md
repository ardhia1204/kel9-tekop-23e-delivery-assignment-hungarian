# Optimasi Penugasan Kurir terhadap Pesanan Menggunakan Algoritma Hungarian

## Deskripsi
Proyek ini bertujuan mengoptimalkan penugasan kurir terhadap pesanan dengan meminimalkan total jarak geografis antara lokasi awal kurir dan lokasi tujuan pengiriman. Metode yang digunakan adalah Haversine untuk menghitung jarak geografis dan Algoritma Hungarian untuk memperoleh kombinasi penugasan kurir dan pesanan dengan total jarak minimum. Studi kasus menggunakan dataset LaDe-D (Last-mile Delivery Dataset) dari Cainiao-AI, dengan data pengiriman di wilayah Jilin, China.

## Dataset
- **Nama:** Cainiao-AI LaDe-D
- **Wilayah:** Jilin, China
- **Sumber:** [Hugging Face – LaDe-D](https://huggingface.co/datasets/Cainiao-AI/LaDe-D)
- Data yang digunakan mencakup informasi identitas kurir, koordinat GPS, serta waktu penerimaan dan penyelesaian pengiriman.

## Metode
1. Haversine sebagai baseline perhitungan jarak.
2. Linear Regression (LR) untuk prediksi jarak dan waktu.
3. Polynomial Regression (PR) derajat 2 dan 3.
4. Algoritma Hungarian untuk optimasi penugasan.


## Menjalankan Proyek
1. Clone repository:
git clone https://github.com/ardhia1204/kel9-tekop-23e-delivery-assignment-hungarian.git

2. Masuk ke direktori repository:
cd kel9-tekop-23e-delivery-assignment-hungarian

3. Install library yang dibutuhkan:
pip install -r requirements.txt

4. Jalankan Jupyter Notebook:
jupyter notebook

5. Buka file notebook/optimasi_penugasan_kurir_hungarian.ipynb, kemudian jalankan setiap cell secara berurutan dari awal hingga akhir.
