# Fiqih Classroom (kerangka Tahap 1)

Next.js + TypeScript + Supabase. Lolos `next build`. Belum diuji terhadap proyek Supabase sungguhan.

## Menjalankan
1. Buat proyek di supabase.com. Buka SQL Editor, jalankan berurutan isi `supabase/migrations/0001_fiqih_classroom.sql`, `0002_ujian.sql`, lalu `0003_bank_kitab_rubrik.sql`, `0004_pengaturan_kelas.sql`, lalu `0005_ibarah_peta.sql`, lalu `0006_modul_ajar.sql`, lalu `0007_asisten_ai.sql`, lalu `0008_batas_kode_notifikasi.sql`, lalu `0009_pembaca_kitab.sql`, lalu `0010_nis_nilai_asesmen.sql`, `0011_ujian_ditutup.sql`, lalu `0012_kunci_fungsi_pemicu.sql`. Seluruh 12 migrasi sudah diuji terpasang berurutan pada basis data kosong.
2. Salin `.env.example` menjadi `.env.local`, isi URL proyek, kunci **anon** (publik), dan `SUPABASE_SERVICE_ROLE_KEY` (rahasia, hanya dibaca server; jangan diberi awalan NEXT_PUBLIC_, jangan di-commit, jangan dipakai di kode browser). Saat deploy (mis. Vercel) isi variabel yang sama di pengaturan lingkungan server.
3. `npm install` lalu `npm run dev`, buka http://localhost:3000
4. Daftar sebagai siswa lewat aplikasi. Untuk menjadikan seseorang guru, jalankan di SQL Editor:
   `update profiles set role='guru' where id=(select id from auth.users where email='guru@sekolah.sch.id');`
5. Pada Supabase, atur Authentication: tentukan apakah konfirmasi email diwajibkan.

## Administrator pertama
Setelah mendaftar lewat aplikasi, jadikan akun itu administrator lewat SQL Editor:
`update profiles set role='admin' where id=(select id from auth.users where email='admin@sekolah.sch.id');`
Selanjutnya administrator membuat akun guru dari halaman Administrator.

## Format soal ujian (menu Ujian guru)
Satu blok per soal, dipisah baris kosong. Baris pertama `[jenis] pertanyaan` (jenis: pg, bs, isian, uraian, terjemah, analisis; tanpa tanda = pg). Opsional: `bobot: 2` dan `# penjelasan`.

    Hukum shalat lima waktu?
    *Wajib
    Sunah
    Mubah
    bobot: 2
    # Kewajiban setiap muslim mukalaf

    [bs] Niat termasuk rukun shalat.
    kunci: Benar

    [isian] Arti kata طهارة?
    kunci: bersuci | kesucian

    [uraian] Jelaskan perbedaan rukun dan syarat.
    pedoman: rukun bagian dari shalat; syarat di luar shalat
    bobot: 6

Pilihan ganda, benar/salah, dan isian dikoreksi otomatis di server (isian cocok dengan salah satu jawaban, tanpa membedakan huruf besar kecil). Uraian, terjemah, dan analisis HARUS dinilai guru; nilai akhir baru muncul setelah itu.

## Menjalankan pengujian
- `npm test`: 15 pengujian halaman (komponen) dengan klien Supabase tiruan di memori. Ini menguji kode halaman (alur, format data yang dikirim, penanganan galat), bukan aturan akses basis data.
- `tests/*.sql` dan `tests/*.sh`: pengujian aturan akses basis data (lihat `tests/README.md`).
- `npx tsx tests/13_impor_logika.test.ts` dan `tests/15_asisten.test.ts`: logika server dengan klien tiruan.

## Catatan privasi dan keamanan
- **Menutup ujian** mengakhiri kesempatan mengerjakan: siswa tidak bisa lagi memulai atau mengirim, tetapi tetap melihat soal, nilai, dan pembahasan miliknya. Tutup setelah waktu pengerjaan selesai. Jika ada siswa yang jawabannya belum terkirim, terbitkan kembali sementara agar ia dapat mengirim.
- Asisten AI mengirim pertanyaan dan materi terkait ke layanan AI pihak ketiga. Siswa diminta menyetujui pemberitahuan sebelum bertanya; sekolah sebaiknya memberi tahu orang tua/wali dan memastikan kebijakan data sekolah mengizinkannya. Aplikasi tidak menyimpan isi pertanyaan, hanya jumlah pemakaian harian.
- Kode kelas: setelah 8 tebakan salah dalam 15 menit, pengguna diblokir 15 menit (diuji). Siswa tetap perlu disetujui guru.
- Daftar besar (nilai, kehadiran, percobaan ujian, pengumpulan) diambil per 1000 baris sampai habis (`src/lib/semua.ts`), karena API membatasi 1000 baris per permintaan; tanpa itu laporan menghitung dari data terpotong (dibuktikan: 2500 baris terbaca 1000, dengan perbaikan terbaca 2500).
- Pencadangan dan pemulihan tidak dibuat oleh aplikasi; atur di Supabase.

## Yang sudah ada
NIS siswa (disimpan terpisah; terbaca hanya oleh siswa itu dan guru kelasnya, tidak oleh administrator) dan nilai asesmen per mata pelajaran (mis. STS) yang diimpor dari CSV dengan pencocokan lewat NIS, pratinjau sebelum simpan, dan penolakan nilai di luar 0–100. Impor siswa menerima kolom keempat `nis`.
Pembaca kitab untuk siswa (menu Kitab): daftar bagian kitab yang dibagikan guru, pencarian Arab tanpa harakat, ukuran huruf yang bisa diatur, tampilkan/sembunyikan terjemahan, penanda, catatan pribadi (hanya pemiliknya yang dapat membaca; guru pun tidak), riwayat baca dan kartu "Lanjutkan belajar" di beranda. Mode Belajar: kosakata yang diketuk menampilkan arti, makna, istilah fikih, penjelasan bersumber, dalil dengan label verifikasi, contoh. Mode Latihan: pertanyaan dijawab dulu, baru pembahasan dapat dibuka; jawaban tidak disimpan. Guru membagikan analisis lewat tombol "Bagikan ke siswa"; siswa membaca lewat tampilan khusus tanpa kolom catatan guru, dan hanya bila bagian kitabnya ada pada materi yang sudah terbit di kelasnya.
Notifikasi dalam aplikasi untuk siswa (materi baru, tugas baru beserta tenggat, ujian tersedia, nilai tugas dipublikasikan) dibuat oleh pemicu basis data hanya untuk anggota yang disetujui; draf tidak memicu. Dasbor ringkas: guru (kelas, siswa, menunggu persetujuan, materi terbit, tugas belum dinilai, ujian menunggu nilai) dan siswa (kelas, tugas belum dikumpulkan, ujian belum dikerjakan, notifikasi).
Asisten AI (opsional). Guru: menu Asisten AI memakai analisis ibarah yang dipilih sebagai satu-satunya sumber isi kitab (penjelasan, soal, contoh kasus, rubrik, ringkasan; hasil berupa draf). Siswa: tombol Tanya muncul hanya pada materi yang gurunya mengaktifkan "Asisten AI" dan hanya memakai materi itu (teks kitab terkait, catatan guru, syarah yang dibagikan); kunci ujian, syarah yang belum dibagikan, dan data siswa lain tidak pernah dikirim ke model. Aturan sistem: tidak mengarang teks kitab, ayat, hadis, ulama, atau halaman; membedakan isi materi dari "Penjelasan AI"; kerangka Mazhab Syafi'i; materi diperlakukan sebagai data (anti suntikan perintah); siswa dibimbing, bukan diberi jawaban tugas. Batas harian per pengguna (AI_LIMIT_SISWA, AI_LIMIT_GURU) dihitung atomik di basis data; isi pertanyaan tidak disimpan. Tanpa ANTHROPIC_API_KEY semua fitur lain tetap berjalan. Logika diuji dengan klien dan model tiruan (`tests/15_asisten.test.ts`); panggilan ke layanan AI sungguhan BELUM diuji. Periksa nama model di ANTHROPIC_MODEL pada dokumentasi Anthropic terbaru.
Halaman Administrator: ringkasan jumlah pengguna, membuat akun guru, mengganti kata sandi pengguna, mengubah peran, membuka atau menutup kode kelas. Administrator hanya melihat nama dan peran; nilai dan kunci jawaban tetap tertutup baginya (diuji). Impor siswa dari CSV (nama,email,sandi) ke kelas guru: akun dibuat, langsung disetujui, sandi acak ditampilkan sekali dan dapat diunduh. Route server `/api/*` memeriksa token dan peran pemanggil di server; kunci rahasia tidak pernah dikirim ke browser. Logika route diuji dengan klien tiruan (`tests/13_impor_logika.test.ts`, jalankan dengan `npx tsx`); belum diuji dengan Supabase Auth sungguhan.
Ekspor: nilai kelas ke XLSX (lembar Rekap dan Rincian), daftar siswa dan rekap kehadiran ke CSV (dengan BOM agar Excel membaca huruf Arab; sel yang diawali = + - @ diberi apostrof untuk mencegah injeksi rumus). File diuji dibuka dengan openpyxl, belum di Microsoft Excel.
Modul ajar (identitas sekolah, materi dari analisis ibarah, kegiatan yang totalnya selalu sama dengan durasi 30/45/60/90 menit, asesmen, pengayaan, remedial, refleksi) tersimpan di server dan dapat diunduh sebagai DOCX (teks Arab kanan ke kiri; diuji dibuka dan dirender di LibreOffice, belum diuji di Microsoft Word) atau dicetak sebagai PDF lewat dialog cetak. Slide dari analisis ibarah (ibarah, terjemahan, kosakata, makna, penjelasan, dalil, contoh, pertanyaan; satu bagian per slide) dengan cetak ke PDF. Ekspor PPTX tersedia di menu Slide (10 slide pada contoh uji; berkas dibuka dengan python-pptx dan dirender di LibreOffice, teks Arab berarah kanan ke kiri; belum diuji di Microsoft PowerPoint). Pengurutan huruf Arab pada hasil ekstraksi teks PDF LibreOffice bisa tampak berbeda dari isi berkas; isi berkas sendiri utuh.
Analisis ibarah 10 bagian (teks asli, terjemahan, mufradat, pemahaman, istilah fikih, penjelasan bersumber, dalil dengan status periksa, contoh, pertanyaan, catatan guru), bisa diubah, dijadikan draf materi; penjelasan tanpa sumber diberi tanda jangan dikutip. Peta materi per kelas (semester, referensi, tujuan, materi inti, aktivitas, asesmen, alokasi waktu, status) dengan contoh rancangan awal yang bisa diedit.
Bank soal (jenis, kesulitan, tingkat kognitif, referensi, status draf/disetujui, susun ujian atomik dari soal disetujui, pilih acak). Perpustakaan kitab dengan status verifikasi, kutipan syarah (Hasyiyah al-Bajuri, Fathul Qarib) yang dibagikan ke siswa hanya jika guru menekan Bagikan, dan siswa melihat label belum terverifikasi. Rubrik keterampilan kitab (skala 1–4, lima kompetensi) dengan rekap per siswa dan rata-rata kelas. Kehadiran (hadir, terlambat, izin, sakit, alpa) dengan rekap persen hadir. Laporan kelas (rata-rata, tertinggi, terendah, ketuntasan, distribusi, penilaian terendah, remedial dan pengayaan; batas KKTP dan pengayaan diisi guru dan disimpan di server per kelas). Halaman Nilai untuk siswa (tugas, ujian, rubrik, kehadiran miliknya sendiri).
Ujian bertimer (tenggat dihitung di server; jika waktu habis, jawaban tersimpan terakhir yang dinilai), acak soal dan pilihan, catatan berpindah tab (terlihat guru dan siswa), penilaian uraian oleh guru.
Tugas (guru menerbitkan, siswa mengumpulkan, guru menilai dan mempublikasikan), kuis pilihan ganda (guru menulis soal dengan format teks, siswa mengerjakan dengan simpan otomatis tiap 15 detik, dinilai di server, kunci dan pembahasan dibuka guru), nilai terlihat siswa hanya setelah dipublikasikan.
Daftar/masuk, arah halaman sesuai peran, guru membuat kelas dan menyetujui siswa, guru membuat materi draf lalu menerbitkannya, siswa bergabung dengan kode kelas dan membaca materi terbit. Keamanan data oleh RLS di basis data.

## Belum ada (lihat spesifikasi)
Perpustakaan kitab dan analisis ibarah, jenis soal selain pilihan ganda, bank soal, kehadiran, laporan, ekspor DOCX/PPTX/PDF, asisten AI, impor CSV, pengaturan admin.

## Pengujian
Folder `tests/` berisi skrip uji aturan akses (lihat `tests/README.md`). Hasil terakhir: semua harapan terpenuhi pada PostgreSQL 16 lokal; pencarian tampilan web diuji lewat PostgREST. Halaman Next.js sendiri belum pernah dijalankan terhadap Supabase dengan login sungguhan.
