# Glosarium JavaScript Design Patterns

## A

**Abstract Factory**

- Pattern creational yang menyediakan antarmuka untuk membuat keluarga objek terkait tanpa menentukan class konkretnya.

**Abstraction** (Abstraksi)

- Proses menyembunyikan detail implementasi kompleks dan hanya menampilkan fitur esensial kepada pengguna.

**API (Application Programming Interface)**

- Sekumpulan aturan dan protokol yang memungkinkan aplikasi berkomunikasi satu sama lain.

**Arrow Function**

- Sintaks fungsi singkat di ES6 menggunakan `=>`, dengan perbedaan penting pada binding `this`.

**Asynchronous** (Asinkron)

- Operasi yang berjalan secara independen tanpa memblokir eksekusi kode lain.

**Anti-pattern**

- Solusi umum untuk masalah yang sebenarnya tidak efektif dan bisa kontraproduktif; contoh praktik buruk yang perlu dihindari.

## B

**Behavioral Pattern** (Pola Perilaku)

- Kategori pattern yang fokus pada komunikasi dan interaksi antar objek. Contoh: Observer, Command, Mediator.

**Binding**

- Proses menghubungkan nilai atau fungsi dengan variabel atau konteks tertentu.

**Bundle**

- Kumpulan file JavaScript yang digabungkan menjadi satu file untuk deployment.

**Bundler**

- Tool yang menggabungkan banyak file JavaScript dan dependensinya menjadi satu atau beberapa file optimized (contoh: Webpack, Vite, Rollup).

## C

**Callback**

- Fungsi yang diteruskan sebagai argumen ke fungsi lain dan dipanggil setelah operasi selesai.

**Class**

- Template untuk membuat objek yang mengenkapsulasi data dan perilaku; diperkenalkan di ES6.

**Closure**

- Fungsi yang "mengingat" lingkungan di mana ia dibuat, termasuk variabel di scope luarnya.

**Command Pattern**

- Pattern behavioral yang mengenkapsulasi request sebagai objek, memungkinkan parametrization, queueing, dan undo/redo.

**Component**

- Bagian modular dan reusable dari sistem yang memiliki antarmuka dan tanggung jawab yang jelas.

**Composition** (Komposisi)

- Teknik membangun objek kompleks dengan menggabungkan objek sederhana, alternatif dari inheritance.

**Constructor**

- Fungsi khusus yang digunakan untuk menginisialisasi objek baru dengan keyword `new`.

**Constructor Pattern**

- Pattern creational yang menggunakan constructor function atau class untuk membuat banyak instance objek homogen.

**Coupling**

- Tingkat ketergantungan antara modul/komponen; coupling rendah lebih diinginkan untuk maintainability.

**Creational Pattern** (Pola Pembentukan)

- Kategori pattern yang fokus pada mekanisme pembuatan objek. Contoh: Factory, Singleton, Prototype.

## D

**Decoupling**

- Mengurangi ketergantungan antar komponen agar perubahan di satu komponen tidak mempengaruhi yang lain.

**Decorator Pattern**

- Pattern structural yang menambahkan perilaku baru ke objek secara dinamis tanpa mengubah struktur aslinya.

**Dependency Injection** (Injeksi Dependensi)

- Teknik memberikan dependensi ke objek dari luar, bukan membuat dependensi di dalam objek itu sendiri.

**Design Pattern** (Pola Desain)

- Solusi umum dan reusable untuk masalah yang sering muncul dalam desain software.

**DRY (Don't Repeat Yourself)**

- Prinsip untuk menghindari duplikasi kode dengan membuat abstraksi reusable.

**Dynamic Import**

- Cara memuat modul JavaScript secara asinkron saat runtime menggunakan `import()`.

## E

**Encapsulation** (Enkapsulasi)

- Prinsip menyembunyikan detail implementasi internal dan hanya mengekspos antarmuka publik.

**Event Bus**

- Mekanisme terpusat untuk publish dan subscribe event, memfasilitasi komunikasi loosely-coupled.

**Event Delegation**

- Teknik menangani event di elemen parent alih-alih setiap elemen child, implementasi Flyweight Pattern.

**Event-driven Architecture**

- Arsitektur di mana alur program ditentukan oleh event yang terjadi, bukan alur sekuensial.

**Export**

- Keyword ES6 untuk mengekspos fungsi, class, atau variabel dari modul agar bisa digunakan modul lain.

**Extrinsic State** (State Ekstrinsik)

- Data yang unik per instance dan tidak bisa di-share dalam Flyweight Pattern.

## F

**Facade Pattern**

- Pattern structural yang menyediakan antarmuka sederhana untuk subsistem kompleks.

**Factory Pattern**

- Pattern creational yang menyediakan antarmuka untuk membuat objek tanpa menentukan class konkret yang akan diinstansiasi.

**Fetch API**

- API modern untuk melakukan HTTP request di JavaScript.

**Flyweight Pattern**

- Pattern structural yang mengoptimasi penggunaan memori dengan berbagi data yang sama (intrinsic state) di antara banyak objek.

**Function**

- Blok kode yang dapat digunakan kembali dan dipanggil dengan nama tertentu.

## G

**Garbage Collection**

- Proses otomatis pembersihan memori yang tidak lagi digunakan oleh program.

**Global Scope**

- Variabel yang dideklarasikan di luar fungsi atau blok, dapat diakses dari mana saja.

**Granularity**

- Tingkat detail atau ukuran chunk dalam code splitting; granularity tinggi berarti banyak chunk kecil.

## H

**Higher-Order Function**

- Fungsi yang menerima fungsi lain sebagai argumen atau mengembalikan fungsi.

**Hoisting**

- Perilaku JavaScript memindahkan deklarasi variabel dan fungsi ke atas scope sebelum eksekusi.

**Hydration**

- Proses mengaktifkan kembali komponen UI di client-side setelah server-side rendering.

## I

**IIFE (Immediately Invoked Function Expression)**

- Fungsi yang langsung dieksekusi setelah didefinisikan, sering digunakan untuk menciptakan scope privat.

**Immutability**

- Prinsip di mana data tidak diubah setelah dibuat; perubahan menghasilkan data baru.

**Import**

- Keyword ES6 untuk mengimpor fungsi, class, atau variabel dari modul lain.

**Inheritance** (Pewarisan)

- Mekanisme di mana class baru mewarisi properti dan method dari class yang sudah ada.

**Instance**

- Objek konkret yang dibuat dari class atau constructor.

**Intrinsic State** (State Intrinsik)

- Data yang dapat di-share di antara banyak objek dalam Flyweight Pattern.

**Invoker**

- Objek yang memicu eksekusi command dalam Command Pattern.

**Isomorphic Rendering**

- Kemampuan menjalankan kode yang sama di server dan client untuk rendering.

## J

**JSON (JavaScript Object Notation)**

- Format pertukaran data ringan yang mudah dibaca manusia dan mesin.

## L

**Lazy Initialization**

- Teknik menunda pembuatan objek sampai benar-benar dibutuhkan untuk menghemat resource.

**Loose Coupling**

- Kondisi di mana komponen memiliki ketergantungan minimal satu sama lain, memudahkan perubahan.

## M

**Maintainability**

- Kemudahan sistem untuk diperbaiki, dimodifikasi, atau diperluas.

**Mediator Pattern**

- Pattern behavioral yang menyediakan objek terpusat untuk mengkoordinasikan interaksi antara banyak objek.

**Method**

- Fungsi yang merupakan properti dari objek atau class.

**Mixin Pattern**

- Pattern yang menambahkan perilaku ke class atau objek melalui komposisi tanpa inheritance.

**Module**

- Unit kode yang mengenkapsulasi fungsionalitas terkait dan mengekspos API publik.

**Module Pattern**

- Pattern yang menggunakan IIFE dan closure untuk menciptakan enkapsulasi dan privacy.

**MVC (Model-View-Controller)**

- Pattern arsitektur yang memisahkan aplikasi menjadi tiga komponen utama: data (Model), UI (View), dan logic (Controller).

## N

**Namespace**

- Container untuk identifier (nama variabel, fungsi, class) untuk menghindari konflik nama.

**Named Export**

- Cara mengekspor beberapa item dari modul dengan nama spesifik.

## O

**Object Literal**

- Cara membuat objek langsung dengan notasi kurung kurawal `{}` tanpa constructor.

**Observer Pattern**

- Pattern behavioral di mana objek (subject) memberi tahu observers tentang perubahan state.

**Open/Closed Principle**

- Prinsip bahwa class harus terbuka untuk extension tapi tertutup untuk modification.

## P

**Pattern**

- Solusi umum untuk masalah desain yang berulang.

**Polyfill**

- Kode yang menyediakan fungsionalitas modern di browser lama yang tidak mendukungnya.

**Polymorphism** (Polimorfisme)

- Kemampuan objek berbeda merespons message yang sama dengan cara berbeda.

**Promise**

- Objek yang merepresentasikan hasil akhir operasi asinkron (berhasil atau gagal).

**Prototype**

- Mekanisme di mana objek JavaScript mewarisi properti dan method dari objek lain.

**Prototype Pattern**

- Pattern creational yang membuat objek baru dengan meng-clone objek yang sudah ada.

**Publish-Subscribe (Pub/Sub)**

- Pattern komunikasi di mana publisher mengirim pesan melalui channel dan subscriber menerima tanpa mengenal satu sama lain.

## R

**Receiver**

- Objek yang melakukan aksi sebenarnya dalam Command Pattern.

**Refactoring**

- Proses merestrukturisasi kode tanpa mengubah perilaku eksternalnya untuk meningkatkan struktur internal.

**Revealing Module Pattern**

- Variasi Module Pattern di mana semua member didefinisikan privat lalu di-reveal sebagai publik.

**Reusability**

- Kemampuan kode untuk digunakan kembali di konteks berbeda.

## S

**Scalability**

- Kemampuan sistem untuk menangani pertumbuhan beban kerja atau pengguna.

**Scope**

- Konteks di mana variabel dapat diakses (global, function, block scope).

**Separation of Concerns**

- Prinsip memisahkan program menjadi bagian-bagian berbeda yang menangani aspek spesifik.

**Singleton Pattern**

- Pattern creational yang membatasi instansiasi class menjadi hanya satu objek global.

**SOLID Principles**

- Lima prinsip desain berorientasi objek untuk membuat software maintainable dan scalable.

**State**

- Data yang disimpan dan dikelola oleh objek atau komponen.

**Static Method**

- Method yang milik class itu sendiri, bukan instance, dipanggil dengan nama class.

**Structural Pattern** (Pola Struktural)

- Kategori pattern yang fokus pada komposisi class dan objek. Contoh: Decorator, Facade, Flyweight.

**Subject**

- Objek yang diobservasi dalam Observer Pattern, memberi notifikasi ke observers.

**Subscriber**

- Objek yang menerima notifikasi dari publisher dalam Pub/Sub Pattern.

**Subclass**

- Class yang mewarisi dari class lain (parent/superclass).

**Super**

- Keyword untuk memanggil constructor atau method dari parent class.

## T

**Template**

- Pola atau blueprint untuk membuat sesuatu.

**Testability**

- Kemudahan sistem untuk diuji dengan unit test atau integration test.

**this**

- Keyword yang merujuk ke konteks eksekusi saat ini (objek yang memiliki method).

**Tight Coupling**

- Kondisi di mana komponen sangat bergantung satu sama lain, menyulitkan perubahan.

**Tree Shaking**

- Teknik menghilangkan kode yang tidak digunakan dari bundle untuk mengurangi ukuran.

## U

**Undo/Redo**

- Kemampuan membatalkan dan mengulang aksi, sering diimplementasikan dengan Command Pattern.

## V

**Variable**

- Container untuk menyimpan nilai data yang bisa berubah atau tetap.

## W

**Webpack**

- Bundler populer untuk JavaScript yang menggabungkan modul dan asset.

## Istilah Teknis Tambahan

**Adapter**

- Objek yang menerjemahkan antarmuka dari satu class menjadi antarmuka yang diharapkan client.

**Boilerplate**

- Kode yang harus ditulis berulang kali dengan sedikit variasi.

**Code Splitting**

- Teknik memecah bundle JavaScript menjadi chunk lebih kecil untuk loading optimal.

**Debouncing**

- Teknik membatasi seberapa sering fungsi dipanggil dengan menunda eksekusi sampai periode tenang.

**Default Export**

- Cara mengekspor satu item utama dari modul tanpa nama spesifik.

**Delegation**

- Teknik di mana objek meneruskan tanggung jawab ke objek lain.

**Destructuring**

- Sintaks ES6 untuk mengekstrak nilai dari array atau objek ke variabel terpisah.

**Event Loop**

- Mekanisme JavaScript untuk menangani operasi asinkron.

**Guard Clause**

- Kondisi di awal fungsi untuk validasi dan early return.

**Interface**

- Kontrak yang mendefinisikan method dan properti yang harus diimplementasikan class.

**Modular**

- Dibagi menjadi bagian-bagian independen yang dapat digabungkan.

**Optimization**

- Proses meningkatkan performa atau efisiensi kode.

**Overhead**

- Resource tambahan (waktu, memori) yang dibutuhkan untuk abstraksi atau pattern tertentu.

**Runtime**

- Waktu ketika program sedang berjalan (bukan waktu compile).

**Trade-off**

- Kompromi antara dua hal yang saling bertentangan dalam desain.

---

## Tips Penggunaan Glosarium

- **Bookmark halaman ini**: Gunakan sebagai referensi cepat saat belajar atau coding
- **Hubungkan dengan contoh**: Setiap istilah sebaiknya dipahami dalam konteks contoh kode nyata
- **Praktik aktif**: Coba implementasikan setiap pattern yang dipelajari untuk memperkuat pemahaman istilah
- **Buat catatan**: Tambahkan catatan pribadi di setiap istilah yang masih membingungkan

Glosarium ini akan membantu Anda memahami terminologi teknis yang muncul di semua 9 sesi materi JavaScript Design Patterns. Jangan ragu untuk merujuk kembali ke glosarium ini kapan saja saat menemui istilah yang kurang familiar!
