
# License Format V1

## Tujuan
Format lisensi untuk mengaktifkan panel reseller pada satu VPS.

## Data lisensi
- license_id: ID unik lisensi.
- account_name: Nama akun hak akses pelanggan.
- vps_ip: IP VPS yang terdaftar.
- expires_at: Tanggal kedaluwarsa dengan format YYYY-MM-DD.
- status: active atau revoked.
- rights: Hak akses yang diberikan.
- signature: Tanda tangan digital lisensi.

## Aturan validasi
1. Nama akun harus cocok dengan data admin.
2. IP VPS harus cocok dengan IP yang terdaftar.
3. Tanggal kedaluwarsa harus masih berlaku.
4. Status lisensi harus active.
5. Tanda tangan digital harus valid.
6. Satu akun hanya boleh terikat pada satu IP VPS.

## Keamanan
- Private key hanya disimpan oleh admin di tempat aman.
- Private key tidak boleh dimasukkan ke GitHub atau VPS pelanggan.
- Installer hanya menggunakan public key untuk verifikasi.
- Lisensi yang kedaluwarsa atau dicabut tidak boleh digunakan untuk aktivasi baru.
- Penolakan lisensi tidak boleh menghentikan layanan VPS yang sudah berjalan.
