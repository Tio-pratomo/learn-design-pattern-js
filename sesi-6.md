# Observer, Pub-Sub, dan Mediator Pattern

Baik, Sesi 6 membahas **Observer Pattern**, **Publish-Subscribe Pattern**, dan **Mediator Pattern** untuk koordinasi komunikasi antar komponen secara loosely coupled, lengkap dengan perbandingan, implementasi, dan kapan menggunakan masing-masing pola.

## Ringkasan sesi

- Observer Pattern mendefinisikan hubungan one-to-many antara subject dan observers, di mana observers otomatis dinotifikasi saat subject berubah.
- Publish-Subscribe Pattern adalah variasi Observer yang menggunakan event channel terpusat antara publisher dan subscriber, menghilangkan dependensi langsung antar keduanya.
- Mediator Pattern menyediakan pusat koordinasi untuk mengelola interaksi kompleks antara banyak komponen, mengurangi coupling dengan memusatkan logika komunikasi.

## Observer Pattern

- Observer Pattern memungkinkan objek (subject) memberi tahu objek lain (observers) tentang perubahan state tanpa perlu tahu detail tentang observers tersebut.
- Subject mengelola daftar observers dan memberi notifikasi saat terjadi perubahan; observers mendaftar untuk menerima update dan bereaksi sesuai kebutuhan.
- Kapan dipakai: ketika perubahan di satu objek memerlukan update otomatis di banyak objek lain, seperti data binding, reactive UI, atau event-driven systems.

**Contoh Observer Pattern dengan ES6:**

```js
class Subject {
  constructor() {
    this.observers = [];
  }

  // Tambah observer
  subscribe(observer) {
    this.observers.push(observer);
  }

  // Hapus observer
  unsubscribe(observer) {
    this.observers = this.observers.filter((obs) => obs !== observer);
  }

  // Notifikasi semua observer
  notify(data) {
    this.observers.forEach((observer) => observer.update(data));
  }
}

class Observer {
  constructor(name) {
    this.name = name;
  }

  update(data) {
    console.log(`${this.name} received:`, data);
  }
}

// Penggunaan
const subject = new Subject();

const obs1 = new Observer("Observer 1");
const obs2 = new Observer("Observer 2");

subject.subscribe(obs1);
subject.subscribe(obs2);

subject.notify({ message: "Hello, Observers!" });
// Output:
// Observer 1 received: { message: 'Hello, Observers!' }
// Observer 2 received: { message: 'Hello, Observers!' }

subject.unsubscribe(obs1);
subject.notify({ message: "Only Observer 2 gets this" });
// Output:
// Observer 2 received: { message: 'Only Observer 2 gets this' }
```

**Penjelasan kode:**

- `Subject` menyimpan daftar observers dan menyediakan method `subscribe`, `unsubscribe`, dan `notify`.
- `Observer` mendefinisikan method `update` yang akan dipanggil oleh subject saat ada perubahan.
- Saat `subject.notify(data)` dipanggil, semua observers yang terdaftar akan menerima data dan menjalankan `update`.

## Publish-Subscribe Pattern (Pub/Sub)

- Publish-Subscribe adalah variasi Observer yang menggunakan event channel (topic) sebagai perantara antara publisher dan subscriber.
- Publisher tidak tahu siapa subscribernya, dan subscriber tidak tahu siapa publishernya; mereka hanya berkomunikasi melalui topic/event name.
- Kapan dipakai: untuk decoupling yang lebih tinggi, event-driven architecture, atau sistem di mana banyak komponen perlu bereaksi terhadap event tanpa saling mengenal.

**Contoh Publish-Subscribe dengan ES6:**

```js
class EventBus {
  constructor() {
    this.events = new Map();
  }

  // Subscribe ke event
  subscribe(event, callback) {
    if (!this.events.has(event)) {
      this.events.set(event, new Set());
    }
    this.events.get(event).add(callback);

    // Return unsubscribe function
    return () => {
      this.events.get(event).delete(callback);
    };
  }

  // Publish event
  publish(event, data) {
    const callbacks = this.events.get(event);
    if (callbacks) {
      callbacks.forEach((callback) => callback(data));
    }
  }

  // Clear event atau semua events
  clear(event) {
    if (event) {
      this.events.delete(event);
    } else {
      this.events.clear();
    }
  }
}

// Penggunaan
const bus = new EventBus();

// Module 1: subscribe ke event
const unsub1 = bus.subscribe("user:login", (user) => {
  console.log("Module 1: User logged in:", user.name);
});

// Module 2: subscribe ke event yang sama
bus.subscribe("user:login", (user) => {
  console.log("Module 2: Update UI for:", user.name);
});

// Publish event dari module lain
bus.publish("user:login", { name: "Ayu", role: "admin" });
// Output:
// Module 1: User logged in: Ayu
// Module 2: Update UI for: Ayu

// Unsubscribe module 1
unsub1();

bus.publish("user:login", { name: "Bimo" });
// Output:
// Module 2: Update UI for: Bimo
```

**Penjelasan kode:**

- `EventBus` adalah event channel yang mengelola semua topic dan callback.
- `subscribe` mendaftarkan callback untuk topic tertentu dan mengembalikan fungsi unsubscribe.
- `publish` mengirim data ke semua subscriber yang terdaftar untuk topic tersebut.
- Publisher dan subscriber tidak tahu satu sama lain, hanya berkomunikasi via event name.

## Perbedaan Observer vs Publish-Subscribe

| Aspek         | Observer                                            | Publish-Subscribe                                                            |
| ------------- | --------------------------------------------------- | ---------------------------------------------------------------------------- |
| Coupling      | Subject tahu observers-nya secara langsung          | Publisher dan subscriber tidak saling kenal, berkomunikasi via event channel |
| Komunikasi    | Direct: subject memanggil method update di observer | Indirect: melalui event bus/broker dengan topic name                         |
| Fleksibilitas | Kurang fleksibel, subject dan observer saling tahu  | Lebih fleksibel, mudah menambah/menghapus subscriber tanpa ubah publisher    |
| Use case      | Data binding sederhana, reactive state management   | Event-driven architecture, microservices, decoupled modules                  |

## Mediator Pattern

- Mediator Pattern menyediakan objek terpusat yang mengoordinasikan interaksi antara banyak objek, mengurangi coupling dengan memusatkan logika komunikasi.
- Alih-alih objek berkomunikasi langsung (many-to-many), mereka berkomunikasi melalui mediator (many-to-one).
- Kapan dipakai: ketika banyak objek berinteraksi dengan cara yang kompleks, dan ingin memusatkan logika koordinasi agar mudah di-maintain.

**Contoh Mediator Pattern dengan ES6:**

```js
class ChatMediator {
  constructor() {
    this.users = new Set();
  }

  register(user) {
    this.users.add(user);
    user.mediator = this;
  }

  send(message, from, to) {
    if (to) {
      // Private message ke user tertentu
      to.receive(message, from);
    } else {
      // Broadcast ke semua user kecuali sender
      this.users.forEach((user) => {
        if (user !== from) {
          user.receive(message, from);
        }
      });
    }
  }
}

class User {
  constructor(name) {
    this.name = name;
    this.mediator = null;
  }

  send(message, to) {
    console.log(`${this.name} sends: ${message}`);
    this.mediator.send(message, this, to);
  }

  receive(message, from) {
    console.log(`${this.name} received from ${from.name}: ${message}`);
  }
}

// Penggunaan
const mediator = new ChatMediator();

const ayu = new User("Ayu");
const bimo = new User("Bimo");
const citra = new User("Citra");

mediator.register(ayu);
mediator.register(bimo);
mediator.register(citra);

// Broadcast message
ayu.send("Hello everyone!");
// Output:
// Ayu sends: Hello everyone!
// Bimo received from Ayu: Hello everyone!
// Citra received from Ayu: Hello everyone!

// Private message
bimo.send("Hi Ayu!", ayu);
// Output:
// Bimo sends: Hi Ayu!
// Ayu received from Bimo: Hi Ayu!
```

**Penjelasan kode:**

- `ChatMediator` mengelola daftar users dan mengkoordinasikan pengiriman pesan.
- `User` tidak berkomunikasi langsung dengan user lain, melainkan melalui mediator.
- Method `send` di mediator menentukan apakah pesan dikirim ke satu user (private) atau broadcast ke semua.
- Ini mengurangi coupling karena user tidak perlu referensi langsung ke user lain.

## Contoh praktis: Notification System

- Contoh ini menunjukkan kombinasi Pub/Sub untuk event-driven notification dan Mediator untuk koordinasi antar modul UI.

```js
// Event Bus untuk Pub/Sub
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

// Notification Mediator
class NotificationMediator {
  constructor(eventBus) {
    this.eventBus = eventBus;
    this.toastService = null;
    this.soundService = null;
    this.badgeService = null;

    // Subscribe ke event notification
    this.eventBus.subscribe("notification:new", (data) => {
      this.handleNotification(data);
    });
  }

  register(service, type) {
    if (type === "toast") this.toastService = service;
    if (type === "sound") this.soundService = service;
    if (type === "badge") this.badgeService = service;
  }

  handleNotification(data) {
    // Koordinasi: tampilkan toast
    if (this.toastService) {
      this.toastService.show(data.message);
    }

    // Play sound jika urgent
    if (data.urgent && this.soundService) {
      this.soundService.play("alert.mp3");
    }

    // Update badge count
    if (this.badgeService) {
      this.badgeService.increment();
    }
  }
}

// Services
class ToastService {
  show(message) {
    console.log(`[Toast] ${message}`);
  }
}

class SoundService {
  play(file) {
    console.log(`[Sound] Playing ${file}`);
  }
}

class BadgeService {
  constructor() {
    this.count = 0;
  }

  increment() {
    this.count++;
    console.log(`[Badge] Count: ${this.count}`);
  }
}

// Setup
const bus = new EventBus();
const mediator = new NotificationMediator(bus);

mediator.register(new ToastService(), "toast");
mediator.register(new SoundService(), "sound");
mediator.register(new BadgeService(), "badge");

// Trigger notification dari modul lain
bus.publish("notification:new", {
  message: "New message from Bimo",
  urgent: true,
});
// Output:
// [Toast] New message from Bimo
// [Sound] Playing alert.mp3
// [Badge] Count: 1
```

**Penjelasan kode:**

- `EventBus` digunakan untuk Pub/Sub, memungkinkan modul lain publish event tanpa tahu siapa yang handle.
- `NotificationMediator` mengkoordinasikan reaksi dari berbagai service (toast, sound, badge) terhadap notification event.
- Service tidak tahu satu sama lain; mediator yang memutuskan service mana dipanggil berdasarkan data notification.

## Kapan pakai Observer

- Data binding sederhana antara model dan view, di mana view perlu update saat model berubah.
- State management lokal dengan beberapa listener yang perlu bereaksi terhadap perubahan state.
- Hubungan langsung antara subject dan observer dapat diterima (tidak butuh decoupling penuh).

## Kapan pakai Publish-Subscribe

- Event-driven architecture di mana banyak modul bereaksi terhadap event tanpa saling kenal.
- Butuh decoupling tinggi antara publisher dan subscriber untuk fleksibilitas dan maintainability.
- Sistem dengan banyak event type dan subscriber yang dinamis (bisa ditambah/dihapus tanpa ubah kode publisher).

## Kapan pakai Mediator

- Banyak objek berinteraksi dengan cara yang kompleks, dan ingin memusatkan logika koordinasi di satu tempat.
- Mengurangi coupling many-to-many menjadi many-to-one untuk maintainability yang lebih baik.
- Butuh kontrol terpusat atas alur komunikasi antara komponen, seperti chat room, form wizard, atau orchestration layer.

## Kelebihan pola-pola ini

- **Decoupling**: mengurangi dependensi langsung antara komponen, membuat kode lebih modular dan mudah di-maintain.
- **Fleksibilitas**: mudah menambah/menghapus observer/subscriber/participant tanpa ubah kode komponen lain.
- **Reusability**: komponen dapat digunakan ulang di konteks berbeda karena tidak tightly coupled.

## Kekurangan pola-pola ini

- **Hidden dependencies**: terutama di Pub/Sub, sulit melacak siapa yang subscribe ke event apa, membuat debugging lebih sulit.
- **Single point of failure**: di Mediator, jika mediator crash, seluruh komunikasi terganggu.
- **Performance overhead**: notifikasi melalui event channel atau mediator bisa lebih lambat dibanding direct call.
- **Complexity**: untuk sistem kecil, overhead pattern ini bisa lebih besar dari manfaatnya.

## Checklist keputusan

- Butuh data binding sederhana dengan beberapa listener? Gunakan Observer Pattern.
- Butuh event-driven architecture dengan decoupling tinggi? Gunakan Publish-Subscribe Pattern.
- Butuh koordinasi terpusat untuk interaksi kompleks antar banyak komponen? Gunakan Mediator Pattern.
- Sistem kecil dengan sedikit interaksi? Mungkin tidak perlu pattern ini, cukup direct call.

Pada sesi berikutnya, materi berlanjut ke **Factory, Facade, dan Command Pattern** untuk abstraksi pembuatan objek, penyederhanaan antarmuka kompleks, dan pemisahan invoker dari receiver dalam eksekusi perintah.
