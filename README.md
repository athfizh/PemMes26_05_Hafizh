# Pembelajaran Mesin

**D-IV Teknik Informatika · Politeknik Negeri Malang · Semester 5 (TI-3F)**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)

[![GitHub last commit](https://img.shields.io/github/last-commit/athfizh/PemMes26_05_Hafizh?style=flat-square&color=f472b6&label=Last%20Update)](https://github.com/athfizh/PemMes26_05_Hafizh)
[![GitHub repo size](https://img.shields.io/github/repo-size/athfizh/PemMes26_05_Hafizh?style=flat-square&color=60a5fa&label=Repo%20Size)](https://github.com/athfizh/PemMes26_05_Hafizh)

Repository praktikum mata kuliah **Pembelajaran Mesin (Machine Learning)** berbasis notebook (Google Colab / Jupyter), mengacu pada [modul resmi praktikum JTI Polinema](https://polinema.gitbook.io/jti-modul-praktikum-pembelajaran-mesin-mah). Mencakup eksplorasi dan prapengolahan data, ekstraksi fitur, regresi, klasifikasi, klasterisasi, *approximate nearest neighbors*, hingga *neural network*.

> Penomoran folder `JS01`–`JS11` mengikuti urutan sesi perkuliahan aktual dari tim pengajar, sehingga urutannya dapat berbeda dari penomoran pada situs modul referensi.

---

## Struktur Repository

```text
PemMes26_05_Hafizh/
├── JS01/                                     # Pengenalan Pembelajaran Mesin
├── JS02/                                     # Pemahaman & Pra Pengolahan Data
├── JS03/                                     # Ekstraksi & Seleksi Fitur
├── JS04/                                     # Regresi (Linear, Polynomial, SVR)
├── JS05/                                     # Klasifikasi 1 (kNN, Naive Bayes)
├── JS06/                                     # Klasifikasi 2 (SVM, Citra & Suara)
├── JS07/                                     # Klasterisasi (K-Means, DBSCAN)
├── JS08/                                     # Hierarchical Clustering (HDBSCAN)
├── JS09/                                     # Approximate Nearest Neighbors (ANNOY, FAISS, HNSW)
├── JS10/                                     # Artificial Neural Network (Perceptron & ANN)
├── JS11/                                     # Convolutional Neural Network (CNN)
├── KUIS1_244107020030_ATHAULLA_HAFIZH.ipynb  # Evaluasi Kuis 1
└── README.md
```

Konvensi penamaan notebook di tiap folder:
- `JS0X-0Y.ipynb` — notebook lab ke-Y pada modul `JS0X`
- `JS0X-TugasLabZ.ipynb` — notebook tugas lab pada modul `JS0X`

---

## Daftar Modul

| Modul | Topik | Sub-materi Utama | Direktori | Status |
|---|---|---|---|---|
| `JS01` | Pengenalan Pembelajaran Mesin | Konsep dasar, etika, tantangan, lab pengantar | [JS01](./JS01) | Selesai |
| `JS02` | Pemahaman & Pra Pengolahan Data | EDA, cleaning, encoding, scaling (Wisconsin Breast Cancer) | [JS02](./JS02) | Selesai |
| `JS03` | Ekstraksi Fitur | Ekstraksi & seleksi fitur | [JS03](./JS03) | Selesai |
| `JS04` | Regresi | Simple, Multiple, Polynomial, SVR (Medical Insurance) | [JS04](./JS04) | Selesai |
| `JS05` | Klasifikasi 1 | k-Nearest Neighbors (kNN), Naive Bayes | [JS05](./JS05) | Selesai |
| `JS06` | Klasifikasi 2 | SVM (linier, non-linier, RBF), citra wajah, siang-malam, voice gender | [JS06](./JS06) | Selesai |
| `JS07` | Klasterisasi | K-Means, DBSCAN | [JS07](./JS07) | Selesai |
| `JS08` | Hierarchical Clustering | Konsep dasar, HDBSCAN | [JS08](./JS08) | Selesai |
| `JS09` | Approximate Nearest Neighbors | ANNOY, FAISS, HNSW (`hnswlib`) | [JS09](./JS09) | Selesai |
| `JS10` | Artificial Neural Network | Perceptron, MLP / ANN | [JS10](./JS10) | Selesai |
| `JS11` | Convolutional Neural Network | CNN dasar & klasifikasi citra | [JS11](./JS11) | Selesai |
| `JS12` | ML Pipeline & Deployment | Pipeline & penyajian model | — | Coming Soon |

---

## Tech Stack

| Kategori | Teknologi / Pustaka |
|---|---|
| **Language** | Python 3.x |
| **Environment** | Google Colab, Jupyter Notebook |
| **Data Handling** | Pandas, NumPy |
| **Classical ML & Clustering** | scikit-learn, HDBSCAN |
| **Vector Search (ANN)** | ANNOY, FAISS, HNSW (`hnswlib`) |
| **Deep Learning** | TensorFlow / Keras |
| **Visualization** | Matplotlib, Seaborn |

---

## Cara Menjalankan

**Via Google Colab (disarankan):**
1. Buka file `.ipynb` pada folder modul yang diinginkan.
2. Buka melalui [Google Colab](https://colab.research.google.com/) menggunakan tab **GitHub** (`athfizh/PemMes26_05_Hafizh`).
3. Jalankan sel secara berurutan (`Shift + Enter`).

**Secara lokal:**

```bash
git clone https://github.com/athfizh/PemMes26_05_Hafizh.git
cd PemMes26_05_Hafizh
pip install jupyter pandas numpy scikit-learn matplotlib seaborn tensorflow hnswlib faiss-cpu annoy
jupyter notebook
```

---

## Author

**Athaulla Hafizh** — D-IV Teknik Informatika, Politeknik Negeri Malang

[![Email](https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:athaullahafizh@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/athaullahafizh/)
[![Portfolio](https://img.shields.io/badge/Portfolio-111111?style=flat-square&logo=googlechrome&logoColor=white)](https://athfizh.github.io/portofolio-athaulla-hafizh/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/athfizh)
