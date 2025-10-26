# Auralea_13522148_IF5152_TugasIndividuCV

Pipeline Computer Vision untuk Tugas Individu IF5152 - Computer Vision

## Deskripsi Proyek

Proyek ini mengimplementasikan pipeline Computer Vision lengkap yang mencakup:
1. **Image Filtering** - Gaussian dan Median filtering
2. **Edge Detection** - Sobel dan Canny edge detection
3. **Feature Points Detection** - Harris Corner, SIFT, dan FAST
4. **Camera Geometry & Calibration** - Kalibrasi kamera dan transformasi geometri

## Struktur Direktori

```
Auralea_13522148_IF5152_TugasIndividuCV/
├── 01_filtering/
│   ├── filtering.py           # Script filtering
│   └── outputs/               # Hasil output gambar dan parameter
├── 02_edge/
│   ├── edge_detection.py      # Script edge detection
│   └── outputs/               # Edge maps dan tabel threshold
├── 03_featurepoints/
│   ├── feature_detection.py   # Script deteksi feature points
│   └── outputs/               # Marking features dan statistik
├── 04_geometry/
│   ├── camera_geometry.py     # Script kalibrasi dan transformasi
│   └── outputs/               # Overlay transformasi dan matrix parameter
├── 05_laporan.pdf             # Laporan lengkap (akan dibuat)
└── README.md                  # File ini
```

## Instalasi

### Requirements

- Python 3.8 atau lebih tinggi
- pip (Python package manager)

### Instalasi Dependencies

```bash
pip install -r requirements.txt
```

Atau install manual:

```bash
pip install opencv-python numpy scikit-image matplotlib pandas
```

### Dependencies yang Dibutuhkan

- `opencv-python` >= 4.5.0 - Library Computer Vision utama
- `numpy` >= 1.19.0 - Operasi array dan numerik
- `scikit-image` >= 0.18.0 - Menyediakan dataset gambar standar
- `matplotlib` >= 3.3.0 - Visualisasi dan plotting
- `pandas` >= 1.2.0 - Manipulasi data dan export CSV

## Cara Menjalankan

### 1. Image Filtering

```bash
cd 01_filtering
python filtering.py
```

**Output:**
- Gambar hasil filtering (sebelum & sesudah) untuk semua gambar standar
- File `outputs/filter_parameters.csv` berisi parameter filter yang digunakan

**Fitur:**
- Gaussian filtering dengan kernel size 5x5, sigma=1.5
- Median filtering dengan kernel size 5x5
- Visualisasi comparison sebelum-sesudah

### 2. Edge Detection

```bash
cd 02_edge
python edge_detection.py
```

**Output:**
- Edge maps untuk setiap gambar menggunakan Sobel dan Canny
- File `outputs/edge_parameters.csv` berisi threshold dan sampling
- Comparison berbagai threshold Canny pada cameraman.png

**Fitur:**
- Sobel edge detection (gradient magnitude)
- Canny edge detection dengan threshold 50/150
- Eksperimen threshold Canny: (30,90), (50,150), (100,200)

### 3. Feature Points Detection

```bash
cd 03_featurepoints
python feature_detection.py
```

**Output:**
- Gambar dengan marking feature points
- File `outputs/feature_statistics.csv` dan `.txt` dengan statistik detail
- Jumlah features, response values, dan parameter detection

**Fitur:**
- Harris Corner Detection (k=0.04)
- SIFT Feature Detection (keypoints dengan descriptors)
- FAST Feature Detection (threshold=10)

### 4. Camera Geometry & Calibration

```bash
cd 04_geometry
python camera_geometry.py
```

**Output:**
- Gambar overlay dengan corners yang terdeteksi
- File matrix parameter: `camera_matrix.txt`, `distortion_coefficients.txt`
- Transformasi perspektif dan affine
- File `outputs/calibration_report.txt` dengan summary lengkap

**Fitur:**
- Simulasi kalibrasi kamera menggunakan checkerboard pattern
- Corner detection dengan subpixel refinement
- Perspective transformation
- Affine transformation

## Gambar Dataset Standar

Proyek ini menggunakan gambar standar dari scikit-image:

1. **cameraman.png** - Gambar grayscale 512x512, standar dalam Computer Vision
2. **coins.png** - Gambar koin untuk deteksi tepi dan fitur
3. **checkerboard.png** - Pola kotak catur untuk kalibrasi kamera

Gambar-gambar ini dimuat otomatis dari library `skimage.data` tanpa perlu file eksternal.

## Fitur Unik

### 1. Pipeline Terintegrasi
- Semua modul menggunakan gambar standar yang sama untuk konsistensi
- Output terstruktur dengan naming convention yang jelas
- Parameter tracking otomatis untuk setiap eksperimen

### 2. Visualisasi Komprehensif
- Side-by-side comparison untuk setiap operasi
- Multiple threshold/parameter comparison untuk analisis
- High-resolution output (150 DPI) untuk dokumentasi

### 3. Export Multi-Format
- CSV files untuk data tabular (mudah dibuka di Excel)
- TXT files untuk human-readable reports
- NumPy arrays untuk matrix parameters (dapat di-load ulang)

### 4. Statistik Otomatis
- Feature detection statistics (jumlah, response, size)
- Filter parameter logging
- Calibration metrics tracking

### 5. Modular Design
- Setiap modul independent dan dapat dijalankan terpisah
- Object-oriented design untuk extensibility
- Clear separation of concerns

## Troubleshooting

### Import Error: No module named 'cv2'

```bash
pip install opencv-python
```

### Import Error: No module named 'skimage'

```bash
pip install scikit-image
```

### Permission Error saat save file

Pastikan folder outputs/ memiliki write permission, atau jalankan dengan:

```bash
python filtering.py  # Script akan otomatis create folder outputs/
```

## Output Expected

Setelah menjalankan semua script, struktur folder akan menjadi:

```
01_filtering/outputs/
├── cameraman_gaussian.png
├── cameraman_median.png
├── coins_gaussian.png
├── coins_median.png
├── checkerboard_gaussian.png
├── checkerboard_median.png
└── filter_parameters.csv

02_edge/outputs/
├── cameraman_sobel.png
├── cameraman_canny.png
├── cameraman_canny_comparison.png
├── coins_sobel.png
├── coins_canny.png
├── checkerboard_sobel.png
├── checkerboard_canny.png
└── edge_parameters.csv

03_featurepoints/outputs/
├── cameraman_harris_corner.png
├── cameraman_sift.png
├── cameraman_fast.png
├── coins_harris_corner.png
├── coins_sift.png
├── coins_fast.png
├── checkerboard_harris_corner.png
├── checkerboard_sift.png
├── checkerboard_fast.png
├── feature_statistics.csv
└── feature_statistics.txt

04_geometry/outputs/
├── checkerboard_calibration.png
├── checkerboard_perspective_transform.png
├── checkerboard_affine_transform.png
├── camera_matrix.txt
├── distortion_coefficients.txt
├── Perspective_matrix.txt
├── Affine_matrix.txt
├── calibration_parameters.csv
└── calibration_report.txt
```

## Referensi

- OpenCV Documentation: https://docs.opencv.org/
- Scikit-Image Documentation: https://scikit-image.org/
- Computer Vision: Algorithms and Applications (Richard Szeliski)

## Author

**Auralea A S**
NIM: 13522148
IF5152 - Computer Vision
Institut Teknologi Bandung

## Lisensi

Project ini dibuat untuk keperluan akademik Tugas Individu IF5152.
