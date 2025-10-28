# Mixin, Decorator, dan Flyweight Pattern

Baik, Sesi 8 membahas **Mixin Pattern**, **Decorator Pattern**, dan **Flyweight Pattern** untuk komposisi perilaku, extensibility dinamis, dan optimisasi memori melalui berbagi state intrinsik. Penjelasan mencakup konsep, implementasi dengan ES6, cara pakai, serta kapan sebaiknya dipakai dan kapan dihindari.

### Ringkasan sesi

- Mixin Pattern menambahkan perilaku ke objek/class melalui komposisi tanpa pewarisan, memungkinkan reuse fungsi modular lintas berbagai tipe objek.
- Decorator Pattern membungkus objek untuk menambah tanggung jawab secara dinamis tanpa mengubah kode asli, memberikan fleksibilitas dalam extensibility.
- Flyweight Pattern mengoptimasi memori dengan berbagi state intrinsik (data yang sama) di antara banyak objek serupa, sangat efektif untuk event delegation dan rendering banyak elemen.

---

### Mixin Pattern

- Mixin adalah objek berisi metod reusable yang dapat dicampurkan (mixed in) ke class atau objek lain tanpa menggunakan inheritance.
- Mixin menyediakan cara untuk berbagi perilaku lintas class yang tidak memiliki hubungan hierarki, mendukung komposisi over inheritance.
- Kapan dipakai: ketika butuh komposisi perilaku modular tanpa membuat hierarki inheritance yang dalam; ketika beberapa class berbeda butuh perilaku yang sama.

**Contoh Mixin Pattern dengan ES6:**

```js
// Mixin: kumpulan metod reusable
const canFly = {
  fly() {
    console.log(`${this.name} is flying!`);
  },
  land() {
    console.log(`${this.name} has landed.`);
  },
};

const canSwim = {
  swim() {
    console.log(`${this.name} is swimming!`);
  },
};

// Class dasar
class Animal {
  constructor(name) {
    this.name = name;
  }
}

// Terapkan mixin ke class
class Bird extends Animal {}
Object.assign(Bird.prototype, canFly);

class Duck extends Animal {}
Object.assign(Duck.prototype, canFly, canSwim);

// Penggunaan
const eagle = new Bird("Eagle");
eagle.fly(); // "Eagle is flying!"
eagle.land(); // "Eagle has landed."

const donald = new Duck("Donald");
donald.fly(); // "Donald is flying!"
donald.swim(); // "Donald is swimming!"
```

Penjelasan kode:

- `canFly` dan `canSwim` adalah mixin berisi metod yang dapat di-reuse.
- `Object.assign(Bird.prototype, canFly)` mencampurkan metod dari `canFly` ke prototype `Bird`.
- `Duck` mendapat kedua mixin, sehingga bisa fly dan swim tanpa inheritance kompleks.

#### Contoh praktis: Logger dan Validator Mixin

```js
// Mixin untuk logging
const loggerMixin = {
  log(message) {
    console.log(`[${this.constructor.name}] ${message}`);
  },
  logError(error) {
    console.error(`[${this.constructor.name}] ERROR:`, error);
  },
};

// Mixin untuk validation
const validatorMixin = {
  validate(data) {
    if (!data || Object.keys(data).length === 0) {
      this.logError("Invalid data");
      return false;
    }
    return true;
  },
};

// Class yang menggunakan mixin
class User {
  constructor(name, email) {
    this.name = name;
    this.email = email;
  }

  save() {
    if (this.validate({ name: this.name, email: this.email })) {
      this.log(`Saving user: ${this.name}`);
      // logic simpan ke database
    }
  }
}

Object.assign(User.prototype, loggerMixin, validatorMixin);

// Penggunaan
const user = new User("Ayu", "ayu@example.com");
user.save();
// Output:
// [User] Saving user: Ayu
```

Penjelasan:

- `loggerMixin` dan `validatorMixin` adalah metod terpisah yang di-mix ke `User`.
- User dapat menggunakan `log`, `logError`, dan `validate` tanpa mendefinisikannya sendiri.

#### Kapan dipakai Mixin

- Butuh berbagi perilaku lintas class yang tidak punya relasi inheritance.
- Ingin komposisi modular tanpa membuat hierarki class yang rumit.
- Multiple inheritance tidak didukung JavaScript, mixin solusi alternatif.

#### Kelebihan dan kekurangan

- **Kelebihan**: reusability tinggi, komposisi fleksibel, menghindari hierarki inheritance yang dalam.
- **Kekurangan**: collision nama metod jika mixin memiliki metod sama, sulit tracking asal metod dalam debugging.

---

### Decorator Pattern

- Decorator Pattern membungkus objek untuk menambah perilaku baru tanpa mengubah kode asli, memungkinkan extensibility dinamis.
- Pattern ini mengikuti Open/Closed Principle: class terbuka untuk extension, tertutup untuk modification.
- Kapan dipakai: ketika butuh menambah fitur ke objek secara dinamis tanpa ubah class; ketika subclassing tidak praktis karena banyak kombinasi fitur.

Contoh Decorator Pattern dengan ES6:

```js
// Base component
class Coffee {
  cost() {
    return 10000;
  }

  description() {
    return "Coffee";
  }
}

// Decorator base class
class CoffeeDecorator {
  constructor(coffee) {
    this.coffee = coffee;
  }

  cost() {
    return this.coffee.cost();
  }

  description() {
    return this.coffee.description();
  }
}

// Concrete decorators
class MilkDecorator extends CoffeeDecorator {
  cost() {
    return this.coffee.cost() + 2000;
  }

  description() {
    return `${this.coffee.description()}, Milk`;
  }
}

class SugarDecorator extends CoffeeDecorator {
  cost() {
    return this.coffee.cost() + 1000;
  }

  description() {
    return `${this.coffee.description()}, Sugar`;
  }
}

class WhipDecorator extends CoffeeDecorator {
  cost() {
    return this.coffee.cost() + 3000;
  }

  description() {
    return `${this.coffee.description()}, Whipped Cream`;
  }
}

// Penggunaan
let myCoffee = new Coffee();
console.log(myCoffee.description(), "-", myCoffee.cost());
// "Coffee - 10000"

myCoffee = new MilkDecorator(myCoffee);
console.log(myCoffee.description(), "-", myCoffee.cost());
// "Coffee, Milk - 12000"

myCoffee = new SugarDecorator(myCoffee);
console.log(myCoffee.description(), "-", myCoffee.cost());
// "Coffee, Milk, Sugar - 13000"

myCoffee = new WhipDecorator(myCoffee);
console.log(myCoffee.description(), "-", myCoffee.cost());
// "Coffee, Milk, Sugar, Whipped Cream - 16000"
```

Penjelasan kode:

- `Coffee` adalah base component dengan perilaku dasar.
- `CoffeeDecorator` adalah base decorator yang menerima objek coffee dan delegate method call.
- `MilkDecorator`, `SugarDecorator`, `WhipDecorator` adalah concrete decorator yang menambah perilaku tambahan.
- Setiap decorator membungkus objek sebelumnya, menambah biaya dan deskripsi.

#### Contoh praktis: Fetch with Decorators

```js
// Base fetch function
async function baseFetch(url) {
  const response = await fetch(url);
  if (!response.ok) throw new Error(`HTTP Error: ${response.status}`);
  return response.json();
}

// Decorator: retry
function withRetry(fetchFn, maxRetries = 3) {
  return async function (url) {
    let lastError;
    for (let i = 0; i < maxRetries; i++) {
      try {
        return await fetchFn(url);
      } catch (error) {
        lastError = error;
        console.log(`Retry ${i + 1}/${maxRetries}`);
      }
    }
    throw lastError;
  };
}

// Decorator: logging
function withLogging(fetchFn) {
  return async function (url) {
    console.log(`Fetching: ${url}`);
    const result = await fetchFn(url);
    console.log(`Success: ${url}`);
    return result;
  };
}

// Decorator: caching
function withCache(fetchFn) {
  const cache = new Map();
  return async function (url) {
    if (cache.has(url)) {
      console.log(`Cache hit: ${url}`);
      return cache.get(url);
    }
    const result = await fetchFn(url);
    cache.set(url, result);
    return result;
  };
}

// Komposisi decorators
let enhancedFetch = baseFetch;
enhancedFetch = withRetry(enhancedFetch, 2);
enhancedFetch = withLogging(enhancedFetch);
enhancedFetch = withCache(enhancedFetch);

// Penggunaan
enhancedFetch("https://api.example.com/users")
  .then((data) => console.log(data))
  .catch((err) => console.error(err));
```

Penjelasan:

- Setiap decorator adalah higher-order function yang membungkus fungsi fetch sebelumnya.
- Decorator dapat dikombinasikan secara fleksibel untuk menambah fitur retry, logging, caching tanpa ubah `baseFetch`.

#### Kapan dipakai Decorator

- Butuh menambah fitur ke objek secara dinamis tanpa ubah class asli.
- Kombinasi fitur banyak, subclassing tidak praktis (akan menghasilkan class explosion).
- Ingin mematuhi Open/Closed Principle.

#### Kelebihan dan kekurangan

- **Kelebihan**: fleksibel, reusable, sesuai Open/Closed Principle, komposisi fitur mudah.
- **Kekurangan**: banyak decorator bisa membuat debugging sulit, urutan decorator penting dan bisa membingungkan.

---

### Flyweight Pattern

- Flyweight Pattern mengoptimasi penggunaan memori dengan berbagi data intrinsik (state yang sama) di antara banyak objek, sementara data ekstrinsik (state unik) disimpan di luar.
- Pattern ini efektif saat aplikasi harus membuat banyak objek serupa yang sebagian besar propertinya sama.
- Kapan dipakai: ketika ada banyak objek serupa yang menghabiskan memori; ketika sebagian besar state objek bisa di-share (intrinsic) dan sisanya unique (extrinsic).

Contoh Flyweight Pattern dengan ES6:

```js
// Flyweight: Book (intrinsic state)
class Book {
  constructor(title, author, isbn) {
    this.title = title;
    this.author = author;
    this.isbn = isbn;
  }
}

// Flyweight Factory
class BookFactory {
  constructor() {
    this.books = new Map();
  }

  createBook(title, author, isbn) {
    const existingBook = this.books.get(isbn);
    if (existingBook) {
      console.log(`Reusing existing book: ${isbn}`);
      return existingBook;
    }

    const book = new Book(title, author, isbn);
    this.books.set(isbn, book);
    console.log(`Creating new book: ${isbn}`);
    return book;
  }

  getTotalBooks() {
    return this.books.size;
  }
}

// BookRecord: extrinsic state
class BookRecord {
  constructor(book, availability, location) {
    this.book = book; // intrinsic (shared)
    this.availability = availability; // extrinsic (unique)
    this.location = location; // extrinsic (unique)
  }

  display() {
    console.log(
      `${this.book.title} by ${this.book.author} - ${this.availability} - ${this.location}`
    );
  }
}

// Library Collection
class Library {
  constructor() {
    this.factory = new BookFactory();
    this.records = [];
  }

  addBook(title, author, isbn, availability, location) {
    const book = this.factory.createBook(title, author, isbn);
    const record = new BookRecord(book, availability, location);
    this.records.push(record);
  }

  displayBooks() {
    this.records.forEach((record) => record.display());
  }

  getStats() {
    console.log(`Total unique books: ${this.factory.getTotalBooks()}`);
    console.log(`Total records: ${this.records.length}`);
  }
}

// Penggunaan
const library = new Library();

// Tambah banyak copy buku yang sama
library.addBook("Learning JS", "Addy Osmani", "123", "Available", "Shelf A1");
library.addBook("Learning JS", "Addy Osmani", "123", "Borrowed", "Shelf A2");
library.addBook("Learning JS", "Addy Osmani", "123", "Available", "Shelf B1");
library.addBook("Design Patterns", "GoF", "456", "Available", "Shelf C1");

// Output:
// Creating new book: 123
// Reusing existing book: 123
// Reusing existing book: 123
// Creating new book: 456

library.displayBooks();
// Learning JS by Addy Osmani - Available - Shelf A1
// Learning JS by Addy Osmani - Borrowed - Shelf A2
// Learning JS by Addy Osmani - Available - Shelf B1
// Design Patterns by GoF - Available - Shelf C1

library.getStats();
// Total unique books: 2
// Total records: 4
```

Penjelasan kode:

- `Book` adalah flyweight berisi intrinsic state (title, author, isbn) yang di-share.
- `BookFactory` memastikan hanya satu instance `Book` per ISBN yang di-create, sisanya reuse.
- `BookRecord` menyimpan extrinsic state (availability, location) yang unik per record.
- Dengan 4 records tapi hanya 2 unique books, kita hemat memori karena data buku di-share.

#### Contoh praktis: Event Delegation dengan Flyweight

- Event delegation adalah contoh praktis Flyweight di DOM: satu event handler di-share untuk banyak elemen child.

```js
// Tanpa Flyweight: attach handler ke setiap tombol
document.querySelectorAll(".btn-like").forEach((btn) => {
  btn.addEventListener("click", function () {
    const id = this.dataset.id;
    console.log("Liked item:", id);
  });
});
// Banyak handler terpisah = boros memori

// Dengan Flyweight: satu handler untuk semua tombol
document.body.addEventListener("click", (e) => {
  if (e.target.matches(".btn-like")) {
    const id = e.target.dataset.id;
    console.log("Liked item:", id);
  }
});
// Satu handler = hemat memori dan performa lebih baik
```

Penjelasan:

- Approach pertama membuat handler terpisah untuk setiap tombol, konsumsi memori tinggi.
- Approach kedua (event delegation) menggunakan satu handler di parent yang di-share semua child, intrinsic state (handler) di-share, extrinsic state (id) diambil saat event terjadi.

#### Kapan dipakai Flyweight

- Aplikasi membuat banyak objek serupa yang menghabiskan memori signifikan.
- Sebagian besar state objek bisa di-share (intrinsic) dan sisanya unique (extrinsic).
- Event delegation di DOM untuk handle banyak elemen dengan perilaku serupa.

#### Kelebihan dan kekurangan

- **Kelebihan**: mengurangi konsumsi memori drastis, meningkatkan performa saat banyak objek serupa.
- **Kekurangan**: kompleksitas kode meningkat dengan pemisahan intrinsic/extrinsic state, overhead computation saat mengekstrak extrinsic state.

---

### Perbandingan cepat

| Pattern   | Tujuan                                                      | Kapan dipakai                                                             |
| --------- | ----------------------------------------------------------- | ------------------------------------------------------------------------- |
| Mixin     | Komposisi perilaku tanpa inheritance; reuse metod modular   | Berbagi perilaku lintas class tanpa hierarki; komposisi over inheritance  |
| Decorator | Extensibility dinamis; tambah perilaku tanpa ubah kode asli | Tambah fitur dinamis; kombinasi fitur banyak; Open/Closed Principle       |
| Flyweight | Optimisasi memori; share intrinsic state antar banyak objek | Banyak objek serupa; sebagian besar state bisa di-share; event delegation |

---

### Checklist keputusan

- Butuh komposisi perilaku modular tanpa inheritance? Gunakan Mixin Pattern.
- Butuh menambah fitur dinamis tanpa ubah class asli? Gunakan Decorator Pattern.
- Aplikasi membuat banyak objek serupa yang boros memori? Gunakan Flyweight Pattern.
- Event delegation untuk banyak elemen DOM dengan perilaku sama? Flyweight via event bubbling.

Pada sesi berikutnya (sesi terakhir), materi akan fokus pada **Proyek akhir** yang menggabungkan semua pattern yang sudah dipelajari dalam aplikasi "Catalog App" yang komprehensif untuk merasakan dampak arsitektural kombinasi design patterns.
