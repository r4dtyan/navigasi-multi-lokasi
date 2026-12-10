# Proyek 2 — Aplikasi Navigasi Multi Lokasi (SDAA - EC234303)

Aplikasi web simulasi navigasi multi-tujuan berbasis **OpenStreetMap (Leaflet.js)** yang memodelkan jaringan jalan sekitar kampus ITS & Surabaya Timur sebagai **Weighted Undirected Graph**.

## Fitur Utama
1. **Pemilihan Titik Jemput & Multi Titik Antar:** Pengguna memilih 1 titik awal (jemput) dan 2 hingga 5 titik tujuan (antar) langsung di atas peta.
2. **Mode Sesuai Urutan:** Menghitung rute terpendek antar segmen menggunakan **Algoritma Dijkstra** dengan tetap mengikuti urutan titik tujuan yang diklik pengguna.
3. **Mode Otomatis (Greedy Algorithm):** Mengabaikan urutan input pengguna dan selalu memilih titik tujuan belum dikunjungi dengan jarak terpendek dari posisi kurir saat ini (*Nearest Neighbor heuristic*).
4. **Mode Bandingkan:** Menampilkan rute *Sesuai Urutan* dan *Greedy Algorithm* secara bersamaan di peta beserta selisih jarak tempuh (km & persentase).
5. **Inspeksi Struktur Data (Persiapan EAS):** Menampilkan struktur **Adjacency List**, **Shortest Path Tree**, urutan traversal **BFS**, dan **DFS**.

## Link gdrive video: https://drive.google.com/file/d/1Gbwi8L_0jQVZ6_ZFgOS5PCJVVZVqCcZn/view?usp=drive_link

## Cara Menjalankan
1. Clone atau unduh repository ini.
2. Buka file `index.html` langsung menggunakan browser (Chrome/Edge/Firefox) atau jalankan melalui ekstensi **Live Server** di VS Code.

## Simulasi Interaktif
> *(Sematkan rekaman video/GIF demonstrasi aplikasi Anda di sini sebelum pengumpulan di CEITS)*
