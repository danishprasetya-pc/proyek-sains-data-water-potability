# Klasifikasi Kelayakan Air Minum Berdasarkan Parameter Kualitas Air Menggunakan Random Forest dan K-Nearest Neighbors (KNN)

Repositori ini berisi seluruh luaran proyek akhir mata kuliah **PAS 242301 – Pengantar Sains Data**, Program Studi Statistika, Fakultas Matematika dan Ilmu Pengetahuan Alam, **Universitas Jenderal Soedirman**, Purwokerto (2026).

- **Dosen Pengampu:**
  - Lutfiah Maharani Siniwi, S.Stat., M.Stat.
  - Dr. Jajang, S.Si., M.Si.

---

## Deskripsi Proyek

Proyek ini menerapkan alur kerja sains data (*data science workflow*) untuk menyelesaikan permasalahan **klasifikasi biner** kelayakan air minum menggunakan dataset sekunder **Water Potability** (`water_potability.xlsx`, lembar kerja `water_potability`). Dataset terdiri atas **3.276 observasi** dan **10 variabel**: **9 fitur numerik kontinu** (`ph`, `Hardness`, `Solids`, `Chloramines`, `Sulfate`, `Conductivity`, `Organic_carbon`, `Trihalomethanes`, dan `Turbidity`) serta **1 variabel target biner** (`Potability`: `0` = Tidak Layak Minum sebanyak 1.998 observasi / 60,99%, `1` = Layak Minum sebanyak 1.278 observasi / 39,01%).

Pada tahap validasi ditemukan total **1.434 nilai hilang (`NaN`)** pada tiga variabel (`Sulfate`: 781, `ph`: 491, `Trihalomethanes`: 162) dan **0 data duplikat**. Untuk mencegah kebocoran data (*data leakage*), pembagian data terstratifikasi **80:20** (`random_state=42`, `stratify=y`) dilakukan terlebih dahulu menjadi **2.620 data latih** dan **656 data uji**, kemudian seluruh prapemrosesan dirangkai di dalam `Pipeline` *scikit-learn*:

1. **K-Nearest Neighbors (KNN):** `SimpleImputer(strategy="median")` → `StandardScaler()` → `KNeighborsClassifier(n_neighbors=5)` (jarak Euclidean).
2. **Random Forest:** `SimpleImputer(strategy="median")` → `RandomForestClassifier(n_estimators=100, max_depth=8, min_samples_split=10, min_samples_leaf=5, random_state=42)`.

### Ringkasan Hasil Evaluasi (Kelas Positif: `1` / Layak Minum)

| Algoritma | Dataset | Accuracy | Precision | Recall | F1-Score |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **KNN (`K = 5`)** | Data Latih | 76,41% | 75,70% | 58,22% | 65,82% |
| **KNN (`K = 5`)** | **Data Uji** | **61,43%** | **50,93%** | **32,03%** | **39,33%** |
| **Random Forest** | Data Latih | 73,40% | 95,77% | 33,27% | 49,38% |
| **Random Forest** | **Data Uji** | **66,46%** | **78,12%** | **19,53%** | **31,25%** |

*Confusion Matrix Data Uji (n = 656):*
- **KNN:** TN = 321, FP = 79, FN = 174, TP = 82
- **Random Forest:** TN = 386, FP = 14, FN = 206, TP = 50

---

## Anggota Kelompok (Kelompok E)

| No. | Nama Anggota | NIM | Peran & Kontribusi Utama |
| :---: | :--- | :---: | :--- |
| 1 | Danish Prasetya | K1D025011 | Perumusan masalah, pemilihan dataset, *data dictionary*, *data understanding* (statistik & visualisasi), BAB I, dan BAB III (deskripsi data) |
| 2 | Aurella Kristy Sitepu | K1D025021 | Validasi data, pembersihan data, pembagian data latih–uji (80:20) bebas *data leakage*, BAB III (diagram alir & prapemrosesan), dan BAB IV (hasil pembersihan) |
| 3 | Ilham Luqmanulhakim | K1D025038 | Seleksi & transformasi fitur, penetapan label target, pemodelan KNN & Random Forest, BAB II (tinjauan pustaka & perhitungan manual), dan BAB IV (hasil pemodelan) |
| 4 | Chelsea Aurelita Andara O | K1D025026 | Evaluasi metrik komprehensif, evaluasi proyek, *data storytelling*, integrasi repositori, BAB IV (pembahasan), BAB V, Lampiran, dan slide presentasi |

---

## Struktur Repositori

```text
proyek-sains-data-water-potability/
├── dataset/
│   └── water_potability.xlsx          # Dataset proyek (lembar kerja: water_potability)
├── kode program python/
│   └── projek_psd.ipynb               # Notebook Python berisi kode, output, visualisasi, dan evaluasi model
├── laporan/
│   └── Laporan_Kelompok_E.pdf         # Laporan akhir lengkap (BAB I–V, Daftar Pustaka, dan Lampiran)
├── slide presentasi/
│   └── Kelompok E_Projek PSD.pdf      # Slide presentasi proyek
└── README.md                          # Deskripsi proyek, anggota, struktur, dan petunjuk menjalankan notebook
```

---

## Petunjuk Menjalankan Notebook

### Pustaka Python yang Dibutuhkan
- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`
- `scikit-learn`
- `openpyxl` (untuk membaca berkas `.xlsx`)

### Opsi 1: Google Colab
1. Unduh berkas `kode program python/projek_psd.ipynb` dan `dataset/water_potability.xlsx` dari repositori ini.
2. Buka [Google Colab](https://colab.research.google.com/), pilih tab **Upload**, lalu unggah `projek_psd.ipynb`.
3. Pada panel **Files** di sisi kiri Google Colab, unggah `water_potability.xlsx` ke direktori kerja aktif (pastikan nama berkas tidak berubah).
4. Jalankan seluruh sel secara berurutan melalui menu **Runtime → Run all**.

### Opsi 2: Lokal (Jupyter Notebook / VS Code)
1. *Clone* repositori ini atau unduh seluruh berkas sebagai ZIP:
   ```bash
   git clone https://github.com/danishprasetya-pc/proyek-sains-data-water-potability.git
   cd proyek-sains-data-water-potability
   ```
2. Pasang pustaka yang diperlukan:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn openpyxl
   ```
3. Buka berkas `kode program python/projek_psd.ipynb` menggunakan Jupyter Notebook atau VS Code.
4. Pastikan jalur baca file di sel *load data* sudah sesuai (`../dataset/water_potability.xlsx`), atau salin `water_potability.xlsx` ke dalam folder `kode program python/` jika kode membaca langsung `"water_potability.xlsx"`.
5. Jalankan ulang seluruh sel dari awal melalui menu **Kernel → Restart & Run All** (atau tombol **Run All** di VS Code).

---

## Sumber Dataset

- **Kadiwal, A. (2021).** *Water quality* [Data set]. Kaggle. [https://www.kaggle.com/datasets/adityakadiwal/water-potability](https://www.kaggle.com/datasets/adityakadiwal/water-potability)
