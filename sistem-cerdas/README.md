
# Sistem Cerdas DCU OCR/HTR

## Deskripsi Proyek
Sistem Cerdas DCU OCR/HTR merupakan bagian dari proyek Capstone yang bertujuan untuk melakukan digitalisasi formulir Daily Check Up (DCU) menggunakan teknologi Optical Character Recognition (OCR) dan Handwritten Text Recognition (HTR).

## Teknologi
Model pengenalan teks yang digunakan adalah CRNN-BiLSTM-CTC.

## Dataset
Total 3.000 dokumen:
- 1.000 Excel
- 1.000 PDF Digital
- 1.000 PDF Simulasi Tulisan Tangan

## Pembagian Dataset
Dataset dibagi menjadi:
- Training: 700 dokumen per format
- Validation: 150 dokumen per format
- Testing: 150 dokumen per format

## Proses Training
Model dilatih menggunakan arsitektur CRNN-BiLSTM-CTC dengan Google Colab dan GPU NVIDIA Tesla T4 selama 10 epoch.

## Hasil Evaluasi
- Exact Accuracy: 95,03%
- Character Error Rate (CER): 0,0169

## Struktur Repository
- `dataset/` — dokumentasi dataset
- `models/` — dokumentasi model
- `notebooks/` — notebook eksperimen Google Colab
- `results/` — hasil evaluasi
- `src/` — source code sistem
- `tools/` — tools dan library
- `docs/` — dokumentasi sistem

## Alur Sistem
1. Input dataset
2. Pengelolaan data
3. Persiapan dokumen
4. Preprocessing citra
5. Training model
6. Pengujian
7. Evaluasi

## Catatan
Evaluasi dilakukan pada tingkat crop/field, bukan keseluruhan formulir. Hasil pengenalan tetap memerlukan verifikasi manusia.
