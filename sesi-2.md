# Object di Javascript

Sesi 2 membahas cara membuat objek di JavaScript, fokus pada **Object Literal**, **Constructor Pattern**, dan **Prototype Pattern**, lengkap dengan contoh kode, cara pakai, serta kapan memilih masing‑masing pendekatan. Tujuannya agar pembuatan instance efisien, rapi, dan mudah di‑maintenance saat proyek bertambah kompleks.

## Ringkasan sesi

- Object Literal cocok untuk objek sederhana satuan, sedangkan Constructor dan Prototype ideal saat ingin banyak instance dengan perilaku bersama tanpa menduplikasi fungsi per objek.
- Inti praktik baik: definisikan method di prototype, bukan di dalam constructor, agar semua instance berbagi fungsi yang sama dan hemat memori.

## Object creation dasar

- Object Literal adalah cara paling cepat membentuk objek dengan pasangan key–value, pas untuk data atau “record” sederhana yang tidak butuh banyak instance homogen.
- Kapan dipakai: konfigurasi kecil, objek konstan, atau “satu‑dua objek” yang tidak memerlukan API bersama antar banyak instance.

**Contoh Object Literal:**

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

?> **Penjelasan:** pendekatan ini ringkas dan langsung, namun jika butuh banyak pengguna dengan perilaku sama, lebih baik gunakan Constructor + Prototype agar method tidak diduplikasi tiap objek.

## Constructor pattern

- Constructor adalah fungsi khusus yang dipakai dengan keyword `new` untuk menginisialisasi properti per instance, cocok saat ingin membuat banyak objek homogen dengan state berbeda.
- Praktik baik: taruh method bersama di prototype agar tidak tercipta ulang di setiap instance; hindari menaruh function per instance kecuali benar‑benar perlu menyimpan state privat per instance.

**Contoh Constructor + Prototype:**

```js
function User(name, role) {
  // Konstruktor: inisialisasi state per instance
  this.name = name;
  this.role = role;
}

// Method bersama: hanya satu fungsi dibagi semua instance
User.prototype.describe = function () {
  return `${this.name} (${this.role})`;
};

// Optional: static utility di konstruktor (bukan di prototype)
User.isAdmin = function (u) {
  return u.role === "admin";
};

const u1 = new User("Ayu", "admin");
const u2 = new User("Bimo", "editor");

console.log(u1.describe()); // "Ayu (admin)"
console.log(User.isAdmin(u1)); // true
```

**Cara pakai:**

- Gunakan `new User(…)` untuk menciptakan instance. Pastikan penamaan fungsi konstruktor diawali huruf kapital agar maksudnya jelas.
- Letakkan method bersama di `User.prototype` agar hemat memori dan konsisten antar instance.

**Kapan dipakai:**

- Saat memerlukan banyak instance objek dengan bentuk dan perilaku serupa, misalnya banyak entitas domain seperti `User`, `Product`, atau `Order`.
- Saat butuh tipe objek yang jelas dengan API konsisten, di mana pewarisan dan komposisi perilaku dapat disusun di atas prototype.

**Catatan pitfall:**

- Lupa menuliskan `new` akan membuat `this` merujuk ke global/undefined (tergantung mode), sehingga properti bisa bocor; gunakan konvensi Kapital atau guard di konstruktor.

**Guard opsional agar aman tanpa `new`:**

```js
function SafeUser(name, role) {
  if (!(this instanceof SafeUser)) return new SafeUser(name, role);
  this.name = name;
  this.role = role;
}
SafeUser.prototype.describe = function () {
  return `${this.name} (${this.role})`;
};
```

## Prototype pattern

- **Prototype pattern** memusatkan method di prototype sehingga seluruh instance berbagi referensi fungsi yang sama; ini inti model objek JavaScript yang berbasis prototype, bukan `class` tradisional.
- Dengan prototype, juga mudah membuat rantai pewarisan: objek anak mewarisi properti/method dari induknya melalui linkage prototipe.

Contoh memperluas prototype:

```js
function Cart() {
  this.items = [];
}
Cart.prototype.add = function (name, qty = 1) {
  this.items.push({ name, qty });
};
Cart.prototype.totalItems = function () {
  return this.items.reduce((n, it) => n + it.qty, 0);
};

const trolley = new Cart();
trolley.add("Buku", 2);
trolley.add("Pulpen");
console.log(trolley.totalItems()); // 3
```

Contoh pewarisan via Object.create:

```js
function Shape(color) {
  this.color = color;
}
Shape.prototype.getColor = function () {
  return this.color;
};

function Rectangle(color, width, height) {
  Shape.call(this, color); // "super" constructor
  this.width = width;
  this.height = height;
}
Rectangle.prototype = Object.create(Shape.prototype);
Rectangle.prototype.constructor = Rectangle;

Rectangle.prototype.area = function () {
  return this.width * this.height;
};

const r = new Rectangle("red", 10, 5);
console.log(r.getColor()); // "red"
console.log(r.area()); // 50
```

Cara pakai:

- Gunakan `Object.create(Parent.prototype)` untuk membuat prototype turunan, lalu set kembali constructor agar tidak hilang referensinya.
- Panggil `Parent.call(this, …)` di konstruktor anak untuk mewariskan inisialisasi properti induk.

Kapan dipakai:

- Ketika ingin berbagi perilaku secara efisien antarbanyak instance dan/atau membangun hierarki sederhana tanpa memperbanyak salinan fungsi.
- Saat ingin memisahkan “apa yang dimiliki semua instance” (prototype) dari “apa yang unik per instance” (state di dalam konstruktor).

## Perbandingan cepat

| Pendekatan     | Ciri                                                      | Kapan dipakai                                                                     |
| -------------- | --------------------------------------------------------- | --------------------------------------------------------------------------------- |
| Object Literal | Objek sekali jadi, cepat, tanpa cetakan/tipe eksplisit    | Data/konfigurasi kecil atau objek tunggal tanpa kebutuhan banyak instance homogen |
| Constructor    | Inisialisasi state per instance dengan new; API konsisten | Banyak instance homogen dengan kebutuhan method bersama melalui prototype         |
| Prototype      | Method dibagi semua instance; dasar pewarisan JS          | Optimisasi memori dan reuse perilaku, serta membangun hierarki sederhana          |

## Contoh terpadu: pengguna dan admin

- Contoh ini menggabungkan Constructor untuk state, Prototype untuk perilaku bersama, dan pewarisan untuk memperluas kemampuan tipe turunan.
- Tujuannya menunjukkan reuse method tanpa duplikasi fungsi di setiap instance sekaligus menjaga API konsisten.

```js
function User(name, role = "user") {
  this.name = name;
  this.role = role;
}
User.prototype.describe = function () {
  return `${this.name} (${this.role})`;
};

function Admin(name) {
  User.call(this, name, "admin");
}
Admin.prototype = Object.create(User.prototype);
Admin.prototype.constructor = Admin;
Admin.prototype.ban = function (user) {
  return `Banned: ${user.name}`;
};

const u = new User("Bimo");
const a = new Admin("Ayu");

console.log(u.describe()); // "Bimo (user)"
console.log(a.describe()); // "Ayu (admin)"
console.log(a.ban(u)); // "Banned: Bimo"
```

## Checklist keputusan

- Butuh 1–2 objek sederhana tanpa kebutuhan “tipe” dan method bersama? Pilih Object Literal.
- Butuh banyak instance seragam dengan state unik dan perilaku bersama? Pilih Constructor + Prototype.
- Butuh berbagi perilaku efisien dan/atau hierarki sederhana? Gunakan Prototype dan pola pewarisan berbasis Object.create.

Pada sesi berikutnya, materi berlanjut ke Module & Revealing Module untuk enkapsulasi state privat dan API publik yang terkontrol, sehingga antar bagian aplikasi berkomunikasi melalui boundary yang jelas.
