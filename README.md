<img src="logo.png" width="96" alt="Logo Koeru">

# Koeru

[English below](#in-english)

Kontrol musik dengan suara, untuk Android dan Windows. Ucapkan "play", "skip", "forward", atau cari lagu dengan menyebut judulnya. Bilang "add to queue" lalu judulnya untuk memasukkan lagu ke antrean. Bisa juga dalam bahasa Indonesia: "putar", "jeda", "berikutnya". Bekerja dengan Spotify, YouTube Music, YouTube, dan pemutar lain yang punya tombol media.

Yang juga bisa:

- **Beberapa perintah sekali ucap**, sesudah kata kuncimu: "skip, up, up", atau dengan angka: "up five".
- **Kata buatanmu sendiri** untuk membuka lagu, playlist, aplikasi, atau tautan.
- **HP jadi mikrofon laptop**, lewat WiFi yang sama.
- **Tampilan bahasa Indonesia atau Inggris.**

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

Penjelasan ini juga muncul saat Koeru pertama kali dibuka. Koeru tidak menyalakan mikrofon sebelum kamu menyetujuinya.

- **Suaramu tidak keluar dari perangkatmu.** Perintah dan judul lagu dikenali di sana. Yang tersimpan hanya rekaman yang kamu buat sendiri untuk melatih profil atau membetulkan perintah, dan di HP juga saat mode diagnosa kamu nyalakan. Kalau HP dijadikan mikrofon laptop, suaranya dikirim terenkripsi langsung ke laptopmu lewat jaringan yang sama, tidak lewat internet dan tidak disimpan.
- **Yang dicatat** hanya di perangkatmu: profil suara, perintah buatanmu, pengaturan, angka kepekaan tiap perintah, HP atau laptop yang dihubungkan, favorit, playlist, judul lagu yang kamu dengar, catatan galat, dan di HP juga riwayat perintah. Catatan lagu bisa dimatikan dan dihapus.
- **Internet dipakai untuk** mengecek versi baru di halaman ini sekali sehari (bisa dimatikan), mengunduh pembaruan atau pengenal judul kalau kamu memintanya, dan mencari lagu. Yang dikirim saat mencari hanya teks judulnya. Seperti saat membuka situs biasa, layanan itu melihat alamat internetmu.
- **Janji pembuat Koeru:** tidak ada akun, iklan, atau pelacak. Data kamu tidak dikumpulkan, dijual, atau disalahgunakan, dan pembuat Koeru tidak bisa melihatnya. Laporan masalah hanya sampai kalau kamu sendiri yang membagikannya.
- **Yang perlu kamu jaga:** rekam suara orang lain hanya kalau orangnya setuju. Kunci suara membantu mengabaikan suara orang lain, tapi bukan pengaman.

Pencarian lagu memakai layanan API YouTube. Dengan menyalakannya kamu setuju pada [Ketentuan Layanan YouTube](https://www.youtube.com/t/terms), dan [Kebijakan Privasi Google](https://policies.google.com/privacy) berlaku. Koeru adalah proyek pribadi, tidak terhubung dengan Spotify, YouTube, atau Google.

## Kredit

- Suara Jepang: VOICEVOX:四国めたん / VOICEVOX:春日部つむぎ / VOICEVOX:満別花丸 / VOICEVOX:春歌ナナ / VOICEVOX:猫使アル / VOICEVOX:小夜/SAYO / VOICEVOX:冥鳴ひまり
- Suara Inggris: dibuat dengan Microsoft Edge TTS
- Pengenal judul: Whisper dari OpenAI (MIT), lewat sherpa-onnx (Apache-2.0)
- Pengenal pemilik suara: CAM++ dari 3D-Speaker (Apache-2.0) dan WeSpeaker VoxCeleb (CC BY 4.0)
- Suara manusia untuk melatih pengenal perintah: [Multilingual Spoken Words Corpus](https://mlcommons.org/datasets/multilingual-spoken-words/) dari MLCommons dan [Speech Commands v2](https://arxiv.org/abs/1804.03209) dari Google (keduanya CC BY 4.0), dipotong dan dicampur suara latar
- Pemasang Windows: Inno Setup
- Pustaka: ONNX Runtime (MIT), PyTorch (BSD-3-Clause), Qt for Python (LGPL-3.0), PortAudio (MIT), NumPy, SciPy, dan scikit-learn (BSD-3-Clause)

## In English

Control music with your voice on Android and Windows. Say "play", "skip" or "forward", or find a song by saying its title. Works with Spotify, YouTube Music, YouTube and other players that respond to media keys. The app is available in English and Indonesian, and you can switch in Settings.

- **Several commands in one go** after your wake word: "skip, up, up", or with a number: "up five".
- **Your own words** for opening a song, playlist, app or link.
- **Your phone as the laptop's microphone** over the same WiFi.
- **Voice profiles** that learn your voice on your own device.

**[Download the latest version](https://github.com/Rolzzzzzz/koeru/releases/latest)**

**Android 8.0 or later:** download the `.apk` file, open it, and allow your browser to install it if Android asks.

**Windows 10 or 11:** download `Koeru-Setup-….exe` and open it. If "Windows protected your PC" appears, click **More info**, then **Run anyway**. The warning appears because the app has no publisher certificate yet. It doesn't need admin rights. If you'd rather not install anything, download `Koeru-PC-….zip`, choose **Extract All**, and open `Koeru.exe`.

**Privacy:** your voice doesn't leave your devices. Commands and song titles are recognized there, and only the recordings you make yourself are stored. If you use your phone as a microphone, its sound goes encrypted straight to your laptop over the same network. The internet is used to check this page for new versions once a day (you can turn it off), to download what you ask for, and to search for songs, where only the title text is sent. There are no accounts, ads or trackers. The full text appears the first time you open Koeru.

Song search uses YouTube API Services. By turning it on you agree to the [YouTube Terms of Service](https://www.youtube.com/t/terms), and the [Google Privacy Policy](https://policies.google.com/privacy) applies. Koeru is a personal project and isn't affiliated with Spotify, YouTube or Google.
