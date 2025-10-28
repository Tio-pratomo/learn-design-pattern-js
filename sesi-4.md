# Module Pattern dan Revealing Module Pattern

Sesi 4 membahas **Module Pattern** dan **Revealing Module Pattern** untuk enkapsulasi kode agar state privat terlindungi dan API publik terkontrol, sehingga antar bagian aplikasi berkomunikasi melalui **_boundary_** yang jelas. Penjelasan akan mencakup pendekatan klasik (IIFE) dan sintaks modern (ES6 Modules dengan `import`/`export`).

## Ringkasan sesi

- Module Pattern menggunakan IIFE (Immediately Invoked Function Expression) dan closure untuk menciptakan state privat dan mengekspos API publik melalui objek yang dikembalikan.
- Revealing Module Pattern adalah variasi yang lebih rapi di mana semua fungsi didefinisikan privat, lalu di-"reveal" (diungkapkan) sebagai publik melalui objek return.
- ES6 Modules (`import`/`export`) adalah pendekatan modern standar untuk modularitas di JavaScript, lebih eksplisit dan sudah didukung native oleh browser dan Node.js.

## Mengapa perlu Module Pattern

- Tanpa module, semua variabel dan fungsi jadi global, risiko bentrok nama (naming collision) tinggi, dan sulit melacak dependensi antar bagian kode.
- Module Pattern memisahkan concern, melindungi state privat dari akses luar, dan membuat kode lebih mudah di-maintain serta di-test karena boundary yang jelas.

## IIFE dan Closure: fondasi Module Pattern klasik

- **IIFE** adalah fungsi yang langsung dijalankan setelah didefinisikan, menciptakan scope privat yang tidak mencemari global namespace.
- **Closure** membuat variabel di dalam IIFE tetap bisa diakses oleh fungsi yang dikembalikan, meski IIFE sudah selesai dijalankan.
- **Kapan dipakai:** ketika butuh state privat tanpa class, atau ingin mengisolasi kode dari global scope untuk menghindari konflik.

**Contoh IIFE sederhana:**

```js
const greeting = (function () {
  const message = "Hello, World!"; // privat
  return function () {
    console.log(message);
  };
})();

greeting(); // "Hello, World!"
// message tidak bisa diakses dari luar
```

**Penjelasan kode:**

- IIFE membuat scope baru dengan variabel `message` yang privat.
- Fungsi yang dikembalikan "mengingat" `message` via closure.
- `greeting` adalah fungsi publik yang bisa dipanggil, tapi `message` tetap tersembunyi.

## Module Pattern klasik

- Module Pattern menggunakan IIFE untuk membuat scope privat, lalu mengembalikan objek berisi API publik yang mengakses state/method privat via closure.
- Kapan dipakai: ketika ingin struktur modul dengan state privat dan API terkontrol tanpa menggunakan class atau ES6 modules.

**Contoh Module Pattern:**

```js
const CounterModule = (function () {
  // State privat
  let count = 0;

  // Fungsi privat
  function logCount() {
    console.log(`Count: ${count}`);
  }

  // API publik
  return {
    increment() {
      count++;
      logCount();
    },
    decrement() {
      count--;
      logCount();
    },
    getCount() {
      return count;
    },
  };
})();

CounterModule.increment(); // "Count: 1"
CounterModule.increment(); // "Count: 2"
console.log(CounterModule.getCount()); // 2
console.log(CounterModule.count); // undefined (privat)
```

Penjelasan kode:

- `count` dan `logCount` adalah privat, hanya bisa diakses dari dalam module.
- Objek yang dikembalikan mengekspos `increment`, `decrement`, `getCount` sebagai API publik.
- Method publik mengakses state privat via closure, menciptakan enkapsulasi yang aman.

## Revealing Module Pattern

- **Revealing Module Pattern** mendefinisikan semua fungsi dan variabel sebagai privat, lalu "mengungkap" yang ingin dijadikan publik dengan me-return objek berisi pointer ke fungsi privat.
- Keuntungan: sintaks lebih konsisten, mudah melihat apa yang publik di bagian return, dan lebih mudah membaca struktur kode.
- **Kapan dipakai:** ketika ingin pendekatan module yang lebih rapi dan eksplisit tentang API publik.

**Contoh Revealing Module Pattern:**

```js
const CartModule = (function () {
  // State privat
  let items = [];

  // Fungsi privat
  function addItem(name, price) {
    items.push({ name, price });
  }

  function getTotal() {
    return items.reduce((sum, item) => sum + item.price, 0);
  }

  function getItemCount() {
    return items.length;
  }

  function clearCart() {
    items = [];
  }

  // Reveal: ekspos fungsi privat sebagai API publik
  return {
    add: addItem,
    total: getTotal,
    count: getItemCount,
    clear: clearCart,
  };
})();

CartModule.add("Buku", 50000);
CartModule.add("Pulpen", 5000);
console.log(CartModule.count()); // 2
console.log(CartModule.total()); // 55000
CartModule.clear();
console.log(CartModule.count()); // 0
```

**Penjelasan kode:**

- Semua fungsi didefinisikan secara privat dengan nama yang jelas (`addItem`, `getTotal`, dll).
- Objek return mengekspos fungsi privat dengan nama alias publik (`add`, `total`, `count`, `clear`).
- Pendekatan ini membuat struktur kode lebih mudah dibaca: bagian privat di atas, bagian publik di return.

## Kelebihan Module Pattern klasik

- Enkapsulasi state privat yang aman, tidak bisa diakses atau diubah dari luar module.
- Mengurangi polusi global namespace karena hanya API publik yang terekspos.
- Mudah diorganisir dan ditest karena boundary jelas antara privat dan publik.

## Kekurangan Module Pattern klasik

- Sulit untuk mengubah visibilitas member (dari privat ke publik atau sebaliknya) karena harus ubah di beberapa tempat.
- Tidak bisa mengakses member privat dari method yang ditambahkan kemudian (setelah module terbentuk).
- Member privat tidak bisa di-override untuk patch/bug fix, harus override method publik yang menggunakannya.

## ES6 Modules: pendekatan modern

- ES6 Modules menggunakan sintaks `export` dan `import` yang native di JavaScript, lebih eksplisit, dan mendukung static analysis (tree-shaking).
- Setiap file adalah module dengan scope sendiri; variabel tidak bocor ke global kecuali di-`export` secara eksplisit.
- Kapan dipakai: untuk semua proyek modern yang butuh modularitas, karena sintaksnya standar, didukung native browser/Node.js, dan tooling (bundler) sangat baik.

**Contoh ES6 Modules:**

**counter.js** (module):

```js
// State privat (tidak di-export)
let count = 0;

// Fungsi privat
function logCount() {
  console.log(`Count: ${count}`);
}

// Fungsi publik (di-export)
export function increment() {
  count++;
  logCount();
}

export function decrement() {
  count--;
  logCount();
}

export function getCount() {
  return count;
}
```

**app.js** (konsumen):

```js
import { increment, decrement, getCount } from "./counter.js";

increment(); // "Count: 1"
increment(); // "Count: 2"
console.log(getCount()); // 2
```

> **Penjelasan kode:**
>
> - Variabel `count` dan fungsi `logCount` tidak di-export, jadi privat dan tidak bisa diakses dari luar.
> - Fungsi `increment`, `decrement`, `getCount` di-export, menjadi API publik module.
> - `import` di `app.js` hanya mengambil yang di-export, menjaga enkapsulasi state privat.

## Named export vs Default export

- **Named export**: export beberapa member dengan nama spesifik, harus di-import dengan nama yang sama (atau alias).
- **Default export**: setiap file hanya bisa punya satu default export, di-import dengan nama bebas.
- **Kapan dipakai:** gunakan named export untuk modul dengan banyak fungsi/class, default export untuk modul dengan satu fungsi/class utama.

**Contoh Named export:**

```js
// math.js
export function add(a, b) {
  return a + b;
}
export function multiply(a, b) {
  return a * b;
}

// app.js
import { add, multiply } from "./math.js";
console.log(add(2, 3)); // 5
```

**Contoh Default export:**

```js
// logger.js
export default function log(message) {
  console.log(`[LOG] ${message}`);
}

// app.js
import log from "./logger.js";
log("Hello"); // "[LOG] Hello"
```

**Penjelasan:**

- Named export memerlukan kurung kurawal `{}` saat import dan nama harus sesuai (atau pakai `as` untuk alias).
- Default export tidak pakai kurung kurawal, dan nama saat import bebas.

## Contoh terpadu: Cart dengan ES6 Modules

**cart.js**:

```js
// State privat
let items = [];

// Fungsi privat
function calculateTotal() {
  return items.reduce((sum, item) => sum + item.price, 0);
}

// API publik
export function addItem(name, price) {
  items.push({ name, price });
}

export function getTotal() {
  return calculateTotal();
}

export function getItems() {
  return [...items]; // return copy agar tidak bisa diubah langsung
}

export function clearCart() {
  items = [];
}
```

**app.js**:

```js
import { addItem, getTotal, getItems, clearCart } from "./cart.js";

addItem("Laptop", 5000000);
addItem("Mouse", 150000);

console.log(getTotal()); // 5150000
console.log(getItems()); // [{ name: 'Laptop', price: 5000000 }, { name: 'Mouse', price: 150000 }]

clearCart();
console.log(getTotal()); // 0
```

> **Penjelasan kode:**
>
> - `items` dan `calculateTotal` privat karena tidak di-export.
> - API publik (`addItem`, `getTotal`, `getItems`, `clearCart`) di-export dan bisa diakses dari luar.
> - `getItems` return copy array agar state privat `items` tidak bisa diubah langsung dari luar (immutability pattern).

## Perbandingan cepat

| Pendekatan               | Ciri                                                                     | Kapan dipakai                                                                            |
| ------------------------ | ------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------- |
| Module Pattern (IIFE)    | **IIFE + closure**, return objek API publik; state privat aman           | Legacy code atau situasi tanpa build tool; enkapsulasi cepat tanpa ES6                   |
| Revealing Module Pattern | Semua fungsi privat, lalu reveal via objek return; sintaks lebih rapi    | Sama seperti Module Pattern, tapi lebih prefer konsistensi dan keterbacaan               |
| ES6 Modules              | `export`/`import` native; static analysis; tree-shaking; standard modern | Semua proyek modern; didukung browser/Node.js; tooling excellent; best practice saat ini |

## Checklist keputusan

- Butuh enkapsulasi cepat tanpa build tool atau untuk legacy browser lama? Gunakan Module Pattern atau Revealing Module Pattern.
- Membangun aplikasi modern dengan bundler (Webpack/Vite) atau target browser/Node.js modern? Gunakan ES6 Modules (`export`/`import`).
- Butuh banyak fungsi utility publik dari satu file? Gunakan named export.
- Satu file hanya punya satu class/fungsi utama? Gunakan default export.

## Catatan praktis

- ES6 Modules sudah menjadi standar industri dan best practice untuk modularitas JavaScript modern.
- Module Pattern klasik masih berguna untuk memahami konsep enkapsulasi dan closure, serta untuk maintain kode legacy.
- Hindari mencampur sintaks CommonJS (`require`/`module.exports`) dengan ES6 Modules dalam satu proyek untuk konsistensi.

Pada sesi berikutnya, materi berlanjut ke **Singleton Pattern** untuk memastikan hanya satu instance objek global yang terkontrol, lengkap dengan kapan sebaiknya dipakai dan kapan dihindari.
