
# Admin License Workflow V1

## 1. Input Admin
Format:
account_name+vps_ip+DD-MM-YYYY

Contoh:
budireseller+192.0.2.10+10-04-2030

## 2. Validasi Data
- Nama akun wajib unik.
- Satu nama akun hanya untuk satu IP.
- Satu IP hanya untuk satu nama akun.
- Tanggal wajib valid.
- Tanggal disimpan dalam format YYYY-MM-DD.

## 3. Penerbitan Lisensi
- Membuat license_id unik.
- Menetapkan account_name.
- Mengikat lisensi ke vps_ip.
- Menetapkan expires_at.
- Menetapkan status active.
- Menetapkan rights.
- Membuat tanda tangan digital.

## 4. Keamanan
- Hanya admin yang boleh menerbitkan lisensi.
- Private key hanya berada di server admin yang aman.
- Data pelanggan disimpan secara privat.
- Jangan menyimpan data pelanggan atau private key di repositori publik.

## 5. Pencabutan Lisensi
- Hanya admin yang boleh mencabut lisensi.
- Lisensi yang dicabut tidak dapat digunakan untuk aktivasi baru.
- Pencabutan tidak boleh menghentikan layanan VPS yang sudah berjalan.

## 6. Perubahan Data
- Perubahan nama akun atau IP harus melalui admin.
- Perubahan harus divalidasi dan ditandatangani ulang.
- Riwayat perubahan perlu dicatat.
