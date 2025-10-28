# Factory, Facade, dan Command Pattern

Baik, Sesi 7 membahas **Factory Pattern**, **Facade Pattern**, dan **Command Pattern** untuk abstraksi pembuatan objek, penyederhanaan antarmuka kompleks, dan pemisahan invoker dari receiver dalam eksekusi perintah. Penjelasan mencakup konsep, implementasi dengan ES6, cara pakai, serta kapan sebaiknya dipakai dan kapan dihindari.

### Ringkasan sesi

- Factory Pattern mengabstraksi logika pembuatan objek di satu tempat, memudahkan instansiasi objek dengan variasi tipe atau konfigurasi tanpa perlu tahu detail konstruktor.
- Facade Pattern menyediakan antarmuka sederhana untuk subsistem kompleks, menyembunyikan detail implementasi agar penggunaan lebih mudah dan kurang rentan error.
- Command Pattern memisahkan invoker dari receiver dengan mengenkapsulasi aksi sebagai objek, memungkinkan antrian, undo/redo, dan logging perintah.

---

### Factory Pattern

- Factory Pattern adalah pola creational yang menyediakan antarmuka generik untuk membuat objek, di mana kita bisa menentukan tipe objek yang ingin dibuat tanpa perlu memanggil konstruktor secara langsung.
- Factory mengabstraksi logika pembuatan objek dan detail konfigurasi, sehingga kode klien lebih sederhana dan mudah di-maintain.
- Kapan dipakai: ketika setup objek kompleks atau ada banyak variasi objek dengan konfigurasi berbeda; ketika ingin decoupling antara klien dan objek konkret yang dibuat.

Contoh Factory Pattern dengan ES6:

```js
// Base class untuk produk
class Vehicle {
  constructor(options = {}) {
    this.doors = options.doors || 4;
    this.state = options.state || "brand new";
    this.color = options.color || "silver";
  }
}

// Subclass: Car
class Car extends Vehicle {
  constructor(options = {}) {
    super(options);
    this.type = "car";
  }
}

// Subclass: Truck
class Truck extends Vehicle {
  constructor(options = {}) {
    super(options);
    this.type = "truck";
    this.wheelSize = options.wheelSize || "large";
  }
}

// Factory class
class VehicleFactory {
  createVehicle(type, options = {}) {
    switch (type) {
      case "car":
        return new Car(options);
      case "truck":
        return new Truck(options);
      default:
        throw new Error(`Unknown vehicle type: ${type}`);
    }
  }
}

// Penggunaan
const factory = new VehicleFactory();

const myCar = factory.createVehicle("car", {
  color: "blue",
  doors: 2,
});

const myTruck = factory.createVehicle("truck", {
  color: "red",
  wheelSize: "medium",
  state: "used",
});

console.log(myCar); // Car { doors: 2, state: 'brand new', color: 'blue', type: 'car' }
console.log(myTruck); // Truck { doors: 4, state: 'used', color: 'red', type: 'truck', wheelSize: 'medium' }
```

Penjelasan kode:

- `Vehicle` adalah base class dengan properti umum (doors, state, color).
- `Car` dan `Truck` adalah subclass yang extend Vehicle dengan properti tambahan.
- `VehicleFactory` memiliki method `createVehicle` yang menentukan class mana yang diinstansiasi berdasarkan parameter `type`.
- Klien tidak perlu tahu detail konstruktor `Car` atau `Truck`, cukup panggil factory dengan tipe yang diinginkan.

#### Kapan dipakai Factory

- Setup objek melibatkan kompleksitas tinggi dengan banyak konfigurasi atau dependensi.
- Perlu membuat instance objek berbeda berdasarkan kondisi runtime (environment, user input, dll).
- Ingin decoupling kode klien dari detail implementasi class konkret agar mudah diganti tanpa ubah klien.

#### Kapan TIDAK dipakai Factory

- Objek sederhana tanpa variasi atau konfigurasi kompleks; lebih baik langsung gunakan `new ClassName()`.
- Overhead abstraksi factory lebih besar dari manfaatnya untuk kasus kecil.

---

### Facade Pattern

- Facade Pattern adalah pola structural yang menyediakan antarmuka sederhana dan unified untuk sekumpulan antarmuka di subsistem kompleks.
- Facade menyembunyikan kompleksitas subsistem dan menawarkan API yang lebih mudah digunakan oleh klien.
- Kapan dipakai: ketika subsistem memiliki banyak class/API yang rumit dan ingin memberikan antarmuka sederhana; ketika ingin decoupling klien dari detail implementasi.

Contoh Facade Pattern dengan ES6:

```js
// Subsistem kompleks: berbagai service internal
class UserService {
  getUser(id) {
    console.log(`Fetching user ${id} from database...`);
    return { id, name: "Ayu", role: "admin" };
  }
}

class AuthService {
  authenticate(user) {
    console.log(`Authenticating ${user.name}...`);
    return true;
  }
}

class LogService {
  log(message) {
    console.log(`[LOG] ${message}`);
  }
}

// Facade: antarmuka sederhana untuk login flow
class AuthFacade {
  constructor() {
    this.userService = new UserService();
    this.authService = new AuthService();
    this.logService = new LogService();
  }

  login(userId) {
    this.logService.log(`Login attempt for user ${userId}`);

    const user = this.userService.getUser(userId);
    const isAuthenticated = this.authService.authenticate(user);

    if (isAuthenticated) {
      this.logService.log(`User ${user.name} logged in successfully`);
      return user;
    } else {
      this.logService.log(`Login failed for user ${userId}`);
      return null;
    }
  }
}

// Penggunaan: klien hanya perlu panggil method sederhana
const auth = new AuthFacade();
const user = auth.login(123);

console.log(user);
// Output:
// [LOG] Login attempt for user 123
// Fetching user 123 from database...
// Authenticating Ayu...
// [LOG] User Ayu logged in successfully
// { id: 123, name: 'Ayu', role: 'admin' }
```

Penjelasan kode:

- `UserService`, `AuthService`, `LogService` adalah subsistem kompleks dengan API berbeda.
- `AuthFacade` menyediakan method `login` yang sederhana, menyembunyikan detail koordinasi antar service.
- Klien hanya perlu panggil `auth.login(userId)` tanpa perlu tahu detail internal tentang service mana yang dipanggil dan bagaimana urutannya.

#### Contoh praktis: HTTP Facade

```js
// Facade untuk fetch API
class HttpFacade {
  async get(url) {
    try {
      const response = await fetch(url);
      if (!response.ok) throw new Error(`HTTP Error: ${response.status}`);
      return await response.json();
    } catch (error) {
      console.error("GET request failed:", error);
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
      if (!response.ok) throw new Error(`HTTP Error: ${response.status}`);
      return await response.json();
    } catch (error) {
      console.error("POST request failed:", error);
      throw error;
    }
  }
}

// Penggunaan
const http = new HttpFacade();

http
  .get("https://api.example.com/users")
  .then((users) => console.log(users))
  .catch((err) => console.error(err));

http
  .post("https://api.example.com/users", { name: "Bimo", role: "editor" })
  .then((user) => console.log("Created:", user))
  .catch((err) => console.error(err));
```

Penjelasan:

- `HttpFacade` menyembunyikan detail `fetch`, error handling, dan parsing JSON.
- Klien mendapat API sederhana (`get`, `post`) tanpa perlu handle detail HTTP setiap kali.

#### Kapan dipakai Facade

- Subsistem memiliki banyak class atau API yang rumit dan ingin antarmuka yang lebih sederhana.
- Ingin mengurangi dependensi klien terhadap detail implementasi subsistem.
- Butuh lapisan abstraksi untuk kompatibilitas lintas browser/environment (seperti contoh jQuery).

---

### Command Pattern

- Command Pattern adalah pola behavioral yang mengenkapsulasi request atau aksi sebagai objek, memisahkan invoker (yang memicu) dari receiver (yang eksekusi).
- Pattern ini memungkinkan antrian perintah, undo/redo, logging, dan decoupling antara pengirim dan penerima aksi.
- Kapan dipakai: ketika perlu antrian perintah, undo/redo functionality, logging aksi, atau decoupling invoker dari receiver.

Contoh Command Pattern dengan ES6:

```js
// Receiver: objek yang melakukan aksi sebenarnya
class TextEditor {
  constructor() {
    this.text = "";
  }

  write(text) {
    this.text += text;
  }

  delete(length) {
    this.text = this.text.slice(0, -length);
  }

  getText() {
    return this.text;
  }
}

// Command base class
class Command {
  execute() {
    throw new Error("execute() must be implemented");
  }

  undo() {
    throw new Error("undo() must be implemented");
  }
}

// Concrete command: Write
class WriteCommand extends Command {
  constructor(editor, text) {
    super();
    this.editor = editor;
    this.text = text;
  }

  execute() {
    this.editor.write(this.text);
  }

  undo() {
    this.editor.delete(this.text.length);
  }
}

// Concrete command: Delete
class DeleteCommand extends Command {
  constructor(editor, length) {
    super();
    this.editor = editor;
    this.length = length;
    this.deletedText = "";
  }

  execute() {
    const text = this.editor.getText();
    this.deletedText = text.slice(-this.length);
    this.editor.delete(this.length);
  }

  undo() {
    this.editor.write(this.deletedText);
  }
}

// Invoker: mengelola eksekusi dan history command
class CommandManager {
  constructor() {
    this.history = [];
    this.current = -1;
  }

  execute(command) {
    // Hapus command setelah current jika ada redo yang belum di-execute
    this.history = this.history.slice(0, this.current + 1);

    command.execute();
    this.history.push(command);
    this.current++;
  }

  undo() {
    if (this.current >= 0) {
      const command = this.history[this.current];
      command.undo();
      this.current--;
    }
  }

  redo() {
    if (this.current < this.history.length - 1) {
      this.current++;
      const command = this.history[this.current];
      command.execute();
    }
  }
}

// Penggunaan
const editor = new TextEditor();
const manager = new CommandManager();

// Execute commands
manager.execute(new WriteCommand(editor, "Hello "));
manager.execute(new WriteCommand(editor, "World!"));
console.log(editor.getText()); // "Hello World!"

manager.execute(new DeleteCommand(editor, 6));
console.log(editor.getText()); // "Hello "

// Undo
manager.undo();
console.log(editor.getText()); // "Hello World!"

manager.undo();
console.log(editor.getText()); // "Hello "

// Redo
manager.redo();
console.log(editor.getText()); // "Hello World!"
```

Penjelasan kode:

- `TextEditor` adalah receiver yang melakukan aksi write dan delete.
- `Command` adalah base class dengan method `execute` dan `undo` yang harus diimplementasikan subclass.
- `WriteCommand` dan `DeleteCommand` adalah concrete command yang mengenkapsulasi aksi dan cara undo-nya.
- `CommandManager` adalah invoker yang mengelola eksekusi command dan history untuk undo/redo.

#### Kapan dipakai Command

- Butuh undo/redo functionality dalam aplikasi (text editor, drawing app, form).
- Perlu antrian perintah yang dieksekusi secara asynchronous atau batch.
- Ingin logging atau auditing semua aksi yang dilakukan user.
- Butuh decoupling antara yang memicu aksi (button, menu) dan yang mengeksekusi aksi (business logic).

#### Contoh praktis: Button dengan Command

```js
class Button {
  constructor(label) {
    this.label = label;
    this.command = null;
  }

  setCommand(command) {
    this.command = command;
  }

  click() {
    if (this.command) {
      this.command.execute();
    }
  }
}

// Commands
class SaveCommand extends Command {
  execute() {
    console.log("Saving document...");
  }
  undo() {
    console.log("Undo save (restore previous version)");
  }
}

class PrintCommand extends Command {
  execute() {
    console.log("Printing document...");
  }
  undo() {
    console.log("Cannot undo print");
  }
}

// Penggunaan
const saveButton = new Button("Save");
const printButton = new Button("Print");

saveButton.setCommand(new SaveCommand());
printButton.setCommand(new PrintCommand());

saveButton.click(); // "Saving document..."
printButton.click(); // "Printing document..."
```

Penjelasan:

- Button tidak perlu tahu apa yang dilakukan command, hanya perlu panggil `execute()`.
- Command bisa diganti-ganti tanpa ubah kode Button.

---

### Perbandingan cepat

| Pattern | Tujuan                                                               | Kapan dipakai                                                           |
| ------- | -------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| Factory | Abstraksi pembuatan objek; decoupling klien dari konstruktor konkret | Setup objek kompleks, banyak variasi tipe/konfigurasi, ingin decoupling |
| Facade  | Antarmuka sederhana untuk subsistem kompleks; hiding complexity      | Subsistem rumit, ingin API sederhana, decoupling klien dari detail      |
| Command | Enkapsulasi aksi sebagai objek; undo/redo, antrian, logging          | Undo/redo, antrian perintah, logging, decoupling invoker-receiver       |

---

### Checklist keputusan

- Butuh abstraksi pembuatan objek dengan banyak variasi? Gunakan Factory Pattern.
- Subsistem terlalu kompleks dan ingin antarmuka sederhana? Gunakan Facade Pattern.
- Butuh undo/redo, antrian perintah, atau logging aksi? Gunakan Command Pattern.
- Objek sederhana tanpa kompleksitas? Tidak perlu pattern ini, cukup direct instantiation.

Pada sesi berikutnya, materi berlanjut ke **Mixin, Decorator, dan Flyweight Pattern** untuk komposisi perilaku, extensibility dinamis, dan optimisasi memori/DOM melalui berbagi state intrinsik.
