# Kong Studio — Release

Binary rilis untuk [Kong Studio](https://github.com/bukansembarangkong/kong-studio) (private).
Panel + overlay untuk TikTok Live di Rust + Tauri 2.

## Unduh

Lihat [Releases](https://github.com/bukansembarangkong/kong-studio-release/releases) untuk berkas terbaru.

## Instalasi

1. Unduh `KongStudio-setup-x64.exe` dari release terbaru.
2. Jalankan installer — WebView2 otomatis diunduh bila belum ada.
3. Buka Kong Studio dari Start Menu.
4. Di OBS: Tools → WebSocket Server Settings → centang Enable.
5. Di panel OBS Studio: isi password OBS, klik Sambungkan.
6. Di panel Studio Utama: masukkan @akun TikTok yang sedang live, klik Sambungkan.
7. Di OBS: tambah Browser Source → `http://127.0.0.1:3500/overlay` (1080×1920).

## Ukuran

Binary: 5.54 MB (bandingkan: aplikasi serupa berbasis Node.js ~127 MB).

## Build dari source

Source code di repo private `kong-studio`.

```powershell
cargo run -p livethree
```

## Lisensi

Penggunaan pribadi.
