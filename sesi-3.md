# ES6 Class dan Object di Javascript

Baik, Sesi 3 akan menggunakan sintaks **class ES6** yang lebih familiar dan tidak membingungkan dibanding constructor function konvensional pada sesi sebelumnya. Sintaks class ES6 sudah tersedia sejak 2015 dan membuat pembuatan objek, pewarisan, serta pengelolaan method jauh lebih jelas dan mudah dipahami, khususnya bagi pemula atau yang datang dari bahasa lain.

### Ringkasan sesi

- **Class ES6** adalah sintaks modern untuk membuat objek dengan struktur dan perilaku yang konsisten; di balik layar tetap berbasis prototype, namun ditulis lebih rapi dan eksplisit.
- **Constructor** di dalam class menginisialisasi state per instance, sedangkan method yang didefinisikan di class secara otomatis ditambahkan ke prototype sehingga dibagi oleh semua instance.
- **Pewarisan(Inheritance)** dilakukan dengan keyword `extends` dan `super()`, membuat hierarki objek jauh lebih mudah dibaca dan di-maintain dibanding pola prototype klasik.

### Object Literal sederhana

- **Object Literal** tetap berguna untuk objek tunggal atau konfigurasi kecil yang tidak perlu banyak instance homogen.
- Kapan dipakai: data satu‑kali, konfigurasi, atau objek konstan tanpa kebutuhan membuat banyak objek serupa.

Contoh Object Literal:

```js
const user = {
  name: "Ayu",
  role: "admin",
  describe() {
    return `${this.name} (${this.role})`;
  },
};

console.log(user.describe()); // "Ayu (admin)"
```

> **Penjelasan:** pendekatan ini cepat dan langsung, cocok untuk satu objek; jika butuh banyak user dengan perilaku sama, lebih baik gunakan class.

### Class ES6 dasar

- Class adalah template untuk membuat objek; gunakan keyword `class`, lalu definisikan `constructor()` untuk inisialisasi properti dan method untuk perilaku.
- Praktik baik: method yang ditulis di dalam class otomatis ditambahkan ke prototype, sehingga semua instance berbagi fungsi yang sama tanpa duplikasi.

**Contoh class User:**

```js
class User {
  // Constructor: inisialisasi state per instance
  constructor(name, role) {
    this.name = name;
    this.role = role;
  }

  // Method: otomatis ditambahkan ke prototype
  describe() {
    return `${this.name} (${this.role})`;
  }

  // Static method: milik class, bukan instance
  static isAdmin(user) {
    return user.role === "admin";
  }
}

// Buat instance
const u1 = new User("Ayu", "admin");
const u2 = new User("Bimo", "editor");

console.log(u1.describe()); // "Ayu (admin)"
console.log(User.isAdmin(u1)); // true
```

**Cara pakai:**

- Gunakan `new NamaClass(...)` untuk membuat instance; constructor akan dipanggil otomatis untuk menginisialisasi properti.
- Method di dalam class dibagi semua instance via prototype, sehingga hemat memori.
- Static method (dengan keyword `static`) adalah method milik class itu sendiri, bukan instance, cocok untuk utility function.

**Kapan dipakai:**

- Saat memerlukan banyak instance objek dengan bentuk dan perilaku serupa, misalnya entitas domain seperti `User`, `Product`, `Order`.
- Saat butuh tipe objek yang jelas dengan API konsisten, di mana pewarisan dan komposisi perilaku dapat disusun dengan mudah.

### Pewarisan dengan extends dan super

- **Pewarisan(Inheritance)** di class ES6 menggunakan keyword `extends` untuk membuat class turunan, dan `super()` untuk memanggil constructor parent.
- Dengan `extends`, class anak mewarisi semua method dan properti parent, lalu bisa menambah atau override perilaku sesuai kebutuhan.

**Contoh pewarisan:**

```js
class Shape {
  constructor(color) {
    this.color = color;
  }

  getColor() {
    return this.color;
  }
}

class Rectangle extends Shape {
  constructor(color, width, height) {
    super(color); // Panggil constructor parent
    this.width = width;
    this.height = height;
  }

  area() {
    return this.width * this.height;
  }
}

const rect = new Rectangle("red", 10, 5);
console.log(rect.getColor()); // "red" (dari Shape)
console.log(rect.area()); // 50 (dari Rectangle)
```

**Cara pakai:**

- Gunakan `extends ParentClass` di definisi class anak.
- Panggil `super(...)` di dalam constructor anak untuk menginisialisasi properti parent sebelum properti anak.
- Class anak otomatis punya akses ke semua method parent, dan bisa menambah method baru atau override method parent.

**Kapan dipakai:**

- Ketika ada hierarki konsep yang jelas (misalnya Shape → Rectangle, Animal → Dog) dan ingin reuse perilaku parent tanpa duplikasi kode.
- Saat ingin memisahkan "apa yang umum" (di parent) dari "apa yang spesifik" (di child) untuk maintainability yang lebih baik.

### Contoh terpadu: User dan Admin

- Contoh ini menggabungkan class dasar untuk state dan method bersama, serta pewarisan untuk memperluas kemampuan tipe turunan.
- Tujuannya menunjukkan reuse method tanpa duplikasi fungsi di setiap instance sekaligus menjaga API konsisten.

```js
class User {
  constructor(name, role = "user") {
    this.name = name;
    this.role = role;
  }

  describe() {
    return `${this.name} (${this.role})`;
  }
}

class Admin extends User {
  constructor(name) {
    super(name, "admin"); // Set role otomatis jadi 'admin'
  }

  ban(user) {
    return `Banned: ${user.name}`;
  }
}

const u = new User("Bimo");
const a = new Admin("Ayu");

console.log(u.describe()); // "Bimo (user)"
console.log(a.describe()); // "Ayu (admin)"
console.log(a.ban(u)); // "Banned: Bimo"
```

**Penjelasan kode:**

- `User` adalah class dasar dengan constructor untuk `name` dan `role`, serta method `describe()` untuk menampilkan info.
- `Admin` mewarisi `User` dengan `extends`, lalu memanggil `super(name, 'admin')` agar role otomatis di-set jadi `'admin'`.
- Method `ban(user)` hanya ada di `Admin`, menunjukkan tambahan perilaku khusus untuk admin.
- Semua instance berbagi method via prototype, sehingga efisien dan mudah di-maintain.

### Contoh lain: Cart dengan method

- Contoh ini menunjukkan class dengan state berupa array dan method untuk memanipulasi state tersebut.

```js
class Cart {
  constructor() {
    this.items = [];
  }

  add(name, qty = 1) {
    this.items.push({ name, qty });
  }

  totalItems() {
    return this.items.reduce((sum, item) => sum + item.qty, 0);
  }

  clear() {
    this.items = [];
  }
}

const cart = new Cart();
cart.add("Buku", 2);
cart.add("Pulpen");
console.log(cart.totalItems()); // 3
cart.clear();
console.log(cart.totalItems()); // 0
```

Penjelasan kode:

- Constructor menginisialisasi `items` sebagai array kosong.
- Method `add` menambah item baru ke array.
- Method `totalItems` menghitung total quantity dari semua item.
- Method `clear` mengosongkan keranjang.

### Perbandingan cepat

| Pendekatan      | Ciri                                                                          | Kapan dipakai                                                                       |
| --------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| Object Literal  | Objek sekali jadi, cepat, tanpa cetakan/tipe eksplisit                        | Data/konfigurasi kecil atau objek tunggal tanpa kebutuhan banyak instance homogen   |
| Class ES6       | Template jelas dengan constructor dan method; sintaks modern dan mudah dibaca | Banyak instance homogen dengan kebutuhan method bersama dan/atau hierarki pewarisan |
| Extends + Super | Pewarisan eksplisit dengan keyword `extends`; reuse kode parent dengan mudah  | Hierarki konsep yang jelas dan ingin berbagi perilaku umum tanpa duplikasi          |

### Checklist keputusan

- Butuh 1–2 objek sederhana tanpa kebutuhan "tipe" dan method bersama? Pilih Object Literal.
- Butuh banyak instance seragam dengan state unik dan perilaku bersama? Pilih Class ES6.
- Butuh hierarki pewarisan yang jelas dan reuse kode parent? Gunakan `extends` dan `super()`.

### Catatan penting

- **Class ES6 di balik layar tetap menggunakan prototype JavaScript**, namun sintaksnya jauh lebih bersih dan mudah dipahami dibanding constructor function klasik.
- Semua method yang didefinisikan di class otomatis ditambahkan ke prototype, sehingga hemat memori karena tidak diduplikasi per instance.
- Pewarisan dengan `extends` jauh lebih eksplisit dan mudah dibaca dibanding pattern `Object.create` dan `call()` manual.

Pada sesi berikutnya, materi berlanjut ke Module & Revealing Module untuk enkapsulasi state privat dan API publik yang terkontrol, sehingga antar bagian aplikasi berkomunikasi melalui boundary yang jelas.
