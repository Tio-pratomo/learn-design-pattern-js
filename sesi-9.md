# Proyek Akhir: Catalog App

Baik, Sesi 9 (sesi terakhir) akan fokus pada **Proyek Akhir: Catalog App** yang menggabungkan semua design pattern yang telah dipelajari dalam aplikasi praktis dan komprehensif. Proyek ini mendemonstrasikan bagaimana pattern-pattern tersebut bekerja bersama untuk menciptakan aplikasi yang maintainable, scalable, dan well-structured.

## Ringkasan sesi

- Proyek ini adalah aplikasi katalog produk sederhana dengan fitur list, detail, filter, favorite/undo, yang menerapkan berbagai pattern secara terintegrasi.
- Tujuannya agar peserta merasakan dampak praktis dari kombinasi pattern dalam satu aplikasi nyata, memahami kapan dan mengapa pattern tertentu dipilih.
- Pattern yang diterapkan: Module (ES6), Factory, Singleton, Observer/PubSub, Mediator, Command, Facade, Decorator, Flyweight, dengan penjelasan mengapa setiap pattern digunakan di konteks spesifik.

---

## Deskripsi proyek

**Catalog App** adalah aplikasi katalog produk dengan fitur:

- **Product List**: menampilkan daftar produk dengan thumbnail dan info singkat
- **Product Detail**: menampilkan detail lengkap produk saat diklik
- **Filter & Search**: filter produk berdasarkan kategori dan pencarian keyword
- **Favorite**: user bisa menambahkan produk ke favorit dengan undo/redo support
- **Event-driven**: perubahan state (filter, favorite) memicu update UI reaktif

---

## Struktur folder

```
catalog-app/
├── index.html
├── styles.css
├── src/
│   ├── core/
│   │   ├── eventBus.js       # Pub/Sub (Observer)
│   │   ├── config.js         # Singleton
│   │   ├── http.js           # Facade
│   │   └── commandManager.js # Command (undo/redo)
│   ├── data/
│   │   ├── productService.js # Module + Facade
│   │   └── adapterFactory.js # Factory
│   ├── ui/
│   │   ├── productList.js    # View + Flyweight (event delegation)
│   │   ├── productDetail.js  # View
│   │   ├── filterBar.js      # View + Mediator
│   │   └── decorators.js     # Decorator (logging, retry)
│   └── app.js                # Bootstrap + wiring
```

---

## Pattern mapping & penjelasan

### 1. ES6 Modules untuk modularitas

- **Kenapa**: memisahkan concern, enkapsulasi, dan dependency management yang jelas.
- **Dimana**: semua file menggunakan `export`/`import` untuk berbagi fungsi antar modul.

**core/eventBus.js** (Pub/Sub):

```js
class EventBus {
  constructor() {
    this.events = new Map();
  }

  subscribe(event, callback) {
    if (!this.events.has(event)) {
      this.events.set(event, new Set());
    }
    this.events.get(event).add(callback);
    return () => this.events.get(event).delete(callback);
  }

  publish(event, data) {
    const callbacks = this.events.get(event);
    if (callbacks) {
      callbacks.forEach((cb) => cb(data));
    }
  }
}

export const eventBus = new EventBus();
```

**Penjelasan**: EventBus adalah Singleton (instance tunggal) yang menerapkan Pub/Sub untuk koordinasi loosely-coupled antar modul.

---

### 2. Singleton Pattern untuk konfigurasi global

- **Kenapa**: satu titik akses untuk konfigurasi aplikasi (API URL, settings).
- **Dimana**: `core/config.js`

**core/config.js**:

```js
class Config {
  constructor() {
    if (Config.instance) {
      return Config.instance;
    }
    this.settings = new Map();
    Config.instance = this;
  }

  set(key, value) {
    this.settings.set(key, value);
  }

  get(key) {
    return this.settings.get(key);
  }
}

export const config = new Config();
```

**Penjelasan**: Config memastikan hanya satu instance konfigurasi di seluruh aplikasi.

---

### 3. Facade Pattern untuk HTTP requests

- **Kenapa**: menyederhanakan API fetch dan error handling lintas aplikasi.
- **Dimana**: `core/http.js`

**core/http.js**:

```js
class Http {
  async get(url) {
    try {
      const response = await fetch(url);
      if (!response.ok) throw new Error(`HTTP ${response.status}`);
      return await response.json();
    } catch (error) {
      console.error("GET failed:", error);
      throw error;
    }
  }

  async post(url, data) {
    try {
      const response = await fetch(url, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(data),
      });
      if (!response.ok) throw new Error(`HTTP ${response.status}`);
      return await response.json();
    } catch (error) {
      console.error("POST failed:", error);
      throw error;
    }
  }
}

export const http = new Http();
```

**Penjelasan**: Http facade menyembunyikan kompleksitas fetch API dan error handling.

---

### 4. Decorator Pattern untuk retry & logging

- **Kenapa**: menambah fitur retry dan logging ke HTTP tanpa ubah kode asli.
- **Dimana**: `ui/decorators.js`

**ui/decorators.js**:

```js
export function withRetry(fn, maxRetries = 3) {
  return async function (...args) {
    let lastError;
    for (let i = 0; i < maxRetries; i++) {
      try {
        return await fn(...args);
      } catch (error) {
        lastError = error;
        console.log(`Retry ${i + 1}/${maxRetries}`);
      }
    }
    throw lastError;
  };
}

export function withLogging(fn, label) {
  return async function (...args) {
    console.log(`[${label}] Start`);
    const result = await fn(...args);
    console.log(`[${label}] Success`);
    return result;
  };
}
```

**Penjelasan**: Decorator membungkus fungsi HTTP untuk menambah retry dan logging.

---

### 5. Factory Pattern untuk adapter data

- **Kenapa**: abstraksi pembuatan adapter (mock/real) berdasarkan environment.
- **Dimana**: `data/adapterFactory.js`

**data/adapterFactory.js**:

```js
import { config } from "../core/config.js";

class MockAdapter {
  async getProducts() {
    return [
      { id: 1, name: "Laptop", price: 10000000, category: "Electronics" },
      { id: 2, name: "Mouse", price: 150000, category: "Electronics" },
      { id: 3, name: "Desk", price: 2000000, category: "Furniture" },
    ];
  }
}

class RealAdapter {
  constructor(http) {
    this.http = http;
  }

  async getProducts() {
    const baseUrl = config.get("apiBaseUrl");
    return this.http.get(`${baseUrl}/products`);
  }
}

export function createAdapter(type, http) {
  if (type === "mock") return new MockAdapter();
  if (type === "real") return new RealAdapter(http);
  throw new Error(`Unknown adapter type: ${type}`);
}
```

**Penjelasan**: Factory memilih adapter berdasarkan environment (dev=mock, prod=real).

---

### 6. Command Pattern untuk favorite undo/redo

- **Kenapa**: encapsulasi aksi favorite dan mendukung undo/redo.
- **Dimana**: `core/commandManager.js`

**core/commandManager.js**:

```js
class Command {
  execute() {}
  undo() {}
}

class AddFavoriteCommand extends Command {
  constructor(productId, favorites) {
    super();
    this.productId = productId;
    this.favorites = favorites;
  }

  execute() {
    this.favorites.add(this.productId);
  }

  undo() {
    this.favorites.delete(this.productId);
  }
}

export class CommandManager {
  constructor() {
    this.history = [];
    this.current = -1;
  }

  execute(command) {
    this.history = this.history.slice(0, this.current + 1);
    command.execute();
    this.history.push(command);
    this.current++;
  }

  undo() {
    if (this.current >= 0) {
      this.history[this.current].undo();
      this.current--;
    }
  }

  redo() {
    if (this.current < this.history.length - 1) {
      this.current++;
      this.history[this.current].execute();
    }
  }
}

export { AddFavoriteCommand };
```

**Penjelasan**: Command memisahkan aksi dari eksekusi, memudahkan undo/redo.

---

### 7. Observer/Pub-Sub untuk komunikasi antar modul

- **Kenapa**: decoupling antar view dan service, perubahan state memicu update UI reaktif.
- **Dimana**: `eventBus` digunakan di semua modul untuk publish/subscribe event

**data/productService.js**:

```js
import { eventBus } from "../core/eventBus.js";
import { withRetry, withLogging } from "../ui/decorators.js";

export class ProductService {
  constructor(adapter) {
    this.adapter = adapter;
    this.products = [];
    this.favorites = new Set();
  }

  async loadProducts() {
    const decorated = withLogging(
      withRetry(this.adapter.getProducts.bind(this.adapter)),
      "ProductService"
    );
    this.products = await decorated();
    eventBus.publish("products:loaded", this.products);
  }

  addFavorite(productId) {
    this.favorites.add(productId);
    eventBus.publish("favorites:updated", Array.from(this.favorites));
  }

  removeFavorite(productId) {
    this.favorites.delete(productId);
    eventBus.publish("favorites:updated", Array.from(this.favorites));
  }

  getFilteredProducts(category, keyword) {
    let filtered = this.products;
    if (category) {
      filtered = filtered.filter((p) => p.category === category);
    }
    if (keyword) {
      filtered = filtered.filter((p) =>
        p.name.toLowerCase().includes(keyword.toLowerCase())
      );
    }
    eventBus.publish("products:filtered", filtered);
    return filtered;
  }
}
```

**Penjelasan**: Service publish event saat data berubah, view subscribe untuk update UI.

---

### 8. Flyweight Pattern untuk event delegation

- **Kenapa**: hemat memori dengan satu event handler untuk banyak item list.
- **Dimana**: `ui/productList.js`

**ui/productList.js**:

```js
import { eventBus } from "../core/eventBus.js";

export class ProductList {
  constructor(containerEl) {
    this.containerEl = containerEl;
    this.setupEventDelegation();
    this.subscribe();
  }

  setupEventDelegation() {
    // Flyweight: satu handler untuk semua product items
    this.containerEl.addEventListener("click", (e) => {
      // Handle click pada product card
      const card = e.target.closest(".product-card");
      if (card) {
        const productId = parseInt(card.dataset.id);
        eventBus.publish("product:selected", productId);
      }

      // Handle click pada favorite button
      if (e.target.matches(".btn-favorite")) {
        const productId = parseInt(e.target.dataset.id);
        eventBus.publish("product:favorite", productId);
      }
    });
  }

  subscribe() {
    eventBus.subscribe("products:loaded", (products) => {
      this.render(products);
    });

    eventBus.subscribe("products:filtered", (products) => {
      this.render(products);
    });
  }

  render(products) {
    this.containerEl.innerHTML = products
      .map(
        (p) => `
      <div class="product-card" data-id="${p.id}">
        <h3>${p.name}</h3>
        <p>Rp ${p.price.toLocaleString()}</p>
        <button class="btn-favorite" data-id="${p.id}">❤️</button>
      </div>
    `
      )
      .join("");
  }
}
```

**Penjelasan**: Event delegation (Flyweight) menggunakan satu handler untuk semua product, extrinsic state (productId) diambil dari dataset.

---

### 9. Mediator Pattern untuk koordinasi filter

- **Kenapa**: memusatkan logika koordinasi antara filter bar dan product list.
- **Dimana**: `ui/filterBar.js`

**ui/filterBar.js**:

```js
import { eventBus } from "../core/eventBus.js";

export class FilterBar {
  constructor(filterEl, service) {
    this.filterEl = filterEl;
    this.service = service;
    this.setupListeners();
  }

  setupListeners() {
    const categorySelect = this.filterEl.querySelector("#category");
    const searchInput = this.filterEl.querySelector("#search");

    categorySelect.addEventListener("change", () => {
      this.applyFilters();
    });

    searchInput.addEventListener("input", () => {
      this.applyFilters();
    });
  }

  applyFilters() {
    const category = this.filterEl.querySelector("#category").value;
    const keyword = this.filterEl.querySelector("#search").value;

    // Mediator koordinasi: filter service lalu publish hasil
    this.service.getFilteredProducts(category, keyword);
  }
}
```

**Penjelasan**: FilterBar sebagai mediator koordinasi antara user input dan service, publish hasil via event bus.

---

## Bootstrap aplikasi (app.js)

**src/app.js**:

```js
import { config } from "./core/config.js";
import { eventBus } from "./core/eventBus.js";
import { http } from "./core/http.js";
import { CommandManager, AddFavoriteCommand } from "./core/commandManager.js";
import { createAdapter } from "./data/adapterFactory.js";
import { ProductService } from "./data/productService.js";
import { ProductList } from "./ui/productList.js";
import { FilterBar } from "./ui/filterBar.js";

// Setup config (Singleton)
config.set("apiBaseUrl", "https://api.example.com");
config.set("adapterType", "mock"); // 'mock' atau 'real'

// Setup adapter (Factory)
const adapterType = config.get("adapterType");
const adapter = createAdapter(adapterType, http);

// Setup service
const productService = new ProductService(adapter);

// Setup command manager (Command Pattern)
const commandManager = new CommandManager();

// Setup UI
const productList = new ProductList(document.querySelector("#product-list"));
const filterBar = new FilterBar(
  document.querySelector("#filter-bar"),
  productService
);

// Setup favorite dengan Command Pattern
eventBus.subscribe("product:favorite", (productId) => {
  const command = new AddFavoriteCommand(productId, productService.favorites);
  commandManager.execute(command);
  productService.addFavorite(productId);
});

// Setup undo/redo
document.querySelector("#btn-undo").addEventListener("click", () => {
  commandManager.undo();
  eventBus.publish("favorites:updated", Array.from(productService.favorites));
});

document.querySelector("#btn-redo").addEventListener("click", () => {
  commandManager.redo();
  eventBus.publish("favorites:updated", Array.from(productService.favorites));
});

// Load initial data
productService.loadProducts();
```

**Penjelasan**: Bootstrap aplikasi wiring semua pattern bersama, menunjukkan bagaimana setiap pattern berperan dalam arsitektur keseluruhan.

---

## Recap: Pattern yang digunakan & alasan

| Pattern          | Dimana                     | Mengapa                                                             |
| ---------------- | -------------------------- | ------------------------------------------------------------------- |
| ES6 Modules      | Semua file                 | Modularitas, enkapsulasi, dependency management eksplisit           |
| Singleton        | `config.js`, `eventBus.js` | Satu titik akses global untuk konfigurasi dan event coordination    |
| Facade           | `http.js`                  | Menyederhanakan fetch API dan error handling                        |
| Decorator        | `decorators.js`            | Menambah retry dan logging tanpa ubah kode asli                     |
| Factory          | `adapterFactory.js`        | Abstraksi pembuatan adapter (mock/real) berdasarkan environment     |
| Command          | `commandManager.js`        | Encapsulasi aksi favorite, mendukung undo/redo                      |
| Observer/Pub-Sub | `eventBus.js`              | Decoupling antar modul, komunikasi reaktif via events               |
| Flyweight        | `productList.js`           | Event delegation untuk hemat memori, satu handler untuk banyak item |
| Mediator         | `filterBar.js`             | Koordinasi terpusat antara filter UI dan service                    |

---

## Manfaat kombinasi pattern

- **Maintainability**: setiap pattern memisahkan concern spesifik, memudahkan debugging dan update.
- **Scalability**: mudah menambah fitur baru (e.g., sort, pagination) tanpa ubah kode existing.
- **Testability**: decoupling via Pub/Sub dan Factory memudahkan unit testing dengan mock.
- **Performance**: Flyweight dan lazy initialization mengoptimasi memori dan rendering.

---

## Latihan pengembangan

Untuk memperdalam pemahaman, coba kembangkan fitur tambahan:

- **Sort products**: tambahkan Command untuk sort by price/name dengan undo support
- **Pagination**: implementasi Flyweight untuk render halaman besar tanpa boros memori
- **Cart system**: gunakan Observer untuk sync cart count di header saat item ditambah/dihapus
- **Local storage persistence**: gunakan Decorator untuk auto-save favorites ke localStorage

---

## Kesimpulan

Proyek Catalog App menunjukkan bagaimana design patterns bukan hanya teori, melainkan tools praktis yang meningkatkan kualitas arsitektur aplikasi secara signifikan. Dengan memahami kapan dan mengapa setiap pattern digunakan, developer dapat membuat keputusan desain yang lebih baik dan membangun aplikasi yang maintainable, scalable, dan performant.

Selamat! Anda telah menyelesaikan 8 sesi JavaScript Design Patterns dan siap menerapkan pengetahuan ini di proyek nyata. Terus eksplorasi, eksperimen, dan jangan ragu untuk mengadaptasi pattern sesuai kebutuhan spesifik proyek Anda.
