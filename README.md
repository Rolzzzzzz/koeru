<img src="logo.png" width="96" alt="Logo Koeru">

# Koeru

Kontrol musik dengan suara, untuk Android dan Windows. Ucapkan "play", "skip", "forward", atau cari lagu dengan menyebut judulnya. Bisa juga dalam bahasa Indonesia: "putar", "jeda", "berikutnya". Bekerja dengan Spotify, YouTube Music, YouTube, dan pemutar lain yang punya tombol media.

**[Unduh versi terbaru](https://github.com/Rolzzzzzz/koeru/releases/latest)**

## Pasang di HP Android (8.0 ke atas)

1. Di halaman unduhan, ketuk berkas berakhiran `.apk`.
2. Buka berkasnya. Kalau Android bertanya soal sumber tidak dikenal, izinkan untuk browser yang kamu pakai.
3. Buka Koeru dan ikuti panduannya.

## Pasang di Windows 10 atau 11

1. Di halaman unduhan, klik berkas `Koeru-Setup-….exe` (sekitar 270 MB), lalu buka.
2. Kalau muncul "Windows protected your PC", klik **More info**, lalu **Run anyway**. Peringatan itu muncul karena aplikasi ini belum punya sertifikat penerbit.
3. Ikuti langkahnya. Tidak perlu izin admin, dan Koeru muncul di menu Start.

Sudah memakai versi zip? Cukup tekan **Perbarui** di aplikasinya. Kalau mau pindah ke versi yang dipasang, pemasangnya bisa membawa profil dan pengaturan dari folder lamamu.

Tidak mau memasang apa pun? Unduh `Koeru-PC-….zip`, pilih **Extract All**, lalu buka `Koeru.exe` di dalamnya.

Melepasnya lewat **Settings > Apps > Installed apps > Koeru**. Kamu akan ditanya apakah profil suaramu ikut dihapus.

## Memperbarui

Kalau ada versi baru, muncul tombol **Perbarui** di aplikasinya. Profil suara dan pengaturanmu tetap ada. Pengecekan ini bisa dimatikan di Pengaturan.

## Privasi

- Suaramu diproses di perangkatmu sendiri dan tidak dikirim ke mana pun.
- Internet dipakai untuk mengecek versi baru di halaman ini, dan untuk pencarian lagu kalau kamu menyalakannya. Yang dikirim hanya teks judul lagunya.
- Tidak ada akun, iklan, atau pelacak.

Pencarian lagu memakai layanan API YouTube. Dengan menyalakannya kamu setuju pada [Ketentuan Layanan YouTube](https://www.youtube.com/t/terms), dan [Kebijakan Privasi Google](https://policies.google.com/privacy) berlaku. Koeru adalah proyek pribadi, tidak terhubung dengan Spotify, YouTube, atau Google.

## Kredit

- Suara Jepang: VOICEVOX:四国めたん / VOICEVOX:春日部つむぎ / VOICEVOX:満別花丸 / VOICEVOX:春歌ナナ / VOICEVOX:猫使アル / VOICEVOX:小夜/SAYO / VOICEVOX:冥鳴ひまり
- Suara Inggris: dibuat dengan Microsoft Edge TTS
- Pengenal judul: Whisper dari OpenAI (MIT), lewat sherpa-onnx (Apache-2.0)
- Pengenal pemilik suara: CAM++ dari 3D-Speaker (Apache-2.0) dan WeSpeaker VoxCeleb (CC BY 4.0)
- Suara manusia untuk melatih pengenal perintah: [Multilingual Spoken Words Corpus](https://mlcommons.org/datasets/multilingual-spoken-words/) dari MLCommons dan [Speech Commands v2](https://arxiv.org/abs/1804.03209) dari Google (keduanya CC BY 4.0), dipotong dan dicampur suara latar
- Pemasang Windows: Inno Setup
- Pustaka: ONNX Runtime (MIT), PyTorch (BSD-3-Clause), Qt for Python (LGPL-3.0), PortAudio (MIT), NumPy, SciPy, dan scikit-learn (BSD-3-Clause)
