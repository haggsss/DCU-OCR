# Sistem Cerdas DCU OCR/HTR

## Deskripsi
Sistem ini dikembangkan untuk digitalisasi formulir Daily Check Up (DCU) menggunakan teknologi OCR dan HTR.

## Metode Model
CRNN-BiLSTM-CTC digunakan untuk mengenali teks pada dokumen digital dan simulasi tulisan tangan.

## Dataset
Total 3.000 dokumen:
- 1.000 Excel
- 1.000 PDF Digital
- 1.000 PDF Simulasi Tulisan Tangan

## Tahapan Sistem
1. Input dataset
2. Pengelolaan data
3. Persiapan dokumen
4. Preprocessing citra
5. Training model
6. Pengujian data
7. Evaluasi model

## Hasil Evaluasi
- Exact Accuracy: 95,03%
- CER: 0,0169

## Tools
Python, Google Colab, PyTorch, OpenCV.
