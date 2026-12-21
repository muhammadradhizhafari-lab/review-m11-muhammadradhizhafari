# review-m11-muhammadradhizhafari
**Nama:** Muhammad Radhi Zhafari 
**NPM:** 1052600035
**Mata kuliah:** Implementasi AI – Pertemuan 11

---

## 1. Permasalahan

Meskipun bahasa Indonesia adalah bahasa keempat terbesar di internet, kemajuan riset NLP-nya lambat karena dataset yang tersedia sedikit, tersebar, dan tidak memiliki pembagian data resmi. Akibatnya, hasil penelitian sulit dibandingkan dan diulang (reproduce) oleh peneliti lain.


## 2. Referensi

| | |
|---|---|
| **Judul paper** | IndoNLU: Benchmark and Resources for Evaluating Indonesian Natural Language Understanding |
| **Penulis & tahun** | Bryan Wilie, Karissa Vincentio, Genta Indra Winata, Samuel Cahyawijaya, Xiaohong Li, Zhi Yuan Lim, Sidik Soleman, Rahmad Mahendra, Pascale Fung, Syafri Bahar, Ayu Purwarianti (2020) |
| **Jurnal / konferensi** | Frontiers in Plant Science, Vol. 7, Artikel 1419 |
| **DOI / link paper** | https://doi.org/10.48550/arXiv.2009.05387 |
| **Repositori GitHub** | https://github.com/IndoNLP/indonlu/blob/master/data_utils_notebook/aspect_based_sentiment_analysis.ipynb |

## 3. Metode

Paper ini memakai Transformer pra-latih kontekstual, yaitu IndoBERT (berbasis BERT) dan IndoBERT-lite (berbasis ALBERT) yang dilatih pada korpus Indo4B (~3,58 miliar kata). Pendekatan ini dipilih karena mampu memahami makna kata sesuai konteks kalimatnya secara otomatis, jauh mengungguli word embedding klasik seperti fastText.

## 4. Alur Proses

1. Data: tolok ukur IndoNLU menghimpun 12 tugas lintas domain dan gaya bahasa (formal serta colloquial) dengan pembagian data (splits) baru, dan korpus Indo4B (≈ 23,43 GB / 3,58 miliar kata) dikumpulkan dari berita, ensiklopedia, media sosial, takarir, dan korpus paralel.

2. Pra-pemrosesan: struktur paragraf/kalimat dipertahankan, morfologi asli (afiksasi, reduplikasi, compounding) tidak dilemahkan, info sensitif Twitter disamarkan/dibuang, lalu dibangun vokabulari SentencePiece (BPE) (30.522 untuk IndoBERT; 30.000 untuk IndoBERT-lite).

3. Pemodelan: IndoBERT dan IndoBERT-lite (versi base & large) dilatih dua fase di TPUv3-8 (panjang sekuens 128 lalu 512) dan di-fine-tune pada 12 tugas bersama pembanding (scratch, fastText, mBERT, XLM-MLM, XLM-R).

4. Evaluasi: kinerja diukur dengan macro-averaged F1 dan dirilis bersama kerangka kerja serta papan peringkat publik (IndoBenchmark); rata-rata terbaik mencapai 88,43% pada klasifikasi (IndoBERT-LARGE) dan 81,92% pada pelabelan urutan (XLM-R-LARGE).

## 5. Kelebihan

1. Mencakup 12 tugas NLU bahasa Indonesia lintas domain dan gaya bahasa (formal serta colloquial) dengan pembagian data yang terstandar.
2. Korpus Indo4B (≈ 23,43 GB / 3,58 miliar kata) terbukti lebih efektif dibanding Common Crawl Indonesia yang jauh lebih besar dalam eksperimen fastText.
3. IndoBERT unggul rata-rata pada klasifikasi semantik meski ukurannya 40–60% lebih ringkas dari model multibahasa, sementara IndoBERT-lite menawarkan efisiensi parameter yang kuat.
4. Kode, baseline, kerangka evaluasi, dan papan peringkat dirilis terbuka untuk mendukung reproduktibilitas.

## 6. Keterbatasan
1. Pada beberapa tugas pelabelan urutan yang sarat istilah asing/serapan (seperti POSP, NERGrit, dan FacQA), IndoBERT masih tertinggal dari model multibahasa (XLM-R).
2. Data Twitter dalam Indo4B tidak dibagikan secara publik karena pembatasan kebijakan platform.
3. Pelatihan varian large (seperti IndoBERT-liteLARGE) masih terkendala komputasi sehingga ukuran batch harus diturunkan.

## 7. Insight
Keunggulan model monolingual sangat terasa pada pemahaman semantik bahasa Indonesia, tetapi istilah asing atau entitas lintas domain tetap menuntut perhatian khusus. Untuk mini project, saya perlu menyelaraskan pilihan model dengan karakteristik tugas—misalnya memakai IndoBERT untuk klasifikasi/sentimen bahasa Indonesia, mempertimbangkan model multibahasa jika teks penuh istilah asing, serta menguji efisiensi ukuran model sebelum deployment.

## 8. Uji Coba di Google Colab

<img width="730" height="278" alt="image" src="https://github.com/user-attachments/assets/480f52ae-76cd-4de4-a58e-9851b8285dcf" />

saya masih belum paham bagaimana memasukan file directory tersebut 


## 9. Sumber

1. Wilie, B., Vincentio, K., Winata, G. I., Cahyawijaya, S., Li, X., Lim, Z. Y., Soleman, S., Mahendra, R., Fung, P., Bahar, S., & Purwarianti, A. (2020). IndoNLU: Benchmark and Resources for Evaluating Indonesian Natural Language Understanding. Proceedings of the 1st Conference of the Asia-Pacific Chapter of the Association for Computational Linguistics and the 10th International Joint Conference on Natural Language Processing, 843–857. https://aclanthology.org/2020.aacl-main.85.pdf
2. Papan peringkat dan sumber daya IndoBenchmark: https://indobenchmark.com/
