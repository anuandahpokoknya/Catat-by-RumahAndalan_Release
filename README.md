# Catat by Rumah Andalan — Rilis Resmi Aplikasi

Repositori ini khusus menyimpan **paket instalasi resmi (rilis biner)** untuk **Catat by Rumah Andalan** (*Aplikasi Pengelola Prospek, Shared WhatsApp Inbox, Broadcast & Pencatatan Donasi*), terpisah dari repositori *source code* utama.

> Aplikasi web & pembaruan tampilan/fitur otomatis tersinkron secara *live* melalui `https://catat.rumahandalan.com`. Pemasangan ulang APK/EXE disarankan saat rilis baru atau ketika ada pembaruan modul/konfigurasi *native*.

---

## Unduh Rilis Terbaru (`v2.1.1`)

Silakan unduh file sesuai perangkat Anda melalui halaman [**Releases v2.1.1**](https://github.com/anuandahpokoknya/Catat-by-RumahAndalan_Release/releases/tag/v2.1.1) *(rilis sebelumnya: [v2.1.0](https://github.com/anuandahpokoknya/Catat-by-RumahAndalan_Release/releases/tag/v2.1.0) · [v2.0.0](https://github.com/anuandahpokoknya/Catat-by-RumahAndalan_Release/releases/tag/v2.0.0) · [v1.0.0](https://github.com/anuandahpokoknya/Catat-by-RumahAndalan_Release/releases/tag/v1.0.0))*:

| Platform | Nama Berkas | Jenis | Ukuran |
| :--- | :--- | :--- | :--- |
| **Android** | [`Catat.by.Rumah.Andalan.v2.1.1.apk`](https://github.com/anuandahpokoknya/Catat-by-RumahAndalan_Release/releases/download/v2.1.1/Catat.by.Rumah.Andalan.v2.1.1.apk) | APK Android (Capacitor) | 8.01 MB |
| **Windows** | [`Catat.by.Rumah.Andalan.v2.1.1.exe`](https://github.com/anuandahpokoknya/Catat-by-RumahAndalan_Release/releases/download/v2.1.1/Catat.by.Rumah.Andalan.v2.1.1.exe) | Installer Setup Windows (NSIS) | 2.57 MB |
| **Windows (Portable)** | [`Catat.by.Rumah.Andalan.v2.1.1.Portable.exe`](https://github.com/anuandahpokoknya/Catat-by-RumahAndalan_Release/releases/download/v2.1.1/Catat.by.Rumah.Andalan.v2.1.1.Portable.exe) | Aplikasi Portable (Tanpa Install) | 12.22 MB |

### Sorotan Pembaruan v2.1.1
- **Langsung ke `/login`:** Aplikasi Android APK & Windows Desktop kini langsung membuka halaman masuk (`/login`) tanpa melewati Landing Page `/`, serta memperbaiki arah tombol *Coba Lagi* saat offline ke `/home`.
- **Atelier Redesign v3 & iOS Action Sheet:** Redesain menyeluruh halaman Login, `/home`, Duta, Finance, Manager, Admin, Broadcast, WA Inbox, Ruang Tim (termasuk kustomisasi wallpaper adaptif), dan pemuatan analitik lebih ringan.
- **WABA Template Builder & Status Real-Time:** Pengelolaan template WhatsApp langsung di `/admin/whatsapp` plus notifikasi webhook saat template disetujui atau ditolak Meta.
- **Halaman `404` Sinematik & Paket Native Terbaru:** Build ulang APK Android serta Windows Installer & Portable EXE terbaru.

---

## Panduan Pemasangan

### 1. Android (`Catat.by.Rumah.Andalan.v2.1.1.apk`)
1. Unduh file **`Catat.by.Rumah.Andalan.v2.1.1.apk`** dari halaman Releases.
2. Ketuk file `.apk` yang sudah terunduh; bila diminta izin *Install unknown apps*, aktifkan izin untuk browser/pengelola file Anda.
3. Setelah terpasang, buka aplikasi **Catat** dan masuk menggunakan akun Google/kredensial tim Anda.
4. Izinkan **Notifikasi** agar pemberitahuan *push* (persetujuan akun, inbox WhatsApp, Ruang Tim, status template WABA, dan verifikasi donasi) dapat langsung diterima.

### 2. Windows (`v2.1.1.exe` atau `v2.1.1.Portable.exe`)
- **Mode Installer (`Catat.by.Rumah.Andalan.v2.1.1.exe`):** Jalankan installer, ikuti langkah pemasangan hingga selesai, lalu buka **Catat by Rumah Andalan** dari Start Menu atau Desktop.
- **Mode Portable (`Catat.by.Rumah.Andalan.v2.1.1.Portable.exe`):** Langsung jalankan file `.exe` tanpa perlu proses instalasi.
- *(Catatan: Apabila muncul peringatan **Windows Defender SmartScreen**, klik **More info → Run anyway** karena aplikasi didistribusikan secara internal tanpa sertifikat EV komersial.)*

---

## Verifikasi Integritas Berkas (SHA-256)

Untuk memastikan berkas unduhan asli dan tidak korup, cocokkan *checksum* SHA-256 berikut:

| Berkas | SHA-256 |
| :--- | :--- |
| `Catat.by.Rumah.Andalan.v2.1.1.apk` | `A0847184F444486871BC8C6CCEBF5F6C9DCE891CCAB33130E4F20B63BC45F1F6` |
| `Catat.by.Rumah.Andalan.v2.1.1.exe` | `10312264A6F133D4E3140B1DEE411B792A91E57055BC0DE669EBC94CCF550671` |
| `Catat.by.Rumah.Andalan.v2.1.1.Portable.exe` | `F0E16BD03584B87D852014DBCE6DB1480A7FA6AC863B3C7E0B0ACDC12E0E1755` |

Cara memeriksa di PowerShell Windows:
```powershell
Get-FileHash .\Catat.by.Rumah.Andalan.v2.1.1.exe -Algorithm SHA256
```

---

## Dukungan & Kontak
- **Aplikasi Web:** https://catat.rumahandalan.com
- **Email Dukungan:** support@rumahandalan.com
