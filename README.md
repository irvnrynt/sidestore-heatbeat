# SideStore Heartbeat v2

Build SideStore tidak resmi dengan dua perbaikan, dibuat karena iPhone X (iOS 16.7.16) tidak bisa refresh aplikasi dari HP dan login Apple ID selalu gagal. Dibagikan gratis untuk siapa pun yang kena masalah yang sama.

> **English summary:** Unofficial SideStore build with two fixes: (1) the iOS 16 lockdown heartbeat bug that breaks on-device refresh/install (`UnexpectedEof`), and (2) Apple ID login failing with `503 Service Temporarily Unavailable` because Apple's sign-in rejects a client-info string containing `<macOS;...>` — this build sends `<Mac OS X;...>` instead. Download `SideStore-heartbeat-v2.ipa` from the `heartbeat-v2` release, install it once from a computer with iLoader (Import IPA, overwrite — do not delete the old SideStore first), then refresh from the phone over Wi-Fi with a loopback VPN connected. Full login troubleshooting for errors `-22410` / `-29004` is below. Never update SideStore from inside the app or the fixes are lost.

## Yang diperbaiki

1. **Refresh/install dari HP gagal di iOS 16** — bug heartbeat lockdown: iOS tidak menjawab heartbeat Marco/Polo, koneksi provisioning putus (`UnexpectedEof`). Build ini memakai patch heartbeat dari [iosxqpa/SideStore](https://github.com/iosxqpa/SideStore).
2. **Login Apple ID gagal `503 Service Temporarily Unavailable`** — sejak sekitar 20 November 2026, server login Apple menolak identitas klien yang mengandung `<macOS;...>`. Build ini menggantinya jadi `<Mac OS X;...>` secara otomatis.

Teruji di iPhone X, iOS 16.7.16: login berhasil, **Refresh All** berhasil, masa berlaku kembali **7 days**.

## Download

Ambil file **`SideStore-heartbeat-v2.ipa`** dari halaman Release:

**https://github.com/irvnrynt/sidestore-heatbeat/releases/tag/heartbeat-v2**

## Install pertama (butuh komputer sekali)

1. Sambungkan iPhone ke komputer, buka **iLoader**.
2. Pilih **Import IPA**, pilih file `SideStore-heartbeat-v2.ipa`.
3. **Timpa SideStore yang lama, jangan dihapus dulu** — supaya pairing file dan data lama tetap kepakai.
4. Kalau SideStore minta **Pairing File**: buat dari aplikasi **idevice pair** di komputer (mode **Lockdown**), lalu kirim/pilih file `ALTPairingFile.mobiledevicepairing` di SideStore.
5. Di SideStore **Settings**, pastikan Backend = **idevice**, **Use Local VPN** ON.

## Syarat refresh/install dari HP

- **Wi-Fi harus nyala.** Data seluler saja tidak bisa, karena SideStore memakai jaringan lokal.
- VPN loopback harus Connected: **Clash Mi** profil Loopback, atau **LocalDevVPN**.
- Refresh sebelum masa 7 hari habis: nyalakan Wi-Fi + loopback, buka SideStore → **My Apps** → **Refresh All**.
- **Bar hijau penuh + tulisan `7 days` = berhasil.** Tidak ada notifikasi kalau sukses; notifikasi cuma muncul kalau error.

## Login susah? Error `-22410` / `-29004`

Kalau login gagal dengan *"This action could not be completed. Try again. (-22410)"* atau *"environment mismatch (-29004)"*, itu data Anisette basi. Ikuti urutan ini persis — urutan ini yang berhasil pada 23 Desember 2026:

1. SideStore → **Settings** → **Anisette Servers** → pilih server **jkcoxson**. Matikan **Auto Rotation** kalau ada opsinya.
2. **Settings** → **User Customizations** → **Anisette Client Configuration** → scroll ke bawah → **Remote Server Sync** (Fetch) → tunggu selesai → **Save Overrides**.
3. Balik ke **User Customizations** → **Reset adi.pb** → centang keep headers kalau ada pilihannya.
4. **Settings** → **Sign Out**. Di kotak konfirmasi:
   - **Keep signing certificate**: tetap dicentang.
   - **Keep Anisette data**: **hilangkan centangnya** (ini data basi penyebab error).
   - **Keep Anisette headers**: tidak dicentang.
   - **Keep SideSign headers**: tetap dicentang.
5. Tutup SideStore sepenuhnya (force close).
6. Nyalakan Wi-Fi + Clash Mi Loopback sampai Connected.
7. Buka SideStore, login **sekali**. Kalau diminta kode verifikasi 6 digit, masukkan sendiri.

**Jangan login berulang-ulang** kalau masih gagal — Apple bisa mengunci akun sementara. Berhenti, cek lagi langkah 1–4, baru coba sekali lagi.

## Penting

- **Jangan update SideStore dari dalam aplikasi.** Update resmi akan menimpa build ini dan kedua fix hilang. Kalau ada build baru, install lagi lewat iLoader Import IPA.
- Refresh tiap sebelum 7 hari habis, selalu dengan Wi-Fi + loopback nyala.
- IPA ini **tidak berisi data pribadi siapa pun**: tidak ada Apple ID, tidak ada pairing file. Pakai Apple ID dan pairing file HP kamu sendiri.
- Ini build komunitas tidak resmi, bukan dari tim SideStore. Pakai dengan risiko sendiri.

## Kredit

- [SideStore](https://github.com/SideStore/SideStore) — aplikasi aslinya, open source.
- [iosxqpa/SideStore](https://github.com/iosxqpa/SideStore) — patch heartbeat lockdown iOS 16.
- Server Anisette **jkcoxson** — dipakai untuk memperbaiki login.

Semoga membantu. Kalau build ini menyelamatkan iPhone kamu dari bolak-balik colok laptop tiap minggu, itu sudah cukup.
