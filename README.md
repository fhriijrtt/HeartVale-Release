<div align="center">
  <h1>🏡 Hearthvale - Unduh</h1>
  <p><b>Game desa santai pixel 2D: tebang, tambang, bertani, bangun desa, dan main bareng teman lewat LAN/hotspot atau server.</b></p>

  [![Latest Release](https://img.shields.io/github/v/release/fhriijrtt/HeartVale-Release?label=Latest%20Release&color=E8A33D&style=for-the-badge&logo=github)](https://github.com/fhriijrtt/HeartVale-Release/releases/latest)
  [![Android Support](https://img.shields.io/badge/Android-5.0%2B-3DDC84.svg?style=for-the-badge&logo=android)](https://github.com/fhriijrtt/HeartVale-Release/releases/latest)
  [![Windows](https://img.shields.io/badge/Windows-x64-0078D4.svg?style=for-the-badge&logo=windows)](https://github.com/fhriijrtt/HeartVale-Release/releases/latest)
  [![Godot](https://img.shields.io/badge/Godot-4.3-478CBF.svg?style=for-the-badge&logo=godotengine&logoColor=white)](https://godotengine.org)

  <br>

  **[📥 Unduh APK Versi Terbaru](https://github.com/fhriijrtt/HeartVale-Release/releases/latest/download/Hearthvale.apk)** &bull; **[🌐 Semua Rilis](https://github.com/fhriijrtt/HeartVale-Release/releases)**
</div>

---

## 📲 Unduh

| Berkas Unduhan | Platform | Rekomendasi |
|---|---|---|
| **[Hearthvale.apk](https://github.com/fhriijrtt/HeartVale-Release/releases/latest/download/Hearthvale.apk)** | **Android ARM64 (v8a)** | ⭐ **Utama / Sangat Direkomendasikan** untuk hampir semua HP Android modern. |
| **[Hearthvale-arm32.apk](https://github.com/fhriijrtt/HeartVale-Release/releases/latest/download/Hearthvale-arm32.apk)** | Android ARM 32-bit | Untuk HP Android tipe lama. |
| **[Hearthvale-universal.apk](https://github.com/fhriijrtt/HeartVale-Release/releases/latest/download/Hearthvale-universal.apk)** | Semua arsitektur (ARM + x86) | Untuk emulator PC (BlueStacks, LDPlayer, Nox) dan Chromebook. Lebih besar. |
| **[Hearthvale-windows-setup.exe](https://github.com/fhriijrtt/HeartVale-Release/releases/latest/download/Hearthvale-windows-setup.exe)** | Windows 64-bit | Installer Windows (Setup). Jalankan, ikuti langkahnya, lalu buka lewat pintasan Desktop. |
| **[Hearthvale-linux-server.x86_64](https://github.com/fhriijrtt/HeartVale-Release/releases/latest/download/Hearthvale-linux-server.x86_64)** | Linux x86_64 tanpa layar | Server dedicated untuk mabar (satu berkas biner). |

> [!TIP]
> Tautan `releases/latest/download/...` di atas **selalu otomatis mengunduh versi terbaru** tanpa perlu login GitHub. Ukuran dan daftar perubahan tiap versi ada di halaman rilis. Tidak yakin HP kamu 64-bit atau 32-bit? Coba ARM64 dulu; kalau gagal terpasang ("aplikasi tidak kompatibel"), pakai ARM32 atau universal.

---

## 🧭 Cara Pasang di Android

1. Unduh `Hearthvale.apk`, lalu buka berkasnya. Jika diminta, izinkan *"Pasang dari sumber ini"* untuk browser atau pengelola berkas kamu.
2. Ketuk **Pasang**. Update berikutnya cukup pasang APK versi baru di atasnya, data tetap aman.
3. Buka game, pilih **Buat Dunia**, dan mulai petualangan. Saat menekan **Lanjutkan**, game menanyakan tempat simpan dunia: internal atau eksternal (`Documents/HeartVale/`).

> [!NOTE]
> Jika pemasangan update gagal karena "tanda tangan berbeda" (misalnya APK lama berasal dari build uji), hapus aplikasi lama dulu. Dunia di penyimpanan **internal** ikut terhapus, jadi pindahkan dulu ke penyimpanan eksternal atau ekspor lewat menu **Cadangan & Berbagi**.

## 🪟 Cara Pasang di Windows

1. Unduh `Hearthvale-windows-setup.exe`, lalu jalankan. Tidak perlu hak administrator: game terpasang di `%LOCALAPPDATA%\Programs\Hearthvale` (bisa diganti di langkah installer), lengkap dengan pintasan Desktop, Start Menu, dan uninstaller.
2. Karena penerbitnya belum dikenal Windows, SmartScreen bisa menampilkan peringatan. Pilih **Informasi lebih lanjut**, lalu **Tetap jalankan**.
3. Update berikutnya cukup menjalankan installer versi baru. Dunia tersimpan di folder data pengguna, jadi tidak ikut terhapus.

## 🌐 Main Bareng

- **LAN / hotspot:** satu pemain jadi host (menu Jeda, lalu **Teman**, lalu **Buka**), teman memilih **Gabung Dunia** dan memasukkan kode `XXXX-XXXX` atau alamat `IP:port`. Maksimal 4 pemain.
- **Server dedicated:** unduh `Hearthvale-linux-server.x86_64` di Linux, lalu `chmod +x Hearthvale-linux-server.x86_64` dan jalankan `./Hearthvale-linux-server.x86_64 --headless -- --server --world=dunia.hv --new --port=47822 --password=RAHASIA` (`--new` hanya untuk dunia baru). Port UDP 47821 (penemuan) dan 47822 (game).

## 🆘 Bantuan

Buka tab **Issues** untuk melaporkan masalah. Kalau game tertutup sendiri di HP, buka lagi lalu masuk **Pengaturan → Laporan**, tekan **Salin**, dan tempel isinya ke issue (hanya data perangkat dan catatan teknis, tanpa data pribadi).

---

<div align="center">
  <sub>Repo ini hanya berisi berkas unduhan. Kode sumber tidak dipublikasikan.</sub>
</div>
