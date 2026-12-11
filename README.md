# Perbandingan Algoritma Tokenisasi Subkata (BPE, Unigram, dan Syllabic-BPE) pada Domain Medis Kardiovaskular Berbahasa Indonesia

[![Dataset DOI](https://img.shields.io/badge/Dataset_DOI-10.17632%2Fxxxxxxxxxx.1-blue)](https://doi.org/10.17632/xxxxxxxxxx.1)

Repositori ini berisi kode eksperimen dan model kosakata (*vocabulary*) untuk mengevaluasi kinerja tiga pendekatan tokenisasi subkata—**Byte-Pair Encoding (BPE)**, **Unigram Language Model**, dan **Syllabic-BPE**—pada teks medis kardiovaskular berbahasa Indonesia. Evaluasi dilakukan dari dua sisi: efektivitas pemodelan bahasa menggunakan **Mini-LLM berbasis GPT** serta kesesuaian batas token terhadap kaidah morfologi dan fonologi bahasa Indonesia.

---

## 📋 Daftar Isi
- [Latar Belakang](#-latar-belakang)
- [Dataset](#-dataset)
- [Struktur Repositori](#-struktur-repositori)
- [Metodologi Eksperimen](#-metodologi-eksperimen)
- [Hasil Eksperimen](#-hasil-eksperimen)
- [Instalasi & Cara Menjalankan](#-instalasi--cara-menjalankan)
- [Sitasi](#-sitasi)
- [Rencana Pengembangan](#-rencana-pengembangan)

---

## 🎯 Latar Belakang

Istilah medis dalam bahasa Indonesia memiliki karakteristik morfologis yang kompleks, menggabungkan serapan Latin/Yunani (seperti *kardiovaskular*, *aterosklerosis*, *infark miokard*) dengan afiksasi produktif bahasa Indonesia (seperti *penyumbatan*, *pembuluh*, *komplikasinya*). Pemilihan algoritma tokenisasi sangat memengaruhi cara model bahasa merepresentasikan istilah teknis tersebut. Proyek ini membandingkan seberapa baik BPE standar, Unigram, dan BPE berbasis pemenggalan suku kata (Syllabic-BPE) dalam mempertahankan keutuhan istilah medis sekaligus menjaga efisiensi pelatihan model bahasa skala kecil.

---

## 🗂️ Dataset

Korpus teks medis kardiovaskular berbahasa Indonesia (`kardiovaskular.txt`) tidak disertakan langsung di dalam repositori ini dan dipublikasikan secara terpisah melalui **Mendeley Data** untuk mendukung sitasi akademik serta reproduktibilitas penelitian:

- **Akses Dataset:** [Korpus Teks Medis Kardiovaskular Berbahasa Indonesia — Mendeley Data](https://doi.org/10.17632/xxxxxxxxxx.1) *(ganti dengan tautan/DOI Mendeley Data Anda)*
- **Cakupan Materi:** Epidemiologi, patofisiologi, gejala klinis, faktor risiko, dan tata laksana berbagai penyakit kardiovaskular (penyakit jantung koroner, infark miokard akut, aterosklerosis, hipertensi, strok iskemik & hemoragik, gagal jantung, kardiomiopati, fibrilasi atrium, endokarditis, serta penyakit arteri perifer).

---

## 📁 Struktur Repositori

```text
├── eksperimen_tokenisasi_medis.ipynb   # Notebook utama: prapemrosesan, pelatihan tokenizer, Mini-LLM, & evaluasi
├── sp_bpe_2000.vocab                   # Daftar kosakata & merge rank model BPE (2.000 token)
├── sp_unigram_2000.vocab               # Daftar kosakata & skor log-probability model Unigram (2.000 token)
├── sp_syllabic_bpe_2000.vocab          # Daftar kosakata model Syllabic-BPE (2.000 token)
└── README.md                           # Dokumentasi proyek
