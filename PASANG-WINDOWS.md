# Memasang Takon di Windows

Panduan ini untuk klien pilot (agensi) yang memakai Windows 10 atau Windows 11 64-bit. Waktu yang dibutuhkan: sekitar
5 menit, tergantung kecepatan internet (unduhan ±45 MB).

<!-- Catatan untuk pendamping (tidak tampil di GitHub): label tombol bahasa Indonesia di bawah ditandai
[belum terverifikasi] karena belum dicocokkan di Windows berbahasa Indonesia. Label bahasa Inggris diambil dari layar
SmartScreen yang umum. Cocokkan saat uji Windows pertama (docs/bukti/pasang/windows.md di repo kode), lalu hapus tanda
ini. Berkas ini disalin apa adanya ke repo publik adityafba/takon-rilis sebagai PASANG-WINDOWS.md oleh
scripts/terbitkan-rilis.sh. -->

## Cara 1 (disarankan): satu perintah

1. Tekan tombol **Windows**, ketik `PowerShell`, lalu klik **Windows PowerShell**.
2. Salin perintah di bawah, tempel di jendela biru itu (klik kanan untuk menempel), lalu tekan **Enter**:

   ```
   irm https://github.com/adityafba/takon-rilis/releases/latest/download/pasang-takon.ps1 | iex
   ```

3. Tunggu sampai muncul empat langkah:

   ```
   == Langkah 1 dari 4: Memeriksa komputer Anda ==
   == Langkah 2 dari 4: Mengunduh Takon ==
   == Langkah 3 dari 4: Memeriksa keaslian unduhan dan memasang ==
   == Langkah 4 dari 4: Membuka Takon ==
   ```

4. Browser Anda terbuka ke halaman Takon. Selesai.

Lewat cara ini, layar peringatan biru biasanya **tidak** muncul. Bila muncul, ikuti bagian berikut.

Lain kali, buka Takon dari **Menu Start**: tekan tombol **Windows**, ketik `Takon`, tekan **Enter**.

## Bila muncul layar biru "Windows protected your PC"

Takon belum memiliki sertifikat penerbit berbayar dari Microsoft, jadi Windows memperingatkan Anda saat Takon pertama
kali dijalankan. Ini wajar untuk aplikasi baru. Peringatan ini muncul terutama bila Takon diunduh lewat browser.

**Layar 1 — peringatan pertama.** Jangan klik tombol besar di bawah. Klik tulisan kecil **More info**
(`Info selengkapnya` `[belum terverifikasi]`).

```
┌──────────────────────────────────────────────────────────────┐
│                                                              │
│  Windows protected your PC                                   │
│  (Windows melindungi PC Anda)                                │
│                                                              │
│  Microsoft Defender SmartScreen prevented an unrecognized    │
│  app from starting. Running this app might put your PC at    │
│  risk.                                                       │
│  More info   ◄── klik tulisan ini                            │
│                                                              │
│                                          ┌───────────────┐   │
│                                          │  Don't run    │   │
│                                          └───────────────┘   │
└──────────────────────────────────────────────────────────────┘
```

**Layar 2 — periksa nama aplikasi.** Pastikan tertulis **App: takon.exe**. Penerbit tertulis *Unknown publisher*
(penerbit tidak dikenal); itu wajar untuk Takon saat ini. Lalu klik **Run anyway** (`Tetap jalankan`
`[belum terverifikasi]`).

```
┌──────────────────────────────────────────────────────────────┐
│                                                              │
│  Windows protected your PC                                   │
│                                                              │
│  Microsoft Defender SmartScreen prevented an unrecognized    │
│  app from starting. Running this app might put your PC at    │
│  risk.                                                       │
│                                                              │
│  App:        takon.exe        ◄── pastikan namanya ini       │
│  Publisher:  Unknown publisher                               │
│                                                              │
│                       ┌───────────────┐ ┌───────────────┐    │
│   klik ini ──►        │  Run anyway   │ │  Don't run    │    │
│                       └───────────────┘ └───────────────┘    │
└──────────────────────────────────────────────────────────────┘
```

Bila nama aplikasi **bukan** `takon.exe`, klik **Don't run** dan hubungi pendamping Takon Anda.

Biasanya peringatan ini hanya muncul sekali; berikutnya Takon langsung terbuka.

## Jendela hitam bertuliskan "Takon berjalan"

Saat Takon menyala, muncul jendela hitam kecil bertuliskan **Takon berjalan** dan sebuah alamat. Itu mesin Takon.

- **Biarkan jendela itu terbuka** selama Anda memakai Takon. Boleh diperkecil (klik tanda `–` di pojok kanan atas).
- Untuk menutup Takon, tutup jendela hitam itu.
- Bila halaman Takon di browser tertutup, tekan **Enter** di jendela hitam itu. Alamat baru muncul; salin dan buka di
  browser (berlaku 60 detik, sekali pakai). Atau tutup jendela hitam, lalu buka Takon lagi dari Menu Start.

## Cara 2: unduh berkas zip lewat browser

Gunakan bila Cara 1 tidak bisa (misalnya PowerShell dikunci kantor).

1. Unduh `takon-<versi>-win-x64.zip` dari https://github.com/adityafba/takon-rilis/releases/latest (bagian
   **Assets**).
2. Klik kanan berkas zip → **Properties**. Bila di bagian bawah ada kotak **Unblock**, centang, lalu klik **OK**.
   Langkah ini mencegah layar peringatan di atas.
3. Klik kanan berkas zip → **Extract All…** → pilih folder, misalnya `Documents`, lalu **Extract**.
4. Buka folder `Takon` hasil ekstrak, lalu klik dua kali `takon.exe`. Bila layar biru muncul, ikuti bagian di atas.

Cara 2 tidak membuat pintasan Menu Start. Buka Takon dari folder itu setiap kali.

## Yang tidak akan diminta Takon

- Takon tidak meminta hak Administrator. Bila muncul jendela "Do you want to allow this app to make changes to your
  device?", klik **No** dan hubungi pendamping Takon Anda.
- Takon tidak meminta Anda mematikan antivirus atau Windows Defender.
- Takon hanya bisa dibuka dari komputer ini sendiri, jadi Windows tidak meminta izin jaringan (firewall) untuk Takon.

## Menghapus Takon

1. Tutup jendela hitam Takon.
2. Tekan **Windows + R**, ketik `%LOCALAPPDATA%`, tekan **Enter**, lalu hapus folder `Takon`.
3. Pintasan: tekan **Windows + R**, ketik `%APPDATA%\Microsoft\Windows\Start Menu\Programs`, hapus `Takon`.
4. Catatan dan hasil wawancara Anda ada di `%APPDATA%\Takon`. Hapus folder itu hanya bila Anda ingin menghapus semua
   data Takon (sebaiknya lewat menu **Hapus data** di dalam Takon).
