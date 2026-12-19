
# TUGAS 3 - KLASIFIKASI SENTIMEN ULASAN E-COMMERCE

**Nama:** Alfirahul Mauzi  
**NIM:** 24146008  
**Mata Kuliah:** Natural Language Processing (NLP)  
**Kelas:** O2  

## Deskripsi
Tugas ini bertujuan melakukan klasifikasi sentimen terhadap ulasan produk e-commerce menggunakan algoritma Machine Learning.

## Dataset
Dataset yang digunakan berasal dari Hugging Face:
https://huggingface.co/datasets/dipawidia/ecommerce-product-reviews-sentiment

## Tahapan Pengerjaan
1. Memuat dataset.
2. Melakukan preprocessing teks.
3. Membagi data training dan testing.
4. Melakukan ekstraksi fitur menggunakan TF-IDF.
5. Melatih tiga model klasifikasi:
   - Naive Bayes
   - Logistic Regression
   - SVM (LinearSVC)
6. Melakukan evaluasi model.
7. Membuat Confusion Matrix.

## Hasil Evaluasi
| Model | Accuracy |
|---|---:|
| Naive Bayes | 85.12% |
| Logistic Regression | 85.55% |
| SVM (LinearSVC) | 84.78% |

## Kesimpulan
Logistic Regression memperoleh hasil terbaik dengan Accuracy sebesar 85.55% dibandingkan dua model lainnya.

## File Notebook
Tugas3_Klasifikasi_Sentimen.ipynb
