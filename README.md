# Modul 7 - Inheritance dan Overriding Python

Repository ini berisi contoh dan latihan dari Modul Praktikum 7 untuk materi **Inheritance (pewarisan)** dan **Overriding (penimpaan metode)** dalam pemrograman berorientasi objek menggunakan Python.

Dokumen ini disusun untuk pemula. Anda tidak perlu memahami semua istilah sekaligus: mulailah dari contoh sederhana, jalankan file satu per satu, lalu ubah sedikit kodenya untuk melihat pengaruhnya.

## Materi yang dipelajari

- Konsep class dan objek.
- Inheritance atau pewarisan class.
- Single inheritance dan pewarisan bertingkat.
- Menggunakan `super()` untuk memanggil method dari class induk.
- Overriding atau membuat ulang method class induk di class anak.
- Perbedaan inheritance dan overriding.
- Studi kasus penggunaan inheritance dan overriding.
- Keterbatasan method overloading di Python.

## Struktur Project

| File | Materi |
|---|---|
| `KonsepInheritance.py` | Contoh paling dasar inheritance |
| `SingleInheritance.py` | Pewarisan satu tingkat |
| `SubclassdariSuperclass.py` | Membuat subclass dari superclass |
| `PewarisanBertingkat.py` | Pewarisan dari class induk ke class turunannya |
| `MetodeSuper().py` | Menggunakan `super()` |
| `KonsepOverriding.py` | Contoh dasar overriding |
| `OverridingMetode.py` | Membuat dan memanggil method overriding |
| `StudiKasusOverriding.py` | Contoh penerapan overriding |
| `OverloadingTidakDidukungPython.py` | Penjelasan bahwa Python tidak mendukung overloading dengan cara Java/C++ |
| `LatihanInheritance.py` | Latihan inheritance |
| `LatihanOverriding.py` | Latihan overriding |
| `TugasInheritance.py` | Tugas inheritance produk, buku, dan laptop |
| `TugasBankAccountOverriding.py` | Tugas overriding suku bunga rekening bank |
| `TokoOnlineInheritance.py` | Studi kasus inheritance pada toko online |

## Cara Menjalankan

### 1. Pastikan Python sudah terpasang

Buka terminal atau Command Prompt, lalu jalankan:

```bash
python --version
```

Jika muncul versi Python, Python sudah terpasang.

### 2. Masuk ke folder project

```bash
cd Modul7_Ferdi
```

Atau buka folder project ini di VS Code, lalu buka terminal dan pastikan terminal berada pada folder yang sama.

### 3. Jalankan file contoh

Contoh:

```bash
python KonsepInheritance.py
```

Untuk file yang namanya mengandung tanda kurung, tetap dapat dijalankan dengan cara yang sama:

```bash
python "MetodeSuper().py"
```

## 1. Apa itu Class dan Object?

**Class** dapat dibayangkan sebagai cetakan atau blueprint. **Object** adalah hasil nyata dari cetakan tersebut.

```python
class Hewan:
    def makan(self):
        print("Hewan sedang makan")

kucing = Hewan()  # kucing adalah object
kucing.makan()
```

Class `Hewan` adalah cetakannya, sedangkan `kucing` adalah object yang dibuat dari class tersebut.

## 2. Apa itu Inheritance?

**Inheritance** atau pewarisan memungkinkan sebuah class baru mengambil atribut dan method dari class lain.

- **Superclass/parent/base class**: class induk.
- **Subclass/child/derived class**: class anak.

Contoh:

```python
class Animal:
    def speak(self):
        print("Animal is speaking")

class Dog(Animal):
    pass

dog = Dog()
dog.speak()
```

Pada contoh tersebut:

- `Animal` adalah class induk.
- `Dog` adalah class anak.
- `Dog(Animal)` berarti class `Dog` mewarisi `Animal`.
- Karena `Dog` tidak memiliki method `speak()` sendiri, Python mencari method tersebut pada class induknya.

Jalankan [KonsepInheritance.py](KonsepInheritance.py) untuk melihat hasilnya.

## 3. Subclass dapat memiliki method sendiri

Class anak boleh memiliki method tambahan yang tidak dimiliki class induk.

```python
class Animal:
    def move(self):
        print("Animal is moving")

class Bird(Animal):
    def fly(self):
        print("Bird is flying")

bird = Bird()
bird.move()
bird.fly()
```

Object `bird` dapat memakai method milik:

- class induk (`move`)
- class anaknya sendiri (`fly`)

Contoh pewarisan bertingkat dapat dilihat di [PewarisanBertingkat.py](PewarisanBertingkat.py).

## 4. Menggunakan `super()`

`super()` digunakan untuk memanggil constructor atau method milik class induk dari class anak.

Contoh:

```python
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def display(self):
        print(f"Name: {self.name}, Age: {self.age}")

class Employee(Person):
    def __init__(self, name, age, employee_id):
        super().__init__(name, age)
        self.employee_id = employee_id

    def display(self):
        super().display()
        print(f"Employee ID: {self.employee_id}")
```

Perhatikan bahwa method di dalam class perlu parameter `self` sebagai referensi ke object yang sedang dibuat atau dipanggil:

```python
def __init__(self, name, age, employee_id):
```

Contoh lengkap yang dapat dijalankan ada di [MetodeSuper().py](MetodeSuper().py).

## 5. Apa itu Overriding?

**Overriding** terjadi ketika class anak membuat method dengan nama yang sama seperti method class induknya.

Method milik class anak akan digunakan ketika dipanggil melalui object class anak.

```python
class Animal:
    def sound(self):
        print("Hewan mengeluarkan suara")

class Dog(Animal):
    def sound(self):
        print("Anjing menggonggong")

dog = Dog()
dog.sound()
```

Outputnya adalah:

```text
Anjing menggonggong
```

Walaupun class `Dog` mewarisi `Animal`, method `sound()` milik `Dog` menggantikan perilaku method induknya.

Jalankan [KonsepOverriding.py](KonsepOverriding.py) untuk melihat contoh ini.

## 6. Perbedaan Inheritance dan Overriding

| Inheritance | Overriding |
|---|---|
| Class anak memakai atau menerima fitur class induk | Class anak membuat ulang method yang sudah ada pada class induk |
| Tidak wajib membuat method dengan nama yang sama | Nama method harus sama dengan method induk yang ditimpa |
| Menambah atau memakai kembali perilaku induk | Mengubah perilaku khusus untuk class anak |

Inheritance menjawab pertanyaan “apa yang dapat diwarisi?”, sedangkan overriding menjawab “bagaimana perilaku method dapat disesuaikan di class anak?”.

## 7. Studi Kasus Suku Bunga Bank

Di [TugasBankAccountOverriding.py](TugasBankAccountOverriding.py), class induk `BankAccount` memiliki suku bunga 2%, sedangkan class anak dapat memiliki suku bunga berbeda:

- `SavingsAccount`: 3%
- `FixedDepositAccount`: 5%

Setiap class anak melakukan overriding terhadap method `get_interest_rate()`. Dengan begitu, fungsi `calculate_interest()` dapat menerima berbagai tipe akun dan memilih suku bunga sesuai object yang diberikan.

Ini adalah contoh penting **polymorphism**: satu fungsi dapat bekerja dengan banyak tipe object dan perilakunya dapat berbeda.

## 8. Studi Kasus Inheritance pada Produk

Di [TugasInheritance.py](TugasInheritance.py), class `Product` menjadi class induk.

Class `Book` dan `Laptop` mewarisi `Product`, kemudian menambahkan informasi khusus:

- `Book`: penulis
- `Laptop`: merek dan spesifikasi

Kedua class anak juga melakukan overriding terhadap `display_info()`:

1. Memanggil informasi dari class induk menggunakan `super().display_info()`.
2. Menambahkan informasi khusus milik class anak.

Ini memperlihatkan penggunaan inheritance dan overriding secara bersamaan.

## 9. Metode Overloading di Python

**Overloading** adalah membuat beberapa method dengan nama yang sama tetapi parameter berbeda. Python secara bawaan tidak mendukung cara tersebut seperti Java atau C++.

Contoh di Python:

```python
class Example:
    def add(self, a, b):
        return a + b

    def add(self, a, b, c):
        return a + b + c
```

Method `add` yang kedua akan menimpa atau menggantikan method `add` yang pertama. Karena itu, pemanggilan `obj.add(2, 3)` dapat menimbulkan `TypeError`.

Alternatif Python yang lazim digunakan adalah parameter default atau `*args`:

```python
class Example:
    def add_fleksibel(self, a, b, c=0):
        return a + b + c

print(Example().add_fleksibel(2, 3))
print(Example().add_fleksibel(2, 3, 4))
```

Materinya ada di [OverloadingTidakDidukungPython.py](OverloadingTidakDidukungPython.py).

## Urutan Belajar yang Disarankan

1. [KonsepInheritance.py](KonsepInheritance.py)
2. [SingleInheritance.py](SingleInheritance.py)
3. [SubclassdariSuperclass.py](SubclassdariSuperclass.py)
4. [PewarisanBertingkat.py](PewarisanBertingkat.py)
5. [MetodeSuper().py](MetodeSuper().py)
6. [KonsepOverriding.py](KonsepOverriding.py)
7. [OverridingMetode.py](OverridingMetode.py)
8. [StudiKasusOverriding.py](StudiKasusOverriding.py)
9. [LatihanInheritance.py](LatihanInheritance.py) dan [LatihanOverriding.py](LatihanOverriding.py)
10. Kerjakan [TugasInheritance.py](TugasInheritance.py) dan [TugasBankAccountOverriding.py](TugasBankAccountOverriding.py)

## Tips untuk Pemula

- Jalankan satu file dan baca outputnya.
- Cocokkan baris kode dengan istilah pada README ini.
- Tambahkan `print()` sementara untuk melihat nilai variabel.
- Ubah sedikit satu bagian, jalankan kembali, lalu amati perbedaannya.
- Jika terjadi error, perhatikan baris error dan baca pesan paling akhir terlebih dahulu.
- Jika nama class, method, atau variabel salah ketik, Python tidak dapat menemukannya.

## Catatan

Beberapa nama file menggunakan karakter tanda kurung, misalnya `MetodeSuper().py`. Nama file tersebut sah dijalankan di terminal, tetapi untuk project nyata biasanya nama file lebih aman jika ditulis tanpa karakter khusus.
