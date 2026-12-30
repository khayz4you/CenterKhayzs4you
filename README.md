# khayz4you.center

Paket antarmuka website responsif dengan video banner dan QRIS yang diberikan.

## Menjalankan
Buka `index.html` atau unggah seluruh isi folder ke hosting static (misalnya GitHub Pages). Jangan memindahkan folder `assets` dari `index.html`.

## Batasan penting
Ini adalah **frontend**. Data pesanan/riwayat yang terlihat disimpan di `localStorage` browser perangkat yang sedang dipakai, bukan database bersama. Pengajuan deposit membuka WhatsApp admin; unggahan bukti belum tersimpan/terkirim otomatis dari website. Saldo tidak dapat dikreditkan secara aman dari frontend.

Untuk produksi, perlu backend + database + login pengguna + penyimpanan bukti + autentikasi admin server-side. Kode admin tidak boleh ditanam di HTML/JavaScript publik. Status deposit, saldo, blokir pengguna, dan ID unik lintas pengguna harus diproses backend.

Layanan push/bot tidak diimplementasikan sebagai mesin pengiriman pesan. Gunakan hanya untuk komunikasi dengan penerima yang telah memberi izin dan patuhi aturan platform.
