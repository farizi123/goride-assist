# GoRide Assist

> Prototipe web pendukung pengalaman pengguna GoRide Hemat\
> Eksperimen A --- PRD Only (Minggu 16--21)

## 1. Ringkasan Produk

**GoRide Assist** adalah aplikasi web prototipe mandiri yang dirancang
untuk membantu pengguna memahami informasi pengemudi dan kendaraan,
memastikan titik penjemputan, serta merencanakan penyelesaian pembayaran
perjalanan secara lebih jelas.

Proyek ini berangkat dari hasil worksheet Rekayasa Interaksi, terutama
Worksheet 8 --- UX Requirements. Dua kelompok kebutuhan yang menjadi
prioritas utama adalah keakuratan/identifikasi kendaraan dan
fleksibilitas metode pembayaran.

GoRide Assist bukan aplikasi resmi Gojek dan tidak terhubung ke sistem
internal Gojek, GoRide, dompet digital, bank, atau penyedia QRIS.
Seluruh data pengemudi, kendaraan, perjalanan, dan transaksi pada
prototipe menggunakan data simulasi.

## 2. Latar Belakang dan Masalah Pengguna

Berdasarkan rangkaian worksheet:

1.  Pengguna dapat mengalami kesulitan mengenali kendaraan yang datang
    apabila informasi kendaraan pada aplikasi tidak sesuai dengan
    kendaraan sebenarnya.
2.  Di lokasi ramai atau memiliki beberapa akses, pengguna dan pengemudi
    dapat membutuhkan waktu lebih lama untuk saling menemukan.
3.  Pengguna yang ingin membagi pembayaran antara tunai dan
    transfer/QRIS belum tentu dapat melakukannya langsung melalui alur
    pembayaran yang tersedia dan dapat perlu berkomunikasi dengan
    pengemudi.
4.  Pengguna membutuhkan rincian biaya, informasi perjalanan, dan status
    pembayaran yang mudah dipahami.

Masalah dan kebutuhan tersebut menjadi dasar rancangan prototipe.
Pernyataan ini tidak dimaksudkan sebagai klaim bahwa seluruh pengguna
GoRide mengalami masalah yang sama; kebutuhan perlu divalidasi lebih
lanjut melalui riset pengguna.

## 3. Tujuan Produk

GoRide Assist bertujuan untuk:

-   Menyajikan informasi pengemudi dan kendaraan dalam format yang mudah
    diperiksa.
-   Membantu pengguna mencocokkan informasi kendaraan dengan kendaraan
    yang ditemui.
-   Membantu pengguna menentukan dan mengomunikasikan titik penjemputan.
-   Memungkinkan simulasi pembagian biaya ke metode tunai dan pembayaran
    digital.
-   Menampilkan rincian biaya dan status simulasi pembayaran.
-   Menyediakan alur informasi perjalanan dari persiapan penjemputan
    sampai penyelesaian pembayaran.

## 4. Target Pengguna dan Stakeholder

### 4.1 Pengguna utama

Mahasiswa pengguna layanan GoRide Hemat yang membutuhkan proses
penjemputan yang jelas dan penyelesaian pembayaran yang dapat dipahami.

Persona **Ari** pada Worksheet 6/7 merupakan persona sementara/fiktif.
Persona ini digunakan sebagai alat bantu perancangan, bukan profil
responden yang telah tervalidasi.

### 4.2 Pengguna pendukung

Pengemudi GoRide, dalam konteks prototipe sebagai pihak yang perlu
dikenali dan ditemui di titik penjemputan. Prototipe tidak menyediakan
akun pengemudi yang terhubung ke pengemudi nyata.

### 4.3 Stakeholder terkait

-   Pengguna/penumpang.
-   Pengemudi sebagai pihak pendukung dalam skenario layanan.
-   Tim produk atau pengelola layanan sebagai stakeholder konseptual.
-   Customer support sebagai stakeholder konseptual untuk konteks
    bantuan.

## 5. Ruang Lingkup Produk

### 5.1 Termasuk dalam ruang lingkup

-   Dashboard/ringkasan perjalanan.
-   Informasi perjalanan dan pengemudi berbasis data simulasi.
-   Informasi kendaraan: jenis, merek/model, warna, dan nomor polisi
    contoh.
-   Checklist pencocokan informasi kendaraan.
-   Form penentuan titik penjemputan dan catatan/petunjuk lokasi.
-   Rincian biaya perjalanan.
-   Pilihan simulasi metode pembayaran.
-   Pembagian nominal pembayaran antara tunai dan digital.
-   Validasi agar total pembagian sama dengan total biaya.
-   Status pembayaran simulasi.
-   Riwayat/ringkasan perjalanan simulasi.
-   Tampilan responsif untuk desktop dan perangkat mobile.
-   Pesan validasi, kondisi kosong, dan umpan balik
    keberhasilan/kegagalan simulasi.

### 5.2 Tidak termasuk dalam ruang lingkup

-   Integrasi resmi dengan API atau basis data Gojek.
-   Pemesanan GoRide sungguhan atau pencarian pengemudi secara
    real-time.
-   Pelacakan GPS langsung atau navigasi turn-by-turn.
-   Verifikasi identitas pengemudi atau keaslian kendaraan secara
    otomatis.
-   Pemrosesan uang sungguhan, transfer bank, e-wallet, atau transaksi
    QRIS.
-   Penyimpanan atau pemrosesan data kartu, PIN, OTP, atau kredensial
    pembayaran.
-   Penilaian kinerja pengemudi.
-   Klaim bahwa data simulasi adalah data pengemudi sebenarnya.

## 6. Kebutuhan Pengguna (User Requirements)

Pengguna membutuhkan:

1.  Informasi kendaraan pengemudi yang akurat dan sesuai dengan
    kendaraan yang digunakan.
2.  Identitas pengemudi dan kendaraan yang mudah dikenali.
3.  Proses pencocokan informasi kendaraan yang sederhana.
4.  Kemudahan memastikan lokasi penjemputan.
5.  Fleksibilitas menentukan metode pembayaran sesuai kondisi.
6.  Kemudahan membagi pembayaran ke beberapa metode dalam satu simulasi
    transaksi.
7.  Informasi jumlah biaya dan rincian pembayaran yang jelas.
8.  Kepastian mengenai status pembayaran.
9.  Informasi perjalanan yang mudah dipahami.
10. Pengalaman pemesanan, penjemputan, dan pembayaran yang praktis serta
    mengurangi komunikasi tambahan.

## 7. Prioritas Kebutuhan UX (MoSCoW)

Prioritas di bawah mengikuti Worksheet 8.

  -----------------------------------------------------------------------
  ID                      Kebutuhan UX            Prioritas
  ----------------------- ----------------------- -----------------------
  UX-01                   Informasi kendaraan     Must Have
                          pengemudi akurat dan    
                          sesuai kendaraan        
                          sebenarnya              

  UX-02                   Identitas pengemudi dan Must Have
                          kendaraan mudah         
                          dikenali                

  UX-03                   Proses pencocokan       Must Have
                          kendaraan sederhana dan 
                          tidak membingungkan     

  UX-04                   Kemudahan memastikan    Should Have
                          lokasi penjemputan      

  UX-05                   Fleksibilitas           Must Have
                          menentukan metode       
                          pembayaran              

  UX-06                   Pembayaran kombinasi    Must Have
                          tunai dan transfer atau 
                          QRIS                    

  UX-07                   Informasi biaya dan     Should Have
                          rincian pembayaran      
                          jelas                   

  UX-08                   Kepastian status        Should Have
                          pembayaran              

  UX-09                   Informasi perjalanan    Should Have
                          mudah dipahami          

  UX-10                   Proses praktis dan      Could Have
                          mengurangi komunikasi   
                          tambahan                
  -----------------------------------------------------------------------

Ringkasan: 5 Must Have, 4 Should Have, 1 Could Have, dan 0 Won't Have
(for now).

## 8. Fitur dan Kriteria Penerimaan

Kriteria berikut digunakan untuk menguji implementasi prototipe.
Kriteria ini mengoperasionalkan kebutuhan UX ke dalam perilaku aplikasi;
bukan klaim bahwa fitur tersebut telah tersedia di Gojek.

### F-01 --- Informasi pengemudi dan kendaraan (UX-01, UX-02)

-   Sistem menampilkan nama pengemudi simulasi.
-   Sistem menampilkan informasi kendaraan simulasi, sekurang-kurangnya
    jenis/model, warna, dan nomor polisi contoh.
-   Label yang ditampilkan mudah dibedakan dan dibaca.
-   Jika data penting tidak tersedia, sistem menampilkan keterangan
    bahwa informasi belum tersedia, bukan mengarang nilai.

**Diterima apabila:** pengguna dapat melihat dan membaca identitas
pengemudi serta detail kendaraan pada halaman detail perjalanan.

### F-02 --- Pencocokan kendaraan (UX-03)

-   Pengguna dapat memeriksa item informasi kendaraan yang ditampilkan.
-   Pengguna dapat memilih hasil pemeriksaan, misalnya cocok atau tidak
    cocok.
-   Sistem menampilkan umpan balik sesuai pilihan.
-   Jika pengguna menyatakan tidak cocok, sistem menampilkan instruksi
    aman untuk tidak melanjutkan asumsi bahwa kendaraan tersebut benar
    dan menyarankan konfirmasi melalui kanal layanan yang sesuai.
    Prototipe tidak melakukan verifikasi otomatis.

**Diterima apabila:** hasil pencocokan tercatat pada tampilan perjalanan
dan status cocok/tidak cocok terlihat jelas.

### F-03 --- Titik penjemputan (UX-04)

-   Pengguna dapat memasukkan nama/lokasi penjemputan.
-   Pengguna dapat menambahkan petunjuk lokasi, seperti gerbang, lobi,
    atau patokan.
-   Ringkasan menampilkan kembali lokasi dan petunjuk yang dimasukkan.
-   Sistem memvalidasi agar kolom lokasi wajib diisi.

**Diterima apabila:** pengguna dapat menyimpan dan meninjau lokasi
beserta petunjuknya. Peta/GPS real-time tidak menjadi syarat prototipe.

### F-04 --- Pilihan metode pembayaran (UX-05)

-   Sistem menyediakan opsi simulasi tunai dan digital.
-   Pengguna dapat memilih satu metode atau opsi kombinasi.
-   Opsi yang dipilih ditampilkan pada ringkasan pembayaran.

**Diterima apabila:** pilihan metode tersimpan pada ringkasan dan dapat
ditinjau sebelum konfirmasi simulasi.

### F-05 --- Pembayaran kombinasi (UX-06)

-   Pengguna dapat memasukkan nominal tunai dan nominal digital.
-   Sistem menghitung total pembagian secara otomatis.
-   Sistem menolak nominal negatif atau nilai yang tidak valid.
-   Sistem memberi tahu jika total pembagian kurang atau melebihi total
    biaya.
-   Sistem hanya mengizinkan konfirmasi simulasi ketika total pembagian
    sama dengan total biaya.

**Diterima apabila:** kombinasi dapat dikonfirmasi saat jumlahnya tepat
dan tidak dapat dikonfirmasi saat jumlahnya tidak sesuai.

### F-06 --- Rincian biaya (UX-07)

-   Sistem menampilkan total biaya simulasi.
-   Sistem menampilkan nominal per metode pembayaran.
-   Sistem menampilkan jumlah yang sudah dialokasikan dan sisa yang
    belum dialokasikan.
-   Format nominal menggunakan Rupiah.

**Diterima apabila:** pengguna dapat memahami total biaya dan
pembagiannya sebelum mengonfirmasi simulasi.

### F-07 --- Status pembayaran (UX-08)

-   Sistem menampilkan status simulasi, misalnya Belum diselesaikan dan
    Simulasi selesai.
-   Status berubah hanya setelah pengguna melakukan aksi konfirmasi yang
    valid.
-   Status tidak boleh menyatakan transfer/QRIS sungguhan berhasil.

**Diterima apabila:** status pada ringkasan konsisten dengan aksi
simulasi dan diberi penanda bahwa transaksi hanya simulasi.

### F-08 --- Informasi perjalanan (UX-09)

-   Sistem menampilkan ringkasan lokasi penjemputan, tujuan contoh,
    pengemudi, kendaraan, dan rincian pembayaran.
-   Informasi disusun dalam bagian yang mudah dipindai.
-   Status perjalanan simulasi ditampilkan dengan istilah yang jelas.

**Diterima apabila:** pengguna dapat meninjau informasi utama perjalanan
dari satu ringkasan.

### F-09 --- Pengalaman praktis (UX-10)

-   Sistem menyediakan ringkasan yang dapat ditinjau sebelum konfirmasi.
-   Data yang telah diisi tetap tersedia ketika pengguna berpindah
    bagian dalam alur yang sama.
-   Pesan validasi menjelaskan tindakan yang perlu dilakukan.
-   Aksi utama memiliki umpan balik yang terlihat.

**Diterima apabila:** pengguna dapat menyelesaikan alur prototipe tanpa
kehilangan data input dan tanpa pesan sistem yang membingungkan.

## 9. Alur Penggunaan Utama

1.  Pengguna membuka GoRide Assist.
2.  Pengguna melihat ringkasan perjalanan simulasi.
3.  Pengguna memeriksa informasi pengemudi dan kendaraan.
4.  Pengguna mencocokkan informasi kendaraan dengan data kendaraan
    contoh.
5.  Pengguna memasukkan atau memeriksa titik penjemputan dan petunjuk
    lokasi.
6.  Pengguna memeriksa tujuan dan informasi perjalanan.
7.  Pengguna melihat total biaya simulasi.
8.  Pengguna memilih tunai, digital, atau kombinasi.
9.  Jika memilih kombinasi, pengguna mengisi nominal setiap metode.
10. Sistem memvalidasi jumlah pembagian terhadap total biaya.
11. Pengguna meninjau ringkasan.
12. Pengguna mengonfirmasi simulasi.
13. Sistem menampilkan status simulasi dan ringkasan akhir.

## 10. Kebutuhan Data

Data minimum yang diperlukan untuk prototipe:

-   **Trip:** ID simulasi, lokasi jemput, petunjuk jemput, tujuan
    contoh, total biaya, status perjalanan.
-   **Driver:** ID simulasi, nama tampilan, foto/avatar ilustratif bila
    digunakan.
-   **Vehicle:** jenis/model, warna, nomor polisi contoh.
-   **Vehicle check:** hasil pemeriksaan pengguna dan waktu perubahan
    status.
-   **Payment allocation:** metode, nominal, total biaya, total
    dialokasikan, sisa, dan status simulasi.

Gunakan data contoh yang jelas ditandai sebagai data simulasi. Jangan
memasukkan data pribadi pengemudi atau pengguna nyata.

## 11. Kebutuhan Nonfungsional

-   **Kemudahan penggunaan:** label, tombol, dan pesan validasi
    menggunakan Bahasa Indonesia yang jelas.
-   **Responsif:** tampilan dapat digunakan pada layar ponsel dan
    desktop.
-   **Konsistensi:** format Rupiah, status, dan istilah digunakan secara
    konsisten.
-   **Aksesibilitas dasar:** kontras teks memadai, label form jelas,
    fokus keyboard terlihat, dan kontrol dapat dioperasikan dengan
    keyboard.
-   **Keandalan validasi:** nominal pembayaran tidak boleh menghasilkan
    total yang keliru; gunakan perhitungan integer Rupiah.
-   **Privasi:** jangan meminta PIN, OTP, kata sandi, nomor kartu, atau
    kredensial pembayaran.
-   **Keamanan:** jangan menyimpan data sensitif; data prototipe hanya
    data contoh.
-   **Kinerja:** halaman utama dan interaksi umum harus terasa responsif
    pada perangkat dan jaringan normal.
-   **Keterpeliharaan:** source code dipisah secara wajar agar komponen
    dan logika mudah diperiksa.

## 12. Aturan Bisnis dan Validasi

1.  Semua nominal uang direpresentasikan sebagai bilangan Rupiah bulat.
2.  Total alokasi pembayaran tidak boleh lebih besar dari total biaya.
3.  Konfirmasi pembayaran simulasi hanya dapat dilakukan jika total
    alokasi sama dengan total biaya.
4.  Nominal kosong diperlakukan sebagai nol hanya jika metode tersebut
    tidak dipilih; input yang tidak valid harus ditolak.
5.  Metode yang tidak dipilih tidak boleh memiliki alokasi nominal lebih
    dari nol.
6.  Status pembayaran hanya berubah menjadi Simulasi selesai setelah
    validasi berhasil dan pengguna mengonfirmasi.
7.  Status simulasi tidak boleh disamakan dengan bukti transaksi
    keuangan sungguhan.
8.  Data pengemudi dan kendaraan adalah data demonstrasi, bukan data
    aktual.

## 13. Asumsi dan Batasan

-   Prototipe digunakan untuk demonstrasi dan evaluasi tugas akademik.
-   Tidak ada akses API resmi Gojek.
-   Tidak ada transaksi atau pemindahan dana sungguhan.
-   Data kendaraan dan perjalanan bersifat statis atau simulasi.
-   Lokasi penjemputan dapat dicatat sebagai teks dan petunjuk; akurasi
    GPS tidak diuji.
-   Persona Ari masih bersifat sementara sesuai catatan Worksheet 6 dan
    7.
-   Kebutuhan UX berasal dari Worksheet 8; validasi dengan responden
    tetap diperlukan untuk menyimpulkan pola pengguna yang lebih luas.

## 14. Indikator Keberhasilan Prototipe

Prototipe dianggap memenuhi tujuan implementasi apabila:

-   Seluruh 5 kebutuhan Must Have memiliki implementasi dan lulus
    kriteria penerimaan.
-   Empat kebutuhan Should Have diimplementasikan sesuai ruang lingkup
    prototipe dan dapat diuji.
-   Kebutuhan Could Have memiliki implementasi sederhana atau dicatat
    sebagai pengembangan lanjutan jika waktu terbatas.
-   Pembagian pembayaran yang jumlahnya tepat dapat dikonfirmasi.
-   Pembagian yang kurang/lebih dari total biaya ditolak dengan pesan
    yang jelas.
-   Informasi pengemudi, kendaraan, titik jemput, dan ringkasan
    pembayaran tampil konsisten.
-   Alur utama dapat diselesaikan pada tampilan mobile dan desktop.
-   Tidak ada klaim integrasi Gojek atau transaksi nyata.

Catat hasil pengujian aktual, termasuk kasus gagal dan perbaikannya.
Jangan menyatakan semua pengujian lulus sebelum benar-benar dijalankan.

## 15. Rencana Pengujian

  -----------------------------------------------------------------------
  ID                      Skenario                Hasil yang diharapkan
  ----------------------- ----------------------- -----------------------
  TC-01                   Membuka detail          Informasi simulasi
                          pengemudi               tampil

  TC-02                   Memeriksa detail        Model, warna, dan nomor
                          kendaraan               contoh terbaca

  TC-03                   Menandai kendaraan      Status cocok tampil
                          cocok                   

  TC-04                   Menandai kendaraan      Peringatan dan arahan
                          tidak cocok             tampil

  TC-05                   Mengosongkan lokasi     Validasi wajib isi
                          jemput                  tampil

  TC-06                   Menyimpan petunjuk      Petunjuk tampil pada
                          jemput                  ringkasan

  TC-07                   Memilih tunai saja      Metode tunai tampil
                                                  pada ringkasan

  TC-08                   Memilih digital saja    Metode digital tampil
                                                  pada ringkasan

  TC-09                   Membagi pembayaran      Konfirmasi simulasi
                          dengan total tepat      diizinkan

  TC-10                   Total alokasi kurang    Konfirmasi ditolak
                          dari biaya              

  TC-11                   Total alokasi lebih     Konfirmasi ditolak
                          dari biaya              

  TC-12                   Memasukkan nominal      Input ditolak
                          negatif/teks tidak      
                          valid                   

  TC-13                   Mengonfirmasi           Status berubah menjadi
                          pembayaran simulasi     Simulasi selesai
                          valid                   

  TC-14                   Memuat ulang aplikasi   Perilaku penyimpanan
                                                  sesuai keputusan
                                                  implementasi dan
                                                  dijelaskan kepada
                                                  pengguna
  -----------------------------------------------------------------------

## 16. Ketentuan Eksperimen A --- PRD Only

Eksperimen A menggunakan **README.md ini sebagai satu-satunya dokumen
spesifikasi produk yang diberikan kepada AI Coding Agent**.

-   Jangan memberikan UI-SPEC.md, DESIGN-SYS.md, INTERACTION.md,
    ACCEPTANCE.md, atau AGENTS.md sebagai dokumen spesifikasi terpisah
    pada eksperimen ini.
-   AI Coding Agent boleh membaca source code dan konfigurasi proyek
    yang memang diperlukan untuk mengembangkan aplikasi.
-   CHANGELOG.md digunakan untuk mencatat perubahan yang benar-benar
    terjadi, bukan sebagai dokumen kebutuhan tambahan.
-   Catat nama AI Coding Agent, tanggal pengerjaan, prompt utama,
    perubahan penting, dan commit Git agar proses eksperimen dapat
    ditelusuri.
-   Jangan mengubah isi PRD secara diam-diam selama eksperimen. Jika PRD
    perlu direvisi, catat revisi dan alasannya agar perubahan dapat
    dilacak.

## 17. Rencana Implementasi

Rencana awal yang disarankan:

1.  **Persiapan repository:** buat repository GitHub, siapkan struktur
    proyek, dan masukkan README.md serta CHANGELOG.md.
2.  **Pembuatan kerangka aplikasi:** buat halaman utama, navigasi,
    layout responsif, dan data simulasi.
3.  **Implementasi identifikasi:** buat tampilan informasi
    pengemudi/kendaraan dan alur pencocokan.
4.  **Implementasi penjemputan:** buat input lokasi dan petunjuk lokasi.
5.  **Implementasi pembayaran:** buat pilihan metode, pembagian nominal,
    perhitungan, dan validasi.
6.  **Implementasi ringkasan:** gabungkan informasi perjalanan dan
    status simulasi.
7.  **Pengujian:** jalankan skenario pada bagian 15, catat hasil, dan
    perbaiki defect.
8.  **Deployment:** deploy aplikasi web, verifikasi URL publik, dan
    dokumentasikan cara menjalankan proyek.

Pilihan teknologi implementasi dapat ditetapkan pada tahap persiapan.
Teknologi yang dipilih harus mendukung prototipe web responsif dan tidak
boleh dianggap sebagai integrasi resmi dengan layanan Gojek.

## 18. Informasi Repository

-   Nama proyek: `GoRide Assist`
-   Repository: isi dengan URL GitHub setelah dibuat.
-   Deployment: isi dengan URL aplikasi setelah berhasil dipublikasikan.
-   Status: perencanaan PRD / belum dinyatakan selesai sampai
    implementasi dan pengujian diverifikasi.

## 19. Dasar Penyusunan

Dokumen ini disusun dengan mengacu pada: - Worksheet 1 --- UX
Detective. - Worksheet 2 --- Design Challenge. - Worksheet 3 --- User
and Stakeholder. - Worksheet 4 --- UX Research Plan. - Worksheet 6 ---
Empathy Map dan Persona. - Worksheet 7 --- User Journey. - Worksheet 8
--- UX Requirements.

Catatan: Worksheet 5 tidak termasuk file yang diterima dalam bahan saat
penyusunan dokumen ini. Oleh karena itu, dokumen ini tidak mengarang
hasil wawancara atau kutipan responden yang tidak tersedia.
