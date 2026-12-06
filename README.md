# Pengaruh Penghapusan Stop Word dan Lemmatisasi pada Temu Kembali Lintas Bahasa Indonesia–Bugis

*The Effect of Stop Word Removal and Lemmatization on Indonesian–Bugis Cross-Language Information Retrieval*

## Deskripsi

Repositori ini berisi kode dan data untuk penelitian temu kembali lintas bahasa (*cross-language information retrieval*) dengan **kueri berbahasa Indonesia** dan **dokumen berbahasa Bugis**. Penelitian menguji pengaruh penghapusan *stop word* dan lemmatisasi terhadap kinerja pencarian.

Kueri Indonesia diterjemahkan ke Bugis dengan kamus Indonesia–Bugis, lalu kueri dan dokumen diproses dalam empat skenario, diberi bobot TF-IDF, dan diurutkan dengan Cosine Similarity. Kinerja diukur dengan Precision@10, Recall@10, F1, dan MAP, dan perbedaan antarskenario diuji dengan Wilcoxon Signed-Rank (koreksi Holm).

| Skenario | Penghapusan stop word | Lemmatisasi |
|----------|:---------------------:|:-----------:|
| S1       | Tidak                 | Tidak       |
| S2       | Ya                    | Tidak       |
| S3       | Tidak                 | Ya          |
| S4       | Ya                    | Ya          |

## Struktur Repositori

```
.
├── kode.ipynb                      # notebook utama
├── resource/
│   ├── train(bugis).csv            # dokumen Bugis
│   ├── queri_indonesia.csv         # kueri Indonesia
│   ├── nilai_aktual.csv            # qrels (relevansi kueri–dokumen)
│   ├── kamus_perbaikan_80plus.csv  # kamus Indonesia–Bugis
│   ├── stopword_bugis.csv          # daftar stop word Bugis
│   └── daftar_lemma_bugis.csv      # daftar lemma Bugis
└── README.md
```

## Dataset

| Berkas | Isi | Kolom |
|--------|-----|-------|
| `train(bugis).csv` | 500 dokumen berbahasa Bugis (kalimat pendek) dari NusaX-Senti | `id`, `text` |
| `queri_indonesia.csv` | 30 kueri Indonesia: 10 kueri 2 kata, 10 kueri 3 kata, 10 kueri 4 kata | `qid`, `query_indonesia`, `topik` |
| `nilai_aktual.csv` | 268 pasangan kueri–dokumen relevan (penilaian manual oleh dua penilai) | `qid`, `doc_id` |
| `kamus_perbaikan_80plus.csv` | Kamus Indonesia–Bugis, satu kata Indonesia dapat memiliki beberapa padanan | `kata_indonesia`, `kata_bugis` |
| `stopword_bugis.csv` | 205 stop word Bugis | `kata` |
| `daftar_lemma_bugis.csv` | 5.951 lemma (kata dasar) Bugis | `kata_dasar` |

**Sumber data**

- Dokumen: NusaX-Senti, bagian bahasa Bugis (Winata et al., EACL 2023). <https://github.com/IndoNLP/nusax/tree/main/datasets/sentiment/buginese>
- Kamus, stop word, dan daftar lemma: disusun dari *Kamus Bahasa Bugis-Indonesia, Edisi Revisi* (Balai Bahasa Provinsi Sulawesi Selatan, 2022).
- Kueri dan qrels: disusun dan dinilai oleh peneliti.

## Cara Menjalankan

**1. Prasyarat:** Python 3.9 atau lebih baru dan Jupyter (atau VS Code dengan ekstensi Jupyter).

**2. Clone repositori dan pasang pustaka**

```bash
git clone https://github.com/syberZzz/clir-indonesian-bugis-preprocessing.git
cd clir-indonesian-bugis-preprocessing

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

pip install numpy pandas scipy scikit-learn jupyter
```

**3. Jalankan notebook**

1. Buka `kode.ipynb`.
2. Pastikan path berkas CSV di notebook menunjuk ke folder `resource/`, misalnya `"resource/train(bugis).csv"`.
3. Jalankan semua sel secara berurutan (*Run All*).

**4. Keluaran** (tersimpan di direktori kerja)

- `hasil_perbandingan_S1_S4.csv`: ringkasan metrik tiap skenario
- `skor_per_kueri_S1_S4_panjang.csv` dan `skor_per_kueri_S1_S4_lebar.csv`: skor per kueri
- `hasil_wilcoxon_S1_S4.csv`: hasil uji Wilcoxon dan p-value terkoreksi Holm
