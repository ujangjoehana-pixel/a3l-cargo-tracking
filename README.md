# A3L Cargo Tracking — PWA Prototype

## Isi paket
- `index.html`: aplikasi simulasi A3L Cargo Tracking v2.0.
- `manifest.json`: identitas PWA dan ikon.
- `service-worker.js`: cache dasar agar aplikasi shell dapat dibuka offline.
- `icons/`: ikon aplikasi.

## Cara menjalankan
PWA memerlukan HTTPS atau localhost. Membuka `index.html` langsung dari file manager (`file://`) tidak mengaktifkan service worker maupun instalasi PWA.

1. Upload seluruh isi folder ini ke repository GitHub.
2. Aktifkan GitHub Pages pada repository tersebut.
3. Buka alamat HTTPS GitHub Pages dari Chrome Android.
4. Pilih menu Chrome `Install app` / `Tambahkan ke layar utama` jika tombol instalasi muncul.

## Catatan penting
- Data shipment dan CRM tetap disimpan di `localStorage` browser masing-masing perangkat.
- Offline cache hanya menyimpan kerangka aplikasi; tidak menyinkronkan data antar perangkat.
- Ini tetap prototype fiktif, bukan sistem resmi A3L dan tidak terhubung ke carrier, GPS, Bea Cukai, atau server perusahaan.
- Jangan memasukkan data customer atau dokumen operasional sungguhan.
