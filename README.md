# EMPIRE Creator Studio V7

## GitHub Pages
1. Buat repository GitHub (public untuk Pages gratis).
2. Ekstrak ZIP. Upload isi folder ZIP: index.html, assets/, README.md dan .nojekyll ke root repository.
3. Settings > Pages > Build and deployment > Deploy from a branch > main > / (root) > Save.
4. Buka URL yang ditampilkan GitHub Pages setelah deployment selesai.

## Penggunaan
Pilih tab Naskah, Adegan, Audio, dan Proyek. Buat naskah offline atau gunakan AI dengan key pribadi. Upload MP3/WAV, preview, ekspor. Simpan proyek JSON untuk melanjutkan; audio perlu diunggah ulang.

## Keamanan dan kompatibilitas
Tidak ada server atau API key bawaan. Jangan commit API key. Mode AI mengirim data langsung dari browser ke OpenAI; untuk layanan publik gunakan backend dengan autentikasi dan pembatasan biaya, bukan key bersama. Mode offline tidak membutuhkan API. Ekspor menggunakan MediaRecorder dan Canvas captureStream; dukungan codec, audio, dan performa berbeda antar perangkat. Chrome/Edge desktop disarankan untuk ekspor. Karakter adalah mesh prosedural 3D, bukan model rigged. Subtitle offline menggunakan estimasi waktu; transkripsi online memerlukan API. 
