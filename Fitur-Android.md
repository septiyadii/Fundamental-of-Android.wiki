# Android Feature
##### Interface (Antarmuka)
Antarmuka pengguna pada Android didasarkan pada `manipulasi langsung`, menggunakan `masukan sentuh` yang serupa dengan tindakan di dunia nyata, misalnya menggesek `(swiping)`, mengetuk `(tapping)`, dan mencubit `(pinching)`, untuk memanipulasi objek di layar. Masukan pengguna direspon dengan cepat dan juga tersedia antarmuka sentuh layaknya permukaan air, seringkali menggunakan kemampuan getaran perangkat untuk memberikan umpan balik haptik kepada pengguna. Perangkat keras internal seperti `akselerometer`, `giroskop`, dan sensor `proksimitas` digunakan oleh beberapa aplikasi untuk merespon tindakan pengguna, misalnya untuk menyesuaikan posisi layar dari potret ke lanskap, tergantung pada bagaimana perangkat diposisikan, atau memungkinkan pengguna untuk mengarahkan kendaraan saat bermain balapan dengan memutar perangkat sebagai simulasi kendali setir.

![](https://github.com/septiyadii/Fundamental-of-Android/blob/master/pictures/android-everview/inteface.jpg)

Ketika dihidupkan, perangkat Android akan memuat pada layar depan `(homescreen)`, yakni navigasi utama dan pusat informasi pada perangkat, serupa dengan desktop pada komputer pribadi. Layar depan Android biasanya terdiri dari `ikon aplikasi dan widget;` ikon aplikasi berfungsi untuk `menjalankan aplikasi` terkait, sedangkan widget menampilkan konten secara langsung dan terbarui otomatis, misalnya prakiraan cuaca, kotak masuk surel pengguna, atau menampilkan tiker berita secara langsung dari layar depan. 

![](https://github.com/septiyadii/Fundamental-of-Android/blob/master/pictures/android-everview/inteface2.jpg)

Layar depan bisa terdiri dari `beberapa halaman`, pengguna dapat menggeser bolak balik antara satu halaman ke halaman lainnya, yang memungkinkan pengguna Android untuk mengatur tampilan perangkat sesuai dengan selera mereka. Beberapa aplikasi pihak ketiga yang tersedia di Google Play dan di toko aplikasi lainnya secara ekstensif mampu mengatur kembali tema layar depan Android, dan bahkan bisa meniru tampilan sistem operasi lain, misalnya Windows Phone. Kebanyakan produsen telepon seluler dan operator nirkabel menyesuaikan tampilan perangkat Android buatan mereka untuk membedakannya dari pesaing mereka.

Di bagian atas layar terdapat `status bar`, yang menampilkan informasi tentang perangkat dan konektivitasnya. Status bar ini bisa `ditarik` ke bawah untuk membuka layar notifikasi yang menampilkan informasi penting atau pembaruan aplikasi, misalnya surel diterima atau SMS masuk, dengan cara tidak mengganggu kegiatan pengguna pada perangkat. 

![](https://github.com/septiyadii/Fundamental-of-Android/blob/master/pictures/android-everview/statusbar.jpg)

Pada versi awal Android, layar notifikasi ini bisa digunakan untuk membuka aplikasi yang relevan, namun setelah diperbarui, fungsi ini semakin disempurnakan, misalnya kemampuan untuk memanggil kembali nomor telepon dari notifikasi panggilan tak terjawab tanpa harus membuka aplikasi utama. Notifikasi ini akan tetap ada sampai pengguna melihatnya, atau dihapus dan di nonaktifkan oleh pengguna.

##### Applications (Aplikasi)
Android `memungkinkan` penggunanya untuk `memasang aplikasi pihak ketiga`, baik yang diperoleh dari toko aplikasi seperti `Google Play`, `Amazon Appstore`, ataupun dengan mengunduh dan `memasang berkas APK dari situs pihak ketiga`. Di Google Play, pengguna bisa menjelajah, mengunduh, dan memperbarui aplikasi yang diterbitkan oleh Google dan pengembang pihak ketiga, sesuai dengan persyaratan kompatibilitas Google. Google Play akan menyaring daftar aplikasi yang tersedia berdasarkan kompatibilitasnya dengan perangkat pengguna, dan pengembang dapat membatasi aplikasi ciptaan mereka bagi operator atau negara tertentu untuk alasan bisnis. 

![](https://github.com/septiyadii/Fundamental-of-Android/blob/master/pictures/android-everview/playstore.jpg)

Pembelian aplikasi yang tidak sesuai dengan keinginan pengguna dapat dikembalikan dalam waktu 15 menit setelah pengunduhan. Beberapa operator seluler juga menawarkan tagihan langsung untuk pembelian aplikasi di Google Play dengan cara menambahkan harga pembelian aplikasi pada tagihan bulanan pengguna. Pada bulan `September 2012`, ada lebih dari `675.000 aplikasi` yang tersedia untuk Android, dan perkiraan jumlah aplikasi yang diunduh dari Play Store adalah `25 miliar`.

##### Memory Management (Pengelolaan Memori)
Karena perangkat Android umumnya bertenaga baterai, Android dirancang untuk `mengelola memori` (RAM) guna menjaga `konsumsi daya minimal`, berbeda dengan sistem operasi desktop yang bisa terhubung pada sumber daya listrik tak terbatas. Ketika sebuah `aplikasi` Android `tidak lagi digunakan`, sistem `secara otomatis` akan `menangguhkan`nya (suspend) dalam memori – secara teknis aplikasi tersebut masih terbuka, namun dengan ditangguhkan, aplikasi tidak akan mengkonsumsi sumber daya (misalnya daya baterai atau daya pemrosesan), dan akan `diam` di latar belakang hingga aplikasi tersebut digunakan kembali. Cara ini memiliki manfaat ganda, tidak hanya meningkatkan respon perangkat Android karena aplikasi tidak perlu ditutup dan dibuka kembali dari awal setiap saat, tetapi juga memastikan bahwa aplikasi yang berjalan di latar belakang tidak menghabiskan daya secara sia-sia.

`Android mengelola aplikasi yang tersimpan di memori secara otomatis`: ketika memori lemah, sistem akan menonaktifkan aplikasi dan proses yang `tidak aktif` untuk sementara waktu, aplikasi akan dinonaktifkan dalam urutan terbalik, dimulai dari yang terakhir digunakan. Proses ini tidak terlihat oleh pengguna, jadi pengguna tidak perlu mengelola memori atau menonaktifkan aplikasi secara manual. Namun, kebingungan pengguna atas pengelolaan memori pada Android telah menyebabkan munculnya beberapa aplikasi `task killer` pihak ketiga yang populer di Google Play (Force Close).

![](https://github.com/septiyadii/Fundamental-of-Android/blob/master/pictures/android-everview/forceclose.jpg)

##### Hardware Requirements (Persyaratan Perangkat Keras)
`Hingga November 2013`, versi `terbaru` Android `membutuhkan` setidaknya `512 MB RAM`, prosesor ARMv7 32-bit, arsitektur MIPS, atau x86, serta unit pemroses grafis (GPU) kompatibel OpenGL ES 2.0.

Platform perangkat keras utama pada Android adalah arsitektur ARM. Ada juga dukungan untuk x86 dari proyek Android-x86, dan Google TV menggunakan versi x86 khusus Android. Pada tahun 2013, Freescale mengumumkan melibatkan Android dalam prosesor i.MX buatannya, yakni seri i.MX5X dan i.MX6X. Pada 2012, prosesor Intel juga mulai muncul pada platform utama Android, misalnya pada telepon seluler.

![](https://github.com/septiyadii/Fundamental-of-Android/blob/master/pictures/android-everview/hw.png)

Beberapa komponen perangkat keras tidak diperlukan, namun sudah menjadi standar di perangkat tertentu. Beberapa fitur awalnya dibutuhkan sebagai persyaratan, namun kemudian ditiadakan. Setelah Android menjadi OS telepon pintar, beberapa perangkat keras, seperti mikrofon, lambat laun berubah menjadi perangkat opsional. Selain itu, kamera ditetapkan sebagai perangkat wajib bagi ponsel-ponsel Android. Perangkat Android menggabungkan berbagai komponen perangkat keras opsional, termasuk kamera video, GPS, sensor orientasi perangkat keras, kontrol permainan, akselerometer, giroskop, barometer, magnetometer, sensor proksimitas, sensor tekanan, termometer, dan layar sentuh.

Android mendukung OpenGL ES 1.1, 2.0, dan 3.0. Beberapa aplikasi secara eksplisit mengharuskan versi tertentu dari OpenGL ES, sehingga perangkat keras GPU yang cocok diperlukan bagi perangkat Android untuk menjalankan aplikasi tertentu.