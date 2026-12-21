# Models DCU OCR/HTR

Folder ini digunakan untuk menyimpan model hasil training sistem cerdas DCU OCR/HTR.

## Arsitektur Model
CRNN-BiLSTM-CTC

## Komponen
- CNN untuk ekstraksi fitur visual.
- BiLSTM untuk pemodelan urutan karakter.
- CTC untuk proses pengenalan urutan teks.

## Hasil Training
- Epoch: 10
- Exact Accuracy: 95,03%
- CER: 0,0169

File bobot model dan checkpoint dapat disimpan pada folder ini.
