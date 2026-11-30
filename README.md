# EMPIRE V8 — Gemini edition
Deploy as static files to Vercel or GitHub Pages. No build command. Upload index.html and assets/ at root. Obtain a Gemini key from https://aistudio.google.com/apikey. Enter it in settings; it is not persisted. Browser calls Google directly; do not embed a key in public source. Public multi-user deployment needs a server-side proxy with authentication and rate limits.

Generate script and storyboard, copy voice-over, upload MP3/WAV, optionally transcribe, preview, export. Manual mode requires your own script. No generic offline script fallback. Gemini model is editable; availability depends on account. Audio timestamps are AI estimates. Export uses browser MediaRecorder (MP4 where supported, otherwise WebM). Keep tab active. Character rendering remains procedural 3D, not rigged film-quality models. Browser/API/export not end-to-end tested. Audio must be re-uploaded when reopening projects.


V8.1: API key tanpa pembatasan prefix, daftar model dari Google, pilihan otomatis/manual. Key tidak disimpan. Model khusus audio/gambar mungkin tidak cocok untuk JSON. Tidak ada naskah contoh otomatis. Deploy ulang seluruh isi ZIP.

V8.2: timeout 45 detik per permintaan, maksimal tiga model otomatis, status dekat tombol, naskah lama dipertahankan sampai respons valid.
