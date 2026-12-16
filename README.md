# Watch face Xiaomi Smart Band 10

Folder ini berisi 21 watch face hasil kompilasi. File `.face` adalah paket untuk dipasang; pratinjau GIF menunjukkan animasinya dan PNG memberi gambaran statis.

| Watch face | File | Pratinjau |
|---|---|---|
| Astronot | [astronot.face](astronot.face) | [GIF](astronot_preview.gif) · [PNG](astronot_preview.png) |
| Campfire | [campfire.face](campfire.face) | [GIF](campfire_preview.gif) · [PNG](campfire_preview.png) |
| Cat Nap | [cat_nap.face](cat_nap.face) | [GIF](cat_nap_preview.gif) · [PNG](cat_nap_preview.png) |
| Chibi Diam | [chibi_diam.face](chibi_diam.face) | [GIF](chibi_diam_preview.gif) · [PNG](chibi_diam_preview.png) |
| Chibi Swordsman | [chibi_swordsman.face](chibi_swordsman.face) | [GIF](chibi_swordsman_preview.gif) · [PNG](chibi_swordsman_preview.png) |
| Compass | [compass.face](compass.face) | [GIF](compass_preview.gif) · [PNG](compass_preview.png) |
| Dino | [dino.face](dino.face) | [GIF](dino_preview.gif) · [PNG](dino_preview.png) |
| Frog | [frog.face](frog.face) | [GIF](frog_preview.gif) · [PNG](frog_preview.png) |
| Gears | [gears.face](gears.face) | [GIF](gears_preview.gif) · [PNG](gears_preview.png) |
| Ghost | [ghost.face](ghost.face) | [GIF](ghost_preview.gif) · [PNG](ghost_preview.png) |
| Hourglass | [hourglass.face](hourglass.face) | [GIF](hourglass_preview.gif) · [PNG](hourglass_preview.png) |
| Jellyfish | [jellyfish.face](jellyfish.face) | [GIF](jellyfish_preview.gif) · [PNG](jellyfish_preview.png) |
| Koi | [koi.face](koi.face) | [GIF](koi_preview.gif) · [PNG](koi_preview.png) |
| Lantern | [lantern.face](lantern.face) | [GIF](lantern_preview.gif) · [PNG](lantern_preview.png) |
| Nemo Dory | [nemo_dory.face](nemo_dory.face) | [GIF](nemo_dory_preview.gif) · [PNG](nemo_dory_preview.png) |
| Penguin | [penguin.face](penguin.face) | [GIF](penguin_preview.gif) · [PNG](penguin_preview.png) |
| Robo | [robo.face](robo.face) | [GIF](robo_preview.gif) · [PNG](robo_preview.png) |
| Sakura Girl | [sakura_girl.face](sakura_girl.face) | [GIF](sakura_girl_preview.gif) · [PNG](sakura_girl_preview.png) |
| Smash F | [smash_f.face](smash_f.face) | [GIF](smash_f_preview.gif) · [PNG](smash_f_preview.png) |
| Tarsius | [tarsius.face](tarsius.face) | [GIF](tarsius_preview.gif) · [PNG](tarsius_preview.png) |
| Vinyl | [vinyl.face](vinyl.face) | [GIF](vinyl_preview.gif) · [PNG](vinyl_preview.png) |

`preview_aod.png` adalah pratinjau tampilan AOD. `uji_emulator.png` adalah tangkapan layar pengujian emulator. Keduanya bukan file untuk dipasang.

## Memasang

Pilih file `.face` dari tabel di atas. File pratinjau `.gif` dan `.png` hanya untuk dilihat, bukan untuk dipasang.

### iPhone

Perlu iOS 26.1 atau lebih baru. Band harus sudah terhubung ke Mi Fitness. AstroBox adalah aplikasi pihak ketiga.

1. Unduh file `.face` yang diinginkan ke aplikasi **Files**.
2. Pasang [AstroBox dari App Store](https://apps.apple.com/id/app/astrobox-wearable-toolkit/id6785374105), lalu buka daftar perangkat.
3. Pilih **Import device** dan masuk dengan akun Xiaomi yang sama dengan Mi Fitness.
4. Di band, buka **Pengaturan > Hubungkan ponsel baru** (nama menu dapat berbeda menurut bahasa), lalu aktifkan proses pairing.
5. Pilih band di AstroBox dan setujui permintaan koneksi di band serta iPhone.
6. Di halaman perangkat AstroBox, buka kartu **Watch face**, tekan tombol tambah, lalu pilih file `.face` dari Files. Tunggu sampai transfer selesai.

Jika AstroBox menampilkan `TargetRejected`, buka **Pengaturan iPhone > Bluetooth**, pilih band, tekan **Lupakan Perangkat Ini**, lalu ulangi langkah pairing.

Jika AstroBox meminta login dengan AuthKey, ada workaround yang pernah berhasil: matikan izin Bluetooth untuk Mi Fitness di **Pengaturan > Privasi & Keamanan > Bluetooth** (atau **Pengaturan > App > Mi Fitness**), lalu cari file `MHWCache` di aplikasi Files dan pilih/impor file itu saat diminta AstroBox. Nama atau lokasi file bisa berbeda menurut versi iOS dan Mi Fitness; jika tidak menemukannya, jangan pilih file lain secara acak. Ini bukan langkah wajib dan belum tentu diperlukan di semua perangkat. Perlakukan `MHWCache` seperti AuthKey—jangan kirim atau unggah file tersebut karena mungkin berisi data autentikasi.

### Android

Cara ini memakai [Gadgetbridge](https://f-droid.org/packages/nodomain.freeyourgadget.gadgetbridge/), aplikasi pihak ketiga. Xiaomi Smart Band 10 perlu dipasangkan dengan Gadgetbridge menggunakan *authentication key*. Ikuti [panduan pairing Xiaomi Gadgetbridge](https://gadgetbridge.org/basics/pairing/huami-xiaomi-server/) untuk mengambil dan memasukkan key; key ini bersifat pribadi, jangan kirim atau unggah ke siapa pun.

1. Pasangkan band terlebih dahulu di Mi Fitness dengan akun Xiaomi yang biasa digunakan.
2. Siapkan authentication key mengikuti panduan Gadgetbridge di atas. Jangan **unpair** band dari Mi Fitness atau reset band: tindakan itu dapat membatalkan key.
3. Pasang dan buka Gadgetbridge. Agar tidak berebut koneksi, hentikan Mi Fitness atau cabut izin **Nearby devices**-nya; jangan unpair band dari dalam Mi Fitness.
4. Di Gadgetbridge, tekan **+** untuk mencari band. Jika diminta, tekan lama nama band, masukkan authentication key dengan awalan `0x`, lalu pilih band untuk menyelesaikan pairing. Berikan izin Bluetooth/perangkat di sekitar yang diminta Android.
5. Unduh file `.face` ke ponsel. Buka melalui pengelola berkas dengan memilih **Open with > Gadgetbridge**, lalu tekan **Install**. Jika Gadgetbridge tidak muncul, buka band di Gadgetbridge, masuk ke **Watchfaces**, tekan **+**, dan pilih file tersebut.
6. Setelah transfer selesai, pilih watch face di menu **Watchfaces** Gadgetbridge dan tekan **Set**. Bisa juga tekan lama layar band, geser ke watch face baru, lalu pilih.

Jika gagal tersambung, pastikan Mi Fitness tidak sedang terhubung ke band dan authentication key belum berubah. Lihat bagian pemecahan masalah pada [panduan pairing Gadgetbridge](https://gadgetbridge.org/basics/pairing/huami-xiaomi-server/).
