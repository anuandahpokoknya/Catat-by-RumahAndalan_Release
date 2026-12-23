# Catat by Rumah Andalan — Rilis Resmi Aplikasi

Repositori ini khusus menyimpan **paket instalasi resmi (rilis biner)** untuk **Catat by Rumah Andalan** (*Aplikasi Pengelola Prospek, Shared WhatsApp Inbox, Broadcast & Pencatatan Donasi*), terpisah dari repositori *source code* utama.

> Aplikasi web & pembaruan tampilan/fitur otomatis tersinkron secara *live* melalui `https://catat.rumahandalan.com`. Pemasangan ulang APK/EXE disarankan saat rilis mayor baru atau ketika ada pembaruan modul/konfigurasi *native*.

---

## Unduh Rilis Terbaru (`v2.0.0`)

Silakan unduh file sesuai perangkat Anda melalui halaman [**Releases v2.0.0**](https://github.com/anuandahpokoknya/Catat-by-RumahAndalan_Release/releases/tag/v2.0.0) *(rilis sebelumnya: [v1.0.0](https://github.com/anuandahpokoknya/Catat-by-RumahAndalan_Release/releases/tag/v1.0.0))*:

| Platform | Nama Berkas | Jenis | Ukuran |
| :--- | :--- | :--- | :--- |
| **Android** | [`Catat.by.Rumah.Andalan.v2.0.0.apk`](https://github.com/anuandahpokoknya/Catat-by-RumahAndalan_Release/releases/download/v2.0.0/Catat.by.Rumah.Andalan.v2.0.0.apk) | APK Android (Capacitor) | 8.01 MB |
| **Windows** | [`Catat.by.Rumah.Andalan.v2.0.0.exe`](https://github.com/anuandahpokoknya/Catat-by-RumahAndalan_Release/releases/download/v2.0.0/Catat.by.Rumah.Andalan.v2.0.0.exe) | Installer Setup Windows (NSIS) | 2.57 MB |
| **Windows (Portable)** | [`Catat.by.Rumah.Andalan.v2.0.0.Portable.exe`](https://github.com/anuandahpokoknya/Catat-by-RumahAndalan_Release/releases/download/v2.0.0/Catat.by.Rumah.Andalan.v2.0.0.Portable.exe) | Aplikasi Portable (Tanpa Install) | 12.22 MB |

### Sorotan Pembaruan v2.0.0
- **Shared WhatsApp Inbox (`/duta/inbox` & `/manager/inbox`):** Balas quote, reaksi emoji, voice note, lampiran foto/video/audio/dokumen, Quick Replies, Template Meta terverifikasi, *Donor Context Drawer*, jadwal *follow-up*, *handover* & delegasi dalam tim, serta pemantauan jendela 24 jam + **FEP 7 hari CTWA**.
- **Pelacakan Iklan CTWA & Broadcast (`/manager/broadcast`):** Atribusi iklan Meta hingga ekspor laporan Excel + 4-step Broadcast Wizard dengan ekstraktor data tabular universal.
- **Ruang Tim (`/notes`):** Group Chat Tim & Private DM *real-time* lengkap dengan lampiran terverifikasi, `@mention`, indikator kehadiran online, serta kontrol *mute* notifikasi.
- **Analitik & Motion System v2:** *Bento Home*, *Hub Analitik Kinerja* (*SparklineScrub*, *DateRangeGlide*, *ChartDraw*, *Pipeline Funnel*, *FLIP Leaderboard*), *Privacy Mode*, *Finance Split-Pane Proof Inspector*, *Command Palette (`Ctrl+K`)*, dan *Spotlight Product Tour*.
- **Keamanan & Multi-Tenant WABA:** Pengaturan paket & kuota organisasi, Kalkulator Penawaran Klien, *Meta Embedded Signup*, analitik biaya WABA, serta penguatan keamanan RLS, webhook, ekspor, dan push token.

---

## Panduan Pemasangan

### 1. Android (`Catat.by.Rumah.Andalan.v2.0.0.apk`)
1. Unduh file **`Catat.by.Rumah.Andalan.v2.0.0.apk`** dari halaman Releases.
2. Ketuk file `.apk` yang sudah terunduh; bila diminta izin *Install unknown apps*, aktifkan izin untuk browser/pengelola file Anda.
3. Setelah terpasang, buka aplikasi **Catat** dan masuk menggunakan akun Google/kredensial tim Anda.
4. Izinkan **Notifikasi** agar pemberitahuan *push* (persetujuan akun, inbox WhatsApp, Ruang Tim, dan verifikasi donasi) dapat langsung diterima.

### 2. Windows (`v2.0.0.exe` atau `v2.0.0.Portable.exe`)
- **Mode Installer (`Catat.by.Rumah.Andalan.v2.0.0.exe`):** Jalankan installer, ikuti langkah pemasangan hingga selesai, lalu buka **Catat by Rumah Andalan** dari Start Menu atau Desktop.
- **Mode Portable (`Catat.by.Rumah.Andalan.v2.0.0.Portable.exe`):** Langsung jalankan file `.exe` tanpa perlu proses instalasi.
- *(Catatan: Apabila muncul peringatan **Windows Defender SmartScreen**, klik **More info → Run anyway** karena aplikasi didistribusikan secara internal tanpa sertifikat EV komersial.)*

---

## Verifikasi Integritas Berkas (SHA-256)

Untuk memastikan berkas unduhan asli dan tidak korup, cocokkan *checksum* SHA-256 berikut:

| Berkas | SHA-256 |
| :--- | :--- |
| `Catat.by.Rumah.Andalan.v2.0.0.apk` | `D48FF5D239DFD29CE26C39713F998AADA80F80051182FEBFEC280BC8C0FE7B41` |
| `Catat.by.Rumah.Andalan.v2.0.0.exe` | `B725B520A80E2E1B1EA5FD30FA9C3B053A8AE2E8F884EBEAF128B23923F63B27` |
| `Catat.by.Rumah.Andalan.v2.0.0.Portable.exe` | `6EF4EB0D00881305057E3FB0E58943200548C33752037610347B22FADFA2EEC3` |

Cara memeriksa di PowerShell Windows:
```powershell
Get-FileHash .\Catat.by.Rumah.Andalan.v2.0.0.exe -Algorithm SHA256
```

---

## Dukungan & Kontak
- **Aplikasi Web:** https://catat.rumahandalan.com
- **Email Dukungan:** support@rumahandalan.com
