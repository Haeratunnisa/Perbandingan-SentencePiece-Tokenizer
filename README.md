# Comparison of Subword Tokenization Algorithms (BPE, Unigram, and Syllabic-based BPE) in the Indonesian Cardiovascular Medical Domain

[![Dataset DOI](https://img.shields.io/badge/Dataset_DOI-10.17632%2Fxxxxxxxxxx.1-blue)](https://doi.org/10.17632/xxxxxxxxxx.1)

This repository contains the experimental code and vocabulary models for evaluating the performance of three subword tokenization approaches **Byte-Pair Encoding (BPE)**, **Unigram Language Model**, and **Syllabic-based BPE** on Indonesian cardiovascular medical texts. The evaluation is conducted from two perspectives: language modeling effectiveness using a **GPT-based Mini-LLM** and token boundary alignment with Indonesian morphological and phonological rules.

---

## 📋 Table of Contents
- [Background](#-background)
- [Dataset](#-dataset)
- [Repository Structure](#-repository-structure)
- [Experimental Methodology](#-experimental-methodology)
- [Experimental Results](#-experimental-results)
- [Installation & Usage](#-installation--usage)
- [Citation](#-citation)
- [Future Work](#-future-work)

---

## 🎯 Background

Medical terminology in Indonesian exhibits complex morphological characteristics, combining Latin/Greek loanwords (such as *kardiovaskular*, *aterosklerosis*, and *infark miokard*) with productive Indonesian affixes (such as *penyumbatan*, *pembuluh*, and *komplikasinya*). The choice of tokenization algorithm strongly influences how language models represent these technical terms. This project compares how well standard BPE, Unigram, and syllabification-based BPE (Syllabic-based BPE) preserve the integrity of medical terms while maintaining training efficiency in a compact language model.

---

## 🗂️ Dataset

The Indonesian cardiovascular medical text corpus (`kardiovaskular.txt`) is not included directly in this repository and is published separately on **Mendeley Data** to support academic citation and research reproducibility:

- **Dataset Access:** [Indonesian Cardiovascular Medical Text Corpus — Mendeley Data](https://doi.org/10.17632/xxxxxxxxxx.1) *(DOI link forthcoming)*
- **Topic Coverage:** Epidemiology, pathophysiology, clinical symptoms, risk factors, and clinical management across major cardiovascular diseases (coronary heart disease, acute myocardial infarction, atherosclerosis, hypertension, ischemic and hemorrhagic stroke, heart failure, cardiomyopathy, atrial fibrillation, endocarditis, and peripheral artery disease).

---

## 📁 Repository Structure

```text
├── eksperimen_tokenisasi_medis.ipynb   # Main notebook: preprocessing, tokenizer training, Mini-LLM, & evaluation
├── sp_bpe_2000.vocab                   # Vocabulary list & merge ranks for the BPE model (2,000 tokens)
├── sp_unigram_2000.vocab               # Vocabulary list & log-probability scores for the Unigram model (2,000 tokens)
├── sp_syllabic_bpe_2000.vocab          # Vocabulary list for the Syllabic-based BPE model (2,000 tokens)
└── README.md                           # Project documentation
