# AAS-COMPUTER-VISION
# Indonesian License Plate OCR using Visual Language Model (VLM)

## Deskripsi
Proyek ini melakukan Optical Character Recognition (OCR) pada plat nomor kendaraan Indonesia menggunakan Visual Language Model (VLM) yang dijalankan melalui LM Studio dan diintegrasikan dengan Python.

Model yang digunakan:

- LLaVA 1.6 Mistral 7B
- LM Studio Local Server

Evaluasi dilakukan menggunakan Character Error Rate (CER).

---

## Dataset
Dataset yang digunakan:

Indonesian License Plate Recognition Dataset

https://www.kaggle.com/datasets/juanthomaswijaya/indonesian-license-plate-dataset

Struktur folder:

```text
Indonesian License Plate Recognition Dataset/
│
├── images/
│   ├── train
│   ├── val
│   └── test
│
└── labels/
    ├── train
    ├── val
    └── test
```

---

## Persyaratan

### Install LM Studio
Download:

https://lmstudio.ai/

Install dan jalankan model:

- llava-1.6-mistral-7b

Aktifkan:

Developer → Start Server

Default endpoint:

```text
http://localhost:1234/v1
```

---

## Instalasi
Clone repository:

```bash
git clone https://github.com/USERNAME/license-plate-ocr-vlm.git
cd license-plate-ocr-vlm
```

Install dependency:

```bash
pip install -r requirements.txt
```

---

## Menjalankan Program
Pastikan:

- LM Studio berjalan
- Model sudah loaded
- Server aktif

Jalankan:

```bash
python ocr.py
```

---

## Output
Program menghasilkan:

```text
ocr_results.csv
```

Format output:

```text
image,ground_truth,prediction,CER_score
```

Contoh:

```text
image,ground_truth,prediction,CER_score
test001_1.jpg,B9140BCD,B9140BCD,0.0
test002_1.jpg,BG1352AE,BCG1352AE,0.125
test003_2.jpg,B1995JVK,B1995JVKG,0.125
```

---

## Character Error Rate (CER)
Rumus:

```text
CER = (S + D + I) / N
```

Dimana:

- S = Substitution
- D = Deletion
- I = Insertion
- N = Jumlah karakter ground truth

Implementasi menggunakan library:

```python
from jiwer import cer
```

---

## Hasil
Jumlah data uji:

197 gambar plat nomor.

Contoh hasil:

```text
Ground Truth    Prediction    CER
BG1352AE       BCG13562AE     0.25
B2634UZF       B2634UZF       0.0 
B1995JVK       B1995JVKG128   0.5
B9062VEH       9062YEH        0.25
DD8798KM       DDD3798KM26    0.5 
T1329KC        T1329KC        0.0 
AD8865EE       AD8865EE       0.0 
DK1157AAB      DK1157AAAB     0.1111 
```

Model berhasil membaca sebagian besar plat nomor dengan baik, namun masih ditemukan kesalahan berupa insertion, deletion, dan substitution pada beberapa sampel.
