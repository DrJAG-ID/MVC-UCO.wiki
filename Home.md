Sistem presensi real-life UCO Presence MVC

1. Arsitektur MVC (Model View Controller) & GitHub Model:
   Model: Database SQLite3 dataabsen.sqlite dengan tabel main-absence dan init-absence sesuai header kolom yang diminta (no, usernumber/ID, real name, thumbnail photo, date stamp).
   View: Antarmuka adaptif untuk ponsel (5"-7"), tablet (12"-14"), dan monitor laptop/desktop (12"-20").
   Controller: Controller liveness ucapan Bahasa Indonesia, controller kamera depan, dan routing API Flask.
   Panduan alur Git push dan pull disertakan dalam dokumentasi dan tab konsol.

   <img width="444" height="590" alt="image" src="https://github.com/user-attachments/assets/061694a8-a6e7-4797-9708-ad1e19aa308c" />


2. Skema Warna & Desain UI/UX:
   Background: Gradasi Biru (rgb(63, 72, 204)) ke Biru Muda (rgb(230, 231, 249)).
   Garis Aksen & Border: Solid jingga terang / neon lime (rgb(233, 251, 102)).
   Penamaan tombol singkat (Masuk, Batal, Ambil Foto, Kirim, Ubah, Hapus, Setuju) dan dilengkapi ikon inf   (InfoTooltip).
   
   <img width="440" height="582" alt="image" src="https://github.com/user-attachments/assets/1727a056-dc40-4a5f-9540-0ae29e846b68" />

3. Halaman & Alur Pengguna:
   Login Page (/logindepan):
   Login Pengguna: Memeriksa inisialisasi akun. Jika sudah ada ID diarahkan ke Absensi, jika belum diarahkan ke Inisialisasi. Menampilkan peringatan jika username/password tidak cocok.
   Login Admin: Membuka dashboard administrator (/appsinit & /databsen).
   Absence Page:
   Petunjuk tata cara fot   dan uji liveness.
   Kamera terkunci ke kamera depan (facingMode: "user").
   Menampilkan 5 digit angka acak yang di-regenerasi tiap 15 detik jika belum cocok.
   Validasi suara angka Bahasa Indonesia (1="satu", 2="dua", 3="tiga", 4="empat", 5="lima", 6="enam", 7="tujuh", 8="delapan", 9="sembilan", 0="nol"/"null") melalui Web Speech API serta tombol uji suara simulasi.
   Tombol "Ambil Foto" hanya terbuka setelah 5 digit terverifikasi.
   
   <img width="623" height="782" alt="image" src="https://github.com/user-attachments/assets/6782a8f4-7e10-4fdf-8bfc-c382322ef79e" />

   Tombol "X" (Batal) untuk membatalkan proses.


   Setelah foto diambil, tombol "Kirim" terbuka untuk menyimpan data ke tabel main-absence.

   <img width="592" height="511" alt="image" src="https://github.com/user-attachments/assets/44224ccd-0b2b-47dd-9362-09ec83273dff" />

   Initialization Page (/init-absence):
   Pengambilan fot   canvas registrasi.
   Nomor ID otomatis berformat YYYYMMDD-XYZ (4 digit tahun, 2 digit bulan, 2 digit tanggal, 3 digit Hexadecimal acak).
   Input nama lengkap dan pengiriman data ke tabel init-absence untuk persetujuan admin.

   <img width="577" height="773" alt="image" src="https://github.com/user-attachments/assets/87faffa6-e049-41ae-9fc2-868c55422c51" />

   Admin Pages:
   Dashboard dengan menu panel samping kiri:
   Approval Initializations (/appsinit): Tabel daftar inisialisasi dengan CRUD (Ubah nomor ID/nama, Hapus, serta tombol Setujui).

   <img width="1001" height="555" alt="image" src="https://github.com/user-attachments/assets/bbbb303d-7baf-450d-8398-6906112a6790" />

   Data Absence Process (/databsen): Tabel riwayat presensi harian dengan CRUD (Ubah ID/nama, Hapus data presensi, serta ekspor CSV).
   
   <img width="996" height="554" alt="image" src="https://github.com/user-attachments/assets/08cbaf54-5f79-4065-ad89-7cee970a1f38" />

4. Konfigurasi Flask Python Core (Gunicorn Port 35553) & Docker:

   app.py: ``Endpoint @app.route('/') (<h1>Hello, World! UCO DEMO </h1>), 
   @app.route('/logindepan'), @app.route('/appsinit'), @app.route('/databsen'), @app.route('/main-absence'), dan 
   @app.route('/init-absence') lengkap dengan penanganan eksepsi dan log debugging.`
   
   docker-compose.yml: Konfigurasi YAML Docker untuk port 35553:35553.
   
   Dockerfile, gunicorn_config.py, requirements.txt, test_app.py, dan dataabsen.sql.
   
   Konsol interaktif dalam aplikasi untuk menguji langsung endpoint dan mengekspor file SQL.
   
   <img width="1006" height="415" alt="image" src="https://github.com/user-attachments/assets/61d3661e-da8c-4520-882e-d035757db666" />

