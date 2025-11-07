# TensorFlow-in-Action
Repositori ini berisi ringkasan materi dan penjelasan teoritis dari buku TensorFlow in Action (Penulis: Thushan Ganegedara). Proyek ini dibuat sebagai bagian dari tugas untuk mereproduksi dan memahami konsep-konsep inti serta implementasi deep learning menggunakan TensorFlow 2.

Semua ringkasan dan komentar teoritis di bawah ini disajikan dalam Bahasa Indonesia.

Ringkasan Konten per Bab
Berikut adalah gambaran umum dari setiap bab yang dibahas dalam repositori ini:

Bab 1: Dunia TensorFlow yang menakjubkan

Pengenalan konseptual tentang apa itu TensorFlow, arsitekturnya sebagai framework end-to-end, dan perbandingan fundamental antara CPU, GPU, dan TPU.

Bab 2: TensorFlow 2

Menyelami inti TensorFlow 2. Bab ini membahas blok bangunan dasar: tf.Variable, tf.Tensor, dan tf.Operation, serta pengenalan mode eager execution vs graph mode (@tf.function).

Bab 3: Keras dan pengambilan data di TensorFlow 2

Fokus pada Keras sebagai API level tinggi di dalam TensorFlow. Memperkenalkan tiga cara membangun model (Sequential, Functional, dan Sub-classing) serta metode pipeline data modern menggunakan tf.data.

Bab 4: Menyelami deep learning

Implementasi praktis pertama dari tiga arsitektur Jaringan Saraf Tiruan (JST) fundamental: Fully Connected Networks (FCN) sebagai Autoencoder, Convolutional Neural Networks (CNN) untuk klasifikasi gambar, dan Recurrent Neural Networks (RNN) untuk prediksi time-series.

Bab 5: State-of-the-art dalam deep learning: Transformers

Pengenalan mendalam tentang arsitektur Transformer. Bab ini membedah konsep inti di balik self-attention (Query, Key, Value), multi-head attention, dan masked self-attention yang menjadi dasar model bahasa modern.

Bab 6: Mengajari mesin melihat: Klasifikasi gambar dengan CNN

Fokus mendalam pada aplikasi CNN. Membahas Exploratory Data Analysis (EDA) untuk gambar, penggunaan ImageDataGenerator, dan implementasi arsitektur canggih (Inception Net v1) dari awal.

Bab 7: Mengajari mesin melihat lebih baik: Meningkatkan CNN dan membuatnya mengaku

Bab ini membahas teknik-teknik vital untuk meningkatkan performa model dan mencegah overfitting, seperti Data Augmentation, Dropout, dan Early Stopping. Juga memperkenalkan Transfer Learning dan Explainable AI (XAI) melalui Grad-CAM.

Bab 8: Membedakan banyak hal: Segmentasi gambar

Beralih dari klasifikasi (satu label per gambar) ke image segmentation (satu label per piksel). Bab ini mencakup arsitektur DeepLabv3, konsep atrous (dilated) convolution, dan metrik evaluasi khusus seperti Mean IoU dan Dice Loss.

Bab 9: Natural language processing dengan TensorFlow: Analisis sentimen

Penerapan deep learning pada teks. Meliputi preprocessing teks (NLTK), word embeddings, penanganan imbalanced data, dan penggunaan Long Short-Term Memory (LSTM) untuk memahami urutan dalam analisis sentimen.

Bab 10: Natural language processing dengan TensorFlow: Language modeling

Fokus pada language modeling (memprediksi kata berikutnya). Memperkenalkan arsitektur Gated Recurrent Unit (GRU), metrik perplexity, dan teknik generasi teks seperti Greedy Decoding vs. Beam Search.

Bab 11: Pembelajaran sequence-to-sequence: Bagian 1

Membangun model sequence-to-sequence (seq2seq) untuk tugas machine translation (Inggris ke Jerman). Memperkenalkan konsep teacher forcing, token SOS/EOS, dan penggunaan layer TextVectorization Keras untuk preprocessing on-the-fly.
