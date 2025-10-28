# Konsep Design Pattern

Sesi 1 ini, membahas konsep inti design pattern, manfaat, struktur penulisan, kategori utama, anti‑pattern umum, serta sebuah contoh kecil agar langsung terasa relevansinya di JavaScript modern. Tujuannya adalah memberi kosakata dan kerangka berpikir yang konsisten sehingga pemilihan pola di sesi-sesi berikutnya terasa natural dan terarah saat membangun proyek.

## Tujuan

- Memahami definisi pattern sebagai solusi reusable untuk masalah berulang, sekaligus batasannya agar tidak dianggap resep sakti yang memecahkan semua persoalan.
- Mengenali struktur penulisan pola sehingga mudah membaca, membandingkan, dan mengajarkan pola kepada tim lain.
- Memetakan kategori utama pola (creational, structural, behavioral) sebagai peta jalan untuk sesi-sesi selanjutnya.

## Definisi

- **Design pattern** adalah solusi yang dapat digunakan kembali untuk masalah desain yang umum, dapat dipandang sebagai template yang dapat diadaptasi lintas konteks.
- **Tiga manfaat inti:** solusi terbukti, mudah digunakan ulang, dan ekspresif sebagai kosakata bersama untuk menggambarkan struktur solusi.
- **Pola bukan solusi final yang ketat**. **_Dia_** memberi skema solusi yang perlu disesuaikan dengan konteks dan tetap membutuhkan penilaian perancang yang baik.

## Manfaat

- Mengurangi waktu memikirkan struktur **_ad hoc_** sehingga fokus bisa dialihkan ke kualitas solusi dan pengurangan duplikasi kode yang tidak perlu.
- Menyediakan kosakata bersama yang mempercepat komunikasi dan memungkinkan perbaikan kolektif terhadap praktik terbaik dari waktu ke waktu.
- Dapat menurunkan ukuran basis kode lewat generalisasi fungsi yang berulang dan mendorong prinsip DRY secara praktis.

## Bukan resep pasti

- Pattern tidak menggantikan desainer atau perancang yang baik, dan tidak semua teknik atau algoritma, otomatis memenuhi syarat sebagai pattern yang lengkap.
- Seleksi yang tepat mengharuskan pemahaman konteks, **_trade‑off_**, dan konsekuensi perubahan arsitektur terhadap maintainability serta kinerja.

## Struktur pola

- **Komponen umum:** nama pola, deskripsi, konteks, masalah, solusi, rancangan, implementasi, ilustrasi, contoh, korekuisita, relasi, penggunaan nyata, dan diskusi.
- Struktur ini membantu pembaca cepat memahami kapan pola berlaku, bagaimana diimplementasikan, dan konsekuensi penggunaannya dalam sistem nyata.

## Pattern‑ity & Rule of Three

- **Tidak semua “ide bagus” adalah pattern**. Komunitas mensyaratkan pengujian dan pembuktian agar layak disebut pattern matang, sementara yang masih muda disebut proto‑pattern atau patlet.
- Rule of Three menilai rekuren melalui fitness of purpose, usefulness, dan applicability agar pola yang ditulis bukan hanya spekulatif.
- Dokumentasi yang baik wajib menunjukkan hubungan antar bagian sistem, bukan sekadar potongan modul yang kebetulan tampak mirip pola tertentu.

> [!note]
>
> **Rule of Three :**
>
> - Jangan membuat abstraksi atau menggeneralisasi kode hanya karena Anda menemukan dua tempat yang mirip.
> - Baru buat abstraksi atau generalisasi setelah Anda menemukan pola yang sama muncul untuk ketiga kalinya.
> - Tujuannya adalah untuk menghindari **_over-engineering_** dan **_premature abstraction_**, karena seringkali dua tempat yang terlihat serupa belum tentu akan tetap sama di masa depan.

> [!note]
>
> - Rekuren berarti **berulang**.
> - Maksudnya adalah mengevaluasi apakah suatu pola atau kode benar-benar muncul secara berkala (berulang) dalam proyek, bukan hanya kebetulan.

## Kategori utama

- **Creational:** mengendalikan proses pembuatan objek agar sesuai kebutuhan, misalnya **Constructor**, **Factory**, **Prototype**, **Singleton**, **Builder**.
- **Structural:** komposisi objek dan simplifikasi hubungan agar perubahan lokal tidak meruntuhkan struktur keseluruhan, misalnya **Decorator**, **Facade**, **Flyweight**, **Adapter**, **Proxy**.
- **Behavioral:** komunikasi antar objek dan orkestrasi kolaborasi, misalnya **Iterator**, **Mediator**, **Observer**, **Visitor**, **Command**, **Strategy**.

## Anti‑pattern umum

- **Anti‑pattern** adalah “pelajaran” dari solusi buruk beserta cara keluar darinya, penting untuk dikenali karena desain yang baik pun bisa menjadi buruk di konteks yang salah.
- Contoh di JavaScript: polusi global namespace, mengoper string ke setTimeout/setInterval, memodifikasi `Object.prototype`, inline JavaScript yang kaku, penyalahgunaan document.write alih‑alih API DOM(`textContent`, `insertAdjacent`, dll).

## Contoh singkat Facade

- Facade menyederhanakan antarmuka ke subsistem kompleks sehingga pemakaian harian jadi lebih ergonomis dan kurang rentan kesalahan implementasi detail.
- Contoh umum adalah abstraksi penambahan event listener lintas browser yang menyatukan beberapa cabang deteksi fitur menjadi satu fungsi sederhana.

```js
// Contoh gaya Facade untuk event
function addMyEvent(el, ev, fn) {
  if (el.addEventListener) {
    el.addEventListener(ev, fn, false);
  } else if (el.attachEvent) {
    el.attachEvent("on" + ev, fn);
  } else {
    el["on" + ev] = fn;
  }
}
```

- Inti nilainya: konsumen cukup mengandalkan satu API yang stabil sementara kompatibilitas dan detail subsistem disembunyikan di balik facade.

## Panduan praktis

- Utamakan pola saat masalah benar‑benar berulang dan kompleksitas mulai meningkat, bukan sejak awal untuk semua hal.
- Pilih pola yang meminimalkan coupling dan memaksimalkan keterbacaan sekaligus testability, lalu dokumentasikan konteks dan konsekuensi singkatnya.
- Saat menulis atau mengadaptasi pola, sediakan contoh minimal yang nyata dan rujukan relasi dengan pola lain agar mudah dipelajari tim.

## Hasil sesi

- Setelah sesi ini, peserta memiliki definisi operasional pattern, struktur dokumentasinya, kategori utama, serta daftar anti‑pattern yang perlu dihindari.
- Sesi berikutnya akan mulai masuk ke pola konkret di JavaScript dimulai dari object creation, Constructor, dan Prototype, lengkap dengan contoh kode dan kriteria “kapan dipakai”.
