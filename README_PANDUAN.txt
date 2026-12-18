PANDUAN MENJALANKAN UAS MACHINE LEARNING - Diky Eka Purnomo

Isi folder:
- tugas_UAS_Diky.ipynb : notebook yang sudah diisi dan dijalankan
- Kopi_Data.csv
- Smartphone_Data.csv
- Maze_Map.csv

LANGKAH DI VS CODE (WINDOWS)
1. Ekstrak file ZIP ini ke satu folder, misalnya Desktop\UAS_Machine_Learning_Diky.
2. Buka VS Code.
3. Pilih File > Open Folder, lalu pilih folder hasil ekstrak tersebut.
4. Pastikan Python sudah terpasang. Di terminal VS Code jalankan:
   py --version
5. Pasang extension Python dan Jupyter dari Microsoft pada VS Code (tab Extensions).
6. Buka file tugas_UAS_Diky.ipynb.
7. Jika diminta memilih kernel, pilih Python 3.
8. Pastikan tiga file CSV tetap berada satu folder dengan notebook.
9. Klik Run All pada toolbar notebook.
10. Tunggu seluruh sel selesai. Pastikan tidak ada sel berwarna merah/error.
11. Simpan notebook dengan Ctrl+S. Output dan grafik akan tersimpan di file ipynb.
12. Untuk GitHub, buat repository bernama uas-machine-learning-241011402889, lalu unggah notebook dan ketiga CSV. Buka notebook di GitHub untuk memastikan output/grafik terlihat.

CATATAN
- RANDOM_STATE sudah diisi 89 sesuai dua digit terakhir NIM.
- Implementasi StandardScaler, KMeans, PCA, silhouette_score, GridWorld, QLearning, dan draw_grid dibuat dengan NumPy.
- Scikit-learn hanya digunakan pada bagian Bonus.
- Jika ingin mengubah isi kode, jalankan kembali Run All agar hasil dan analisis sesuai dengan output terbaru.
