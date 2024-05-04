Welcome to the Chika wiki!
.github/workflows
- nama: Pengaturan lingkungan Node.js
  penggunaan: tindakan/setup-node@v4.0.2
  dengan:
    # Atur selalu-auth di npmrc.
    selalu-auth: # opsional, defaultnya salah
    # Versi Spesifikasi versi yang akan digunakan. Contoh: 12.x, 10.15.1, >=10.15.0.
    versi simpul: # opsional
    # File yang berisi spesifikasi versi versi yang akan digunakan. Contoh: package.json, .nvmrc, .node-version, .tool-versions.
    file versi simpul: # opsional
    # Arsitektur target untuk digunakan Node. Contoh: x86, x64. Akan menggunakan arsitektur sistem secara default.
    arsitektur: # opsional
    # Atur opsi ini jika Anda ingin tindakan memeriksa versi terbaru yang tersedia dan memenuhi spesifikasi versi.
    periksa-terbaru: # opsional
    # Registri opsional untuk diatur untuk autentikasi. Akan mengatur registri dalam file .npmrc dan .yarnrc tingkat proyek, dan mengatur auth untuk membaca dari env.NODE_AUTH_TOKEN.
    url registri: # opsional
    # Cakupan opsional untuk mengautentikasi terhadap pendaftar yang tercakup. Akan kembali ke pemilik repositori saat menggunakan registri Paket GitHub (https://npm.pkg.github.com/).
    cakupan: # opsional
    # Digunakan untuk menarik distribusi node dari versi node. Karena ada default, ini biasanya tidak disediakan oleh pengguna. Saat menjalankan tindakan ini di github.com, nilai default sudah cukup. Saat menjalankan GHES, Anda dapat memberikan token akses pribadi untuk github.com jika Anda mengalami pembatasan tarif.
    token: # opsional, de
- Nama : Tembolok
  kegunaan: tindakan/cache@v4.0.2
  dengan:
    # Daftar file, direktori, dan pola wildcard untuk di-cache dan dipulihkan
    jalur:
    # Kunci eksplisit untuk memulihkan dan menyimpan cache
    kunci:
    # Daftar kunci yang diurutkan untuk digunakan untuk memulihkan cache basi jika tidak ada cache yang terjadi pada kunci. Catatan `cache-hit` mengembalikan false dalam kasus ini.
    kunci pemulihan: # opsional
    # Ukuran potongan yang digunakan untuk membagi file besar selama pengunggahan, dalam byte
    unggah-ukuran potongan: # opsional
    # Boolean opsional ketika diaktifkan, memungkinkan pelari windows untuk menyimpan atau memulihkan cache yang dapat dipulihkan atau disimpan masing-masing di platform lain
    aktifkanCrossOsArchive: # opsional, defaultnya salah
    # Gagalkan alur kerja jika entri cache tidak ditemukan
    fail-on-cache-miss: # opsional, defaultnya salah
    # Periksa apakah ada entri cache untuk input yang diberikan (kunci, kunci pemulihan) tanpa mengunduh cache
    hanya pencarian: # opsional, defaultnya salah
    # Jalankan langkah posting untuk menyimpan cache meskipun langkah sebelumnya gagal
    simpan-selalu: # opsional, defaultnya salah
