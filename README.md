# K-Means Clustering

Tugas mata kuliah Kecerdasan Komputasional tentang implementasi algoritma K-Means Clustering menggunakan Python.

## Deskripsi

Program ini mendemonstrasikan cara kerja algoritma K-Means Clustering untuk mengelompokkan data ke dalam beberapa cluster. Data yang digunakan adalah data sintetis (buatan) yang digenerate menggunakan library `scikit-learn`.

## Hasil

- **Jumlah data:** 500 titik
- **Jumlah cluster:** 5
- **Inertia:** 149.75 (total jarak titik ke pusat clusternya)
- **Iterasi hingga konvergen:** 17

## Cara Menjalankan

### 1. Google Colab (via Browser)
1. Buka [Google Colab](https://colab.research.google.com)
2. Login dengan akun Google
3. Klik **File → Upload notebook**
4. Pilih file `K_Means_Clustering.ipynb`
5. Klik **Runtime → Run all**
6. Jika muncul peringatan, klik **Run anyway**
7. Tunggu semua cell selesai dijalankan

### 2. Google Colab (via VS Code)
1. Buka VS Code
2. Install ekstensi **Google Colab** (by Google) via Extensions (`Ctrl+Shift+X`)
3. Buka file `K_Means_Clustering.ipynb` di VS Code
4. Klik **Select Kernel** di pojok kanan atas
5. Pilih **Colab → Auto Connect**
6. Login dengan akun Google saat diminta
7. Klik **Run All** di toolbar atas

### 3. VS Code (Lokal)
1. Install [Python](https://python.org/downloads) — centang **Add Python to PATH** saat instalasi
2. Install VS Code di [code.visualstudio.com](https://code.visualstudio.com)
3. Install ekstensi **Python** dan **Jupyter** (by Microsoft) via Extensions (`Ctrl+Shift+X`)
4. Buka terminal di VS Code (`Ctrl+\``) lalu install library:
```
   pip install numpy pandas matplotlib scikit-learn notebook
```
5. Buka file `K_Means_Clustering.ipynb`
6. Klik **Select Kernel** di pojok kanan atas → pilih interpreter Python yang terinstall
7. Klik **Run All** di toolbar atas

## Library yang Digunakan

- `scikit-learn` untuk algoritma K-Means dan generate data
- `numpy` untuk operasi array
- `matplotlib` untuk visualisasi scatter plot
- `pandas` untuk manipulasi data
