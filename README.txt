GOODFELLAS ORDER MANAGER — PWA PACKAGE (FOUNDATION)

Isi pakej:
- index.html: aplikasi berasaskan prototaip v3.2 yang telah diluluskan
- manifest.webmanifest: metadata pemasangan PWA
- sw.js: cache/offline shell selepas lawatan pertama
- icon-192.png dan icon-512.png: ikon menggunakan logo rasmi yang dibekalkan

PENTING:
1. PWA install dan service worker memerlukan HTTPS (atau localhost). Membuka index.html terus dari Downloads tidak mengaktifkan pemasangan PWA.
2. Hos pakej ini pada hosting HTTPS. GitHub Pages ialah satu pilihan percuma.
3. Data v3.2 yang disimpan dalam localStorage browser tidak berpindah automatik ke domain/hosting baharu. Export backup dari versi lama dan import dalam versi baharu selepas dipasang.
4. Offline shell hanya membolehkan aplikasi dibuka selepas cache pertama. Ia bukan cloud sync.
5. Notifikasi berjadual sehari sebelum delivery belum diaktifkan dalam pakej ini. Notifikasi yang boleh sampai ketika browser/app ditutup memerlukan mekanisme push/backend atau aplikasi Android native dengan penjadualan yang sesuai. Jangan bergantung pada prototaip ini sebagai alarm delivery lagi.
6. Uji import backup sebelum menggunakan aplikasi ini untuk operasi harian.

Langkah ujian asas:
- Hos semua fail di bawah satu folder pada HTTPS.
- Buka index.html menggunakan Chrome Android.
- Pilih menu Chrome > Add to Home screen / Install app.
- Buka aplikasi dari ikon Home Screen.
- Import backup JSON v3.2.
