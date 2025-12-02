# 📘 Project Machine Learning – Support Vector Machine (SVM)
## 🧠 Prediksi Kelulusan Mahasiswa

Notebook ini dibuat untuk menyelesaikan proyek Machine Learning dengan studi kasus **prediksi kelulusan mahasiswa** menggunakan algoritma **Support Vector Machine (SVM)**.

---

## 📌 Deskripsi Proyek

Dataset berisi informasi mahasiswa seperti:

- Jenis Kelamin  
- Status Mahasiswa  
- Umur  
- Status Nikah  
- IPS Semester 1–8  
- IPK  
- Status Kelulusan (Label)  

Tujuan proyek:
1. Melakukan Exploratory Data Analysis  
2. Melakukan preprocessing data  
3. Melatih model SVM (Linear & RBF)  
4. Melakukan hyperparameter tuning  
5. Mengevaluasi model  
6. Membuat fungsi prediksi  

---

## 📂 Cara Menjalankan Notebook

1. Upload dataset `datakelulusanmahasiswa.csv` ke Google Drive
2. Mount Google Drive:

```python
from google.colab import drive
drive.mount('/content/drive')
