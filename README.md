# uas-machine-learning-241011402840

## Identitas Mahasiswa
- Nama: M. Al Vizar
- NIM: 241011402840
- Kelas: Reg C
- Mata Kuliah: Machine Learning

## Deskripsi Tugas
Tugas UAS ini membahas implementasi algoritma:
1. K-Means Clustering
2. K-Means dengan PCA
3. Reinforcement Learning menggunakan Q-Learning

## Bagian A - K-Means Clustering
- Jumlah cluster terbaik: 4
- Silhouette Score: 0.6325

## Bagian B - PCA dan K-Means
- Jumlah komponen PCA: 2
- Explained Variance: 78.95%
- Jumlah cluster terbaik: 4
- Silhouette Score: 0.7101
- Kesesuaian hasil clustering PCA dan fitur asli: 98.33%


## Bagian C - Q-Learning

### Deskripsi
Pada bagian ini dilakukan implementasi algoritma Q-Learning menggunakan metode Reinforcement Learning. Robot dilatih untuk menemukan jalur dari titik Start (S) menuju Goal (G) pada lingkungan labirin (Maze_Map.csv).

### Aturan Reward
| Simbol | Keterangan | Reward |
|---|---|---:|
| S / . | Start dan jalan kosong | -1 |
| M | Lumpur | -10 |
| W | Tembok | -1 |
| H | Lubang | -20 |
| G | Goal | +20 |

### Tujuan
- Melatih robot menemukan jalur menuju Goal.
- Mempelajari pengaruh reward dan punishment terhadap keputusan robot.
- Menghindari jalur yang memiliki reward negatif besar.
- Menampilkan hasil pembelajaran Q-Learning.

### Dataset
Maze_Map.csv

### Hasil Eksperimen
Hasil pelatihan, jalur yang ditemukan, dan evaluasi Q-Learning ditampilkan pada notebook tugas_UAS.ipynb.



## Bagian D - Pemahaman Konsep

### D1. Perbedaan Supervised, Unsupervised, dan Reinforcement Learning
Supervised Learning menggunakan data berlabel untuk melatih model, contohnya klasifikasi email spam. Unsupervised Learning menggunakan data tanpa label untuk menemukan pola, contohnya pengelompokan pelanggan berdasarkan kebiasaan belanja. Reinforcement Learning menggunakan interaksi antara agent dan lingkungan dengan sistem reward dan punishment, contohnya robot mencari jalan menuju goal.

### D2. Inertia dan Silhouette Score
Inertia biasanya menurun ketika jumlah cluster bertambah karena data semakin dekat dengan pusat cluster. Jika hanya memilih inertia terkecil, jumlah cluster bisa terlalu banyak. Silhouette Score membantu menilai kekompakan dan pemisahan cluster. Oleh karena itu, kedua metode perlu dipertimbangkan dalam menentukan jumlah cluster terbaik.

### D3. Pengaruh PCA terhadap Interpretasi Cluster
Ketika PCA mengurangi 7 fitur menjadi 2 komponen, sebagian variasi data tidak tercakup dalam dua komponen tersebut. PC1 dan PC2 merupakan gabungan dari fitur-fitur asli, bukan fitur tertentu. Oleh karena itu, interpretasi cluster sebaiknya tetap menggunakan fitur asli seperti harga, RAM, dan baterai agar hasil pengelompokan lebih mudah dipahami.

### D4. Exploration dan Exploitation pada Q-Learning
Exploration adalah proses mencoba aksi baru untuk mencari pengalaman, sedangkan exploitation adalah memilih aksi terbaik berdasarkan Q-value. Jika epsilon selalu bernilai 1, agent akan selalu memilih aksi secara acak. Jika epsilon selalu 0, agent hanya memilih aksi terbaik berdasarkan Q-value sehingga kurang melakukan eksplorasi.

### D5. Pengaruh Perubahan Reward
Jika reward setiap langkah diubah dari -1 menjadi +1, agent akan cenderung mempelajari jalur dengan langkah sebanyak mungkin karena setiap langkah memberikan keuntungan. Hal ini dapat membuat agent kurang fokus mencari jalur terpendek. Desain reward sangat penting karena memengaruhi perilaku dan keputusan agent dalam mencapai tujuan.


## File Repository
- tugas_UAS.ipynb
- Kopi_Data.csv
- Smartphone_Data.csv
- Maze_Map.csv
