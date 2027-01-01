# Praktikum Pembelajaran Mesin: ANN untuk Klasifikasi Diabetes

**Nama:** Mgs. M. Fahim Rahmatullah
**NIM:** 202431168

Kode mengikuti source code yang diberikan asisten praktikum.

## Isi

- `ANN.ipynb`: notebook utama
- `diabetes.csv`: dataset (520 baris, 16 fitur, 1 target `class`)
- `requirements.txt`: pustaka yang dibutuhkan

## Hasil

- Akurasi data latih: 99,45%
- Akurasi data uji: 96,79%
- Prediksi contoh pasien baru: kelas `1`

Sel `GridSearchCV` melatih 180 model, jadi butuh waktu lebih lama dan dapat menampilkan `ConvergenceWarning`.

## Cara Menjalankan

```bash
pip install -r requirements.txt
jupyter notebook ANN.ipynb
```

Jalankan semua sel dari atas ke bawah.
