# Catat by Rumah Andalan — Rilis Resmi Aplikasi

Repositori ini khusus menyimpan **paket instalasi resmi (rilis biner)** untuk **Catat by Rumah Andalan** (*Aplikasi Pengelola Prospek, Shared WhatsApp Inbox, Broadcast & Pencatatan Donasi*), terpisah dari repositori *source code* utama.

> Aplikasi web & pembaruan tampilan/fitur otomatis tersinkron secara *live* melalui `https://catat.rumahandalan.com`. Pemasangan ulang APK/EXE disarankan saat rilis baru atau ketika ada pembaruan modul/konfigurasi *native*.

---

## Unduh Rilis Terbaru (`v2.1.0`)

Silakan unduh file sesuai perangkat Anda melalui halaman [**Releases v2.1.0**](https://github.com/anuandahpokoknya/Catat-by-RumahAndalan_Release/releases/tag/v2.1.0) *(rilis sebelumnya: [v2.0.0](https://github.com/anuandahpokoknya/Catat-by-RumahAndalan_Release/releases/tag/v2.0.0) · [v1.0.0](https://github.com/anuandahpokoknya/Catat-by-RumahAndalan_Release/releases/tag/v1.0.0))*:

| Platform | Nama Berkas | Jenis | Ukuran |
| :--- | :--- | :--- | :--- |
| **Android** | [`Catat.by.Rumah.Andalan.v2.1.0.apk`](https://github.com/anuandahpokoknya/Catat-by-RumahAndalan_Release/releases/download/v2.1.0/Catat.by.Rumah.Andalan.v2.1.0.apk) | APK Android (Capacitor) | 8.01 MB |
| **Windows** | [`Catat.by.Rumah.Andalan.v2.1.0.exe`](https://github.com/anuandahpokoknya/Catat-by-RumahAndalan_Release/releases/download/v2.1.0/Catat.by.Rumah.Andalan.v2.1.0.exe) | Installer Setup Windows (NSIS) | 2.57 MB |
| **Windows (Portable)** | [`Catat.by.Rumah.Andalan.v2.1.0.Portable.exe`](https://github.com/anuandahpokoknya/Catat-by-RumahAndalan_Release/releases/download/v2.1.0/Catat.by.Rumah.Andalan.v2.1.0.Portable.exe) | Aplikasi Portable (Tanpa Install) | 12.22 MB |

### Sorotan Pembaruan v2.1.0
- **Global Mobile Topbar Back & Smart History:** Tombol Kembali (`<`) seragam di pojok kiri atas Mobile Topbar untuk semua halaman bukan-tab utama peran aktif, kembali akurat mengikuti riwayat sesi (`useSmartBack`), dan bersih saat logout.
- **Android Hardware Back LIFO:** Tombol kembali fisik Android menutup modal/drawer, menu *Work*, *Command Palette*, dan room chat mobile bertahap sebelum keluar rute.
- **Fresh Native Binaries:** Build ulang Android APK (`versionCode 2`) serta Windows Installer & Portable EXE terbaru (mencakup seluruh fitur v2.0.0: Shared WhatsApp Inbox, Pelacakan Iklan CTWA, Broadcast WA, Ruang Tim GC/DM, Motion System v2, Analitik, dan Hardening RLS/Keamanan).

---

## Panduan Pemasangan

### 1. Android (`Catat.by.Rumah.Andalan.v2.1.0.apk`)
1. Unduh file **`Catat.by.Rumah.Andalan.v2.1.0.apk`** dari halaman Releases.
2. Ketuk file `.apk` yang sudah terunduh; bila diminta izin *Install unknown apps*, aktifkan izin untuk browser/pengelola file Anda.
3. Setelah terpasang, buka aplikasi **Catat** dan masuk menggunakan akun Google/kredensial tim Anda.
4. Izinkan **Notifikasi** agar pemberitahuan *push* (persetujuan akun, inbox WhatsApp, Ruang Tim, dan verifikasi donasi) dapat langsung diterima.

### 2. Windows (`v2.1.0.exe` atau `v2.1.0.Portable.exe`)
- **Mode Installer (`Catat.by.Rumah.Andalan.v2.1.0.exe`):** Jalankan installer, ikuti langkah pemasangan hingga selesai, lalu buka **Catat by Rumah Andalan** dari Start Menu atau Desktop.
- **Mode Portable (`Catat.by.Rumah.Andalan.v2.1.0.Portable.exe`):** Langsung jalankan file `.exe` tanpa perlu proses instalasi.
- *(Catatan: Apabila muncul peringatan **Windows Defender SmartScreen**, klik **More info → Run anyway** karena aplikasi didistribusikan secara internal tanpa sertifikat EV komersial.)*

---

## Verifikasi Integritas Berkas (SHA-256)

Untuk memastikan berkas unduhan asli dan tidak korup, cocokkan *checksum* SHA-256 berikut:

| Berkas | SHA-256 |
| :--- | :--- |
| `Catat.by.Rumah.Andalan.v2.1.0.apk` | `E453BF6A75D85CA478A6DAF9B086D145785728730534D289BDCAB128BDCDDFDA` |
| `Catat.by.Rumah.Andalan.v2.1.0.exe` | `9723394788AADC86602F58368A229001DDB8854729D2E8C1D269F06FFBA2A29F` |
| `Catat.by.Rumah.Andalan.v2.1.0.Portable.exe` | `3A7498A69D8A6999EAD4905C8AA767ECD89B00CEC9B8EEAD1AB2BC565B334364` |

Cara memeriksa di PowerShell Windows:
```powershell
Get-FileHash .\Catat.by.Rumah.Andalan.v2.1.0.exe -Algorithm SHA256
```

---

## Dukungan & Kontak
- **Aplikasi Web:** https://catat.rumahandalan.com
- **Email Dukungan:** support@rumahandalan.com
