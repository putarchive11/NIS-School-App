# NIS School App — Portal Walimurid & Guru

Prototipe aplikasi sekolah untuk **Nabawi Islamic School** (Yayasan Matahati Nabawi, Rawamangun, Jakarta Timur).
Tema visual mengikuti situs resmi [nabawiislamicschool.sch.id](https://www.nabawiislamicschool.sch.id): biru langit `#069aff`, cyan `#00a2e9`, navy `#1b3f8f`, hijau aksi `#1dbc33`, oranye bulan sabit `#f65f13`, huruf Poppins/Montserrat.

## Fitur (data demo, tanpa backend)

| Peran | Akun demo | Fitur |
|---|---|---|
| Walimurid | `oemar` | Beranda per anak, rapor digital, kalender akademik terfilter per grade, kegiatan, presensi, pengumuman, tagihan |
| Guru | `fauzan` (wali kelas 4A) | Daftar siswa, input nilai (langsung terlihat di rapor walimurid), rekap presensi, pengumuman kelas |
| Admin | `admin` | Ringkasan sekolah, data 48 siswa, tambah agenda kalender, pengumuman sekolah |

Kata sandi bebas (demo). Oemar punya dua anak: Hafizh (4A) dan Aisyah (1A), untuk memperlihatkan filter per grade.

## Menjalankan

Satu berkas `index.html`, tidak perlu build. Buka langsung di browser, atau deploy ke Vercel/Netlify/GitHub Pages sebagai situs statis.

## Rencana produksi

1. Supabase (Postgres + Auth + Storage) dengan Row Level Security: walimurid hanya membaca data anaknya sendiri.
2. Login walimurid lewat nomor HP/OTP, bukan email.
3. Next.js + PWA, lalu dibungkus Capacitor untuk APK.
4. Fase 1 pengumuman & kalender → Fase 2 presensi, nilai, rapor PDF → Fase 3 SPP, chat, dashboard kepsek.
