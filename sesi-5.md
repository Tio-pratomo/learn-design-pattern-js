# Singleton Pattern

Sesi 5 ini, membahas **Singleton Pattern** untuk memastikan hanya ada satu instance objek di seluruh aplikasi dengan akses global terkontrol. Penjelasan mencakup konsep, implementasi dengan ES6 class, cara pakai, serta kapan sebaiknya dipakai dan kapan dihindari karena potensi masalah coupling dan testability.

## Ringkasan sesi

- **Singleton Pattern** membatasi instansiasi class menjadi hanya satu objek tunggal yang dapat diakses secara global, cocok untuk koordinasi terpusat seperti konfigurasi atau event bus.
- Di JavaScript, Singleton biasanya diimplementasikan dengan menyimpan instance di closure atau static property, lalu mengembalikan instance yang sama setiap kali `getInstance()` dipanggil.
- Kapan dipakai: ketika benar-benar butuh satu instance global untuk koordinasi, seperti config store, cache, atau connection pool; hindari overuse karena dapat meningkatkan coupling dan menyulitkan testing.

## Definisi Singleton

- **Singleton** adalah pola desain yang membatasi instansiasi class menjadi tepat satu objek, memberikan akses global ke instance tersebut.
- Berbeda dengan static class atau object literal, Singleton mendukung lazy initialization (inisialisasi tertunda) sehingga instance baru dibuat saat pertama kali dibutuhkan, bukan saat aplikasi load.
- **Singleton** juga dapat diperluas (extended) melalui subclassing jika diperlukan variasi implementasi tanpa mengubah kode klien.

## Mengapa perlu Singleton

- Memastikan hanya ada satu titik akses untuk resource atau koordinasi tertentu di seluruh aplikasi, seperti konfigurasi global, logger, atau connection pool.
- Mendukung lazy initialization agar resource tidak digunakan sebelum benar-benar diperlukan, meningkatkan efisiensi memori dan startup time.
- Menyediakan namespace terisolasi yang melindungi implementasi dari global scope sekaligus menawarkan API publik yang konsisten.

## Implementasi Singleton dengan ES6 Class

- Gunakan static property untuk menyimpan instance tunggal, lalu method static `getInstance()` untuk mengembalikan instance yang sama setiap kali dipanggil.
- Constructor dapat dibuat privat (dengan konvensi atau guard) agar tidak bisa dipanggil langsung dengan `new`, memaksa penggunaan `getInstance()`.

**Contoh Singleton sederhana:**

```js
class Database {
  constructor() {
    // Guard: cegah pemanggilan langsung dengan new
    if (Database.instance) {
      return Database.instance;
    }

    // Inisialisasi state privat
    this.connection = null;
    this.connected = false;

    // Simpan instance
    Database.instance = this;
  }

  connect(config) {
    if (!this.connected) {
      this.connection = `Connected to ${config.host}`;
      this.connected = true;
      console.log(this.connection);
    }
  }

  getConnection() {
    return this.connection;
  }
}

// Penggunaan
const db1 = new Database();
db1.connect({ host: "localhost" });

const db2 = new Database();
console.log(db1 === db2); // true (instance yang sama)
console.log(db2.getConnection()); // "Connected to localhost"
```

> **Penjelasan kode:**
>
> - Constructor memeriksa apakah `Database.instance` sudah ada; jika ya, langsung return instance tersebut.
> - Jika belum ada, constructor menginisialisasi state lalu menyimpan `this` ke `Database.instance`.
> - Setiap kali `new Database()` dipanggil, akan selalu mengembalikan instance yang sama.

## Implementasi Singleton dengan getInstance() static

- Pendekatan yang lebih eksplisit dan mencegah pemanggilan `new` langsung dengan membuat constructor throw error atau dengan membuat getInstance() sebagai satu-satunya cara mendapatkan instance.

**Contoh Singleton dengan getInstance():**

```js
class Config {
  constructor() {
    // Cegah instantiasi langsung
    if (Config.instance) {
      throw new Error(
        "Gunakan Config.getInstance() untuk mendapatkan instance!"
      );
    }

    // State privat
    this.settings = new Map();
  }

  static getInstance() {
    if (!Config.instance) {
      Config.instance = new Config();
    }
    return Config.instance;
  }

  set(key, value) {
    this.settings.set(key, value);
  }

  get(key) {
    return this.settings.get(key);
  }

  has(key) {
    return this.settings.has(key);
  }
}

// Penggunaan
const config1 = Config.getInstance();
config1.set("apiUrl", "https://api.example.com");

const config2 = Config.getInstance();
console.log(config2.get("apiUrl")); // "https://api.example.com"
console.log(config1 === config2); // true

// Coba buat instance langsung akan throw error
try {
  const config3 = new Config();
} catch (e) {
  console.error(e.message); // "Gunakan Config.getInstance()..."
}
```

> **Penjelasan kode:**
>
> - Constructor throw error jika dipanggil langsung, memaksa penggunaan `getInstance()`.
> - `getInstance()` memeriksa apakah `Config.instance` sudah ada; jika belum, buat instance baru lalu simpan.
> - Semua pemanggilan `getInstance()` mengembalikan instance yang sama.

## Lazy Initialization

- Singleton mendukung lazy initialization, artinya instance baru dibuat saat pertama kali `getInstance()` dipanggil, bukan saat aplikasi di-load.
- Ini menghemat resource dan startup time, terutama jika Singleton melakukan operasi berat seperti membuka koneksi database atau membaca file besar.

**Contoh Lazy Initialization:**

```js
class Logger {
  constructor() {
    console.log("Logger initialized!");
    this.logs = [];
  }

  static getInstance() {
    if (!Logger.instance) {
      Logger.instance = new Logger();
    }
    return Logger.instance;
  }

  log(message) {
    const timestamp = new Date().toISOString();
    this.logs.push({ timestamp, message });
    console.log(`[${timestamp}] ${message}`);
  }

  getLogs() {
    return this.logs;
  }
}

// Logger belum diinisialisasi sampai getInstance() dipanggil
console.log("App started");

// Ini memicu inisialisasi Logger
const logger = Logger.getInstance(); // Output: "Logger initialized!"
logger.log("First log");

// Panggilan berikutnya tidak memicu inisialisasi lagi
const logger2 = Logger.getInstance();
logger2.log("Second log");

console.log(logger === logger2); // true
```

> **Penjelasan kode:**
>
> - Logger constructor baru dipanggil saat `getInstance()` dipanggil pertama kali.
> - Sebelum itu, tidak ada resource yang digunakan untuk Logger.
> - Pemanggilan `getInstance()` berikutnya hanya mengembalikan instance yang sudah ada tanpa inisialisasi ulang.

## Contoh praktis: Event Bus Singleton

- Event Bus adalah use case umum untuk Singleton, karena butuh satu titik koordinasi untuk publish/subscribe event di seluruh aplikasi.

```js
class EventBus {
  constructor() {
    if (EventBus.instance) {
      return EventBus.instance;
    }

    this.events = new Map();
    EventBus.instance = this;
  }

  static getInstance() {
    if (!EventBus.instance) {
      EventBus.instance = new EventBus();
    }
    return EventBus.instance;
  }

  subscribe(event, callback) {
    if (!this.events.has(event)) {
      this.events.set(event, new Set());
    }
    this.events.get(event).add(callback);

    // Return unsubscribe function
    return () => this.events.get(event).delete(callback);
  }

  publish(event, data) {
    const callbacks = this.events.get(event);
    if (callbacks) {
      callbacks.forEach((cb) => cb(data));
    }
  }

  clear(event) {
    if (event) {
      this.events.delete(event);
    } else {
      this.events.clear();
    }
  }
}

// Penggunaan di berbagai modul
// module1.js
const bus1 = EventBus.getInstance();
bus1.subscribe("user:login", (user) => {
  console.log("Module 1: User logged in:", user.name);
});

// module2.js
const bus2 = EventBus.getInstance();
bus2.subscribe("user:login", (user) => {
  console.log("Module 2: Update UI for:", user.name);
});

// app.js
const bus = EventBus.getInstance();
bus.publish("user:login", { name: "Ayu", role: "admin" });

// Semua subscriber di module berbeda menerima event yang sama
console.log(bus1 === bus2); // true
```

> **Penjelasan kode:**
>
> - EventBus harus singleton agar semua bagian aplikasi menggunakan bus yang sama.
> - Setiap modul bisa subscribe dan publish event tanpa perlu referensi eksplisit ke modul lain.
> - Ini menciptakan decoupling yang baik antara modul-modul yang berkomunikasi via event.

## Kapan dipakai Singleton

- **Configuration store**: satu tempat untuk menyimpan dan mengakses konfigurasi aplikasi global.
- **Logger**: satu instance untuk mengelola semua log di aplikasi.
- **Event Bus**: koordinasi publish/subscribe event lintas modul tanpa coupling langsung.
- **Cache**: satu tempat untuk menyimpan data yang di-cache agar tidak duplikat.
- **Connection Pool**: satu instance untuk mengelola koneksi database atau API.

## Kapan TIDAK dipakai Singleton

- **Overuse**: jangan jadikan semua class sebagai Singleton; hanya gunakan untuk resource yang benar-benar butuh koordinasi global.
- **Testing**: Singleton menyulitkan unit testing karena state global dan sulit di-mock atau di-reset antar test.
- **Tight Coupling**: Singleton dapat menyebabkan coupling tinggi karena banyak bagian aplikasi bergantung pada satu instance global.
- **Hidden Dependencies**: Singleton membuat dependensi tersembunyi karena tidak eksplisit di parameter fungsi, menyulitkan pelacakan alur data.

## Kelebihan Singleton

- Memastikan hanya ada satu instance untuk resource tertentu, mencegah konflik dan inkonsistensi.
- Akses global yang terkontrol melalui `getInstance()` memudahkan koordinasi lintas modul.
- Lazy initialization menghemat resource dengan hanya membuat instance saat dibutuhkan.

## Kekurangan Singleton

- Meningkatkan coupling karena banyak bagian aplikasi bergantung pada satu instance global.
- Menyulitkan unit testing karena state global dan sulit di-mock, di-stub, atau di-reset.
- Hidden dependencies membuat alur data tidak eksplisit, menyulitkan pemahaman dan debugging.
- Sulit di-extend atau di-patch karena private implementation terikat dengan instance tunggal.

## Alternatif Singleton

- **Dependency Injection**: pass instance sebagai parameter fungsi/constructor alih-alih akses global, membuat dependensi eksplisit dan mudah di-test.
- **ES6 Modules**: module ES6 sudah singleton secara default (hanya diload sekali), jadi bisa langsung export object literal tanpa pattern eksplisit.

**Contoh alternatif dengan ES6 Module:**

```js
// config.js - Singleton otomatis via module
const settings = new Map();

export function set(key, value) {
  settings.set(key, value);
}

export function get(key) {
  return settings.get(key);
}

// app.js
import { set, get } from "./config.js";
set("apiUrl", "https://api.example.com");
console.log(get("apiUrl"));
```

> **Penjelasan:**
>
> - Module ES6 di-load sekali dan di-cache, jadi `settings` otomatis singleton tanpa perlu pattern eksplisit.
> - Lebih sederhana dan eksplisit dibanding pattern Singleton klasik.

## Checklist keputusan

- Butuh koordinasi terpusat untuk resource global (config, logger, event bus, cache)? Pertimbangkan Singleton.
- Butuh lazy initialization untuk resource berat? Singleton cocok untuk ini.
- Aplikasi kecil atau butuh testability tinggi? Hindari Singleton, gunakan dependency injection atau ES6 module biasa.
- Sudah menggunakan ES6 modules? Export object literal langsung tanpa pattern eksplisit, lebih sederhana.

Pada sesi berikutnya, materi berlanjut ke **Observer/Publish-Subscribe Pattern** dan **Mediator Pattern** untuk koordinasi komunikasi antar komponen secara loosely coupled, lengkap dengan contoh implementasi event-driven architecture.
