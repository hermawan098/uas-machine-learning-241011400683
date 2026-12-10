# UAS Machine Learning

**Nama:** BAGUS HERMAWAN
**NIM:** 241011400683
**Kelas:** Reg B

## Ringkasan Hasil

Proyek ini terdiri dari tiga studi kasus, yaitu clustering pada data kopi, reduksi dimensi pada data smartphone, dan pencarian jalur optimal menggunakan Q-Learning pada maze.

### 1. Clustering - Kopi_Data.csv
Dataset kopi dikelompokkan menggunakan algoritma K-Means untuk menemukan pola kemiripan antar sampel kopi. Jumlah cluster optimal ditentukan berdasarkan Elbow Method dan Silhouette Score. Dari hasil pengujian, didapatkan K terpilih sebanyak [ISI K] dengan nilai Silhouette Score sebesar [ISI ANGKA], yang menunjukkan bahwa cluster yang terbentuk sudah cukup terpisah dan memiliki kepadatan yang baik. Setiap cluster memiliki karakteristik yang berbeda berdasarkan fitur-fitur yang ada pada dataset.

### 2. PCA - Smartphone_Data.csv
Pada dataset smartphone dilakukan Principal Component Analysis (PCA) untuk mereduksi dimensi data sekaligus mempertahankan informasi penting di dalamnya. Hasil PCA menunjukkan bahwa komponen utama pertama (PC1) menjelaskan varians sebesar [ISI PC1], sedangkan PC2 menjelaskan sebesar [ISI PC2], sehingga total varians yang dapat dijelaskan oleh dua komponen utama tersebut adalah [ISI TOTAL]. Hal ini menunjukkan bahwa sebagian besar informasi dari dataset dapat direpresentasikan hanya dengan dua komponen utama, sehingga visualisasi dan analisis menjadi lebih sederhana tanpa kehilangan banyak informasi.

### 3. Q-Learning - Maze_Map.csv
Pada studi kasus maze, digunakan algoritma Q-Learning untuk melatih agen dalam menemukan jalur terpendek dari titik awal menuju titik tujuan. Agen belajar melalui proses trial and error dengan memaksimalkan reward yang didapatkan. Setelah proses training, agen berhasil menemukan jalur optimal yaitu [ISI JALUR, contoh: Start -> ... -> Goal] dengan total reward sebesar [ISI REWARD]. Hasil ini menunjukkan bahwa agen telah berhasil mempelajari kebijakan yang optimal untuk menyelesaikan maze.

## Isi File
- `tugas_UAS.ipynb` - Notebook utama berisi kode, output, dan analisis lengkap
- `Kopi_Data.csv` - Dataset untuk clustering
- `Smartphone_Data.csv` - Dataset untuk PCA
- `Maze_Map.csv` - Dataset untuk Q-Learning

## Cara Menjalankan
1. Buka `tugas_UAS.ipynb` di Google Colab / Jupyter Notebook
2. Pastikan semua file .csv berada di folder yang sama
3. Jalankan semua cell dari atas ke bawah (Run All)
