# pengamat-luar
Pengamat /health dari luar jaringan sendiri, tiap 5 menit lewat GitHub Actions (#94).
Riwayat naik/turun = daftar run workflow `ketuk-health` (success = 200, failure = selain 200).
Tarik riwayat: `gh run list -R symrizals/pengamat-luar -w ketuk-health --json createdAt,conclusion -L 1000`.
Catatan: jadwal GitHub bisa telat/terlewat saat ramai; workflow terjadwal dimatikan GitHub bila repo 60 hari tanpa aktivitas.
