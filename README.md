# Takon

Takon mewawancarai Anda tentang pekerjaan sehari-hari, lalu menyarankan bagian mana yang bisa dibantu asisten AI.
Takon berjalan di komputer Anda sendiri dan memakai AI yang sudah Anda pakai (Claude, ChatGPT, atau Gemini).

Halaman ini hanya tempat **mengunduh** Takon. Anda tidak perlu membaca atau mengubah apa pun di sini.

## Memasang di Mac

1. Buka aplikasi **Terminal**: tekan **Command + Spasi**, ketik `Terminal`, tekan **Enter**.
2. Salin perintah di bawah, tempel di Terminal (**Command + V**), lalu tekan **Enter**:

   ```
   curl -fsSL https://github.com/adityafba/takon-rilis/releases/latest/download/pasang-takon.sh | bash
   ```

3. Tunggu sampai keempat langkah selesai. Browser Anda terbuka ke halaman Takon.

Lain kali, buka Takon dari folder **Aplikasi** di Finder, atau tekan **Command + Spasi** lalu ketik `Takon`.

Butuh macOS 11 atau lebih baru. Fitur bicara (suara) butuh macOS 13.3 atau lebih baru.

## Memasang di Windows

1. Tekan tombol **Windows**, ketik `PowerShell`, lalu klik **Windows PowerShell**.
2. Salin perintah di bawah, tempel di jendela biru itu (klik kanan untuk menempel), lalu tekan **Enter**:

   ```
   irm https://github.com/adityafba/takon-rilis/releases/latest/download/pasang-takon.ps1 | iex
   ```

3. Tunggu sampai keempat langkah selesai. Browser Anda terbuka ke halaman Takon.

Lain kali, buka Takon dari **Menu Start** (ketik `Takon`).

Butuh Windows 10 atau 11, 64-bit. Bila muncul layar biru **"Windows protected your PC"**, atau Anda ingin memasang
tanpa PowerShell, ikuti [panduan pasang Windows](PASANG-WINDOWS.md).

## Apa yang dilakukan perintah pasang

Empat langkah, dan semuanya tampil di layar:

1. **Memeriksa komputer Anda**: Mac dengan chip Apple atau Intel, atau Windows 64-bit.
2. **Mengunduh Takon** dari halaman rilis ini.
3. **Memeriksa keaslian unduhan dan memasang**: sidik berkas (SHA-256) dicocokkan dengan daftar resmi
   `SHA256SUMS.txt`. Bila tidak cocok, berkas tidak dipakai dan tidak ada yang dipasang.
4. **Membuka Takon** di browser Anda.

Takon tidak meminta password komputer atau hak Administrator. Takon tersimpan di folder pengguna Anda
(Mac: `~/Applications/Takon.app`, Windows: `%LOCALAPPDATA%\Takon`).

## Memeriksa keaslian berkas sendiri (opsional)

Perintah pasang sudah memeriksanya. Bila Anda mengunduh berkas zip sendiri dari bagian **Assets** di
[halaman rilis](https://github.com/adityafba/takon-rilis/releases/latest), cocokkan sidiknya dengan baris yang sama
di `SHA256SUMS.txt`:

- Mac (Terminal): `shasum -a 256 ~/Downloads/takon-<versi>-mac-arm64.zip`
- Windows (PowerShell): `Get-FileHash $HOME\Downloads\takon-<versi>-win-x64.zip -Algorithm SHA256`

Deretan huruf dan angka yang muncul harus sama persis dengan yang tertulis di `SHA256SUMS.txt` (huruf besar atau
kecil tidak berpengaruh). Bila berbeda, jangan buka berkas itu dan hubungi pendamping Takon Anda.

## Berkas di setiap rilis

| Berkas | Untuk |
|---|---|
| `takon-<versi>-mac-arm64.zip` | Mac dengan chip Apple (M1 atau lebih baru) |
| `takon-<versi>-mac-x64.zip` | Mac dengan chip Intel |
| `takon-<versi>-win-x64.zip` | Windows 10/11 64-bit |
| `SHA256SUMS.txt` | daftar sidik resmi semua zip |
| `pasang-takon.sh`, `pasang-takon.ps1` | perintah pasang untuk Mac dan Windows |

## Bantuan

Hubungi pendamping Takon Anda. Sebutkan jenis komputer Anda dan, bila ada, pesan terakhir yang tampil di layar.
