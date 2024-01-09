Dalam C++, fungsi digunakan untuk mengorganisir kode ke dalam blok-blok yang dapat dipanggil berulang-ulang. Berikut adalah beberapa jenis fungsi yang dapat didefinisikan dalam C++:

1. **Fungsi Void**: Fungsi yang tidak mengembalikan nilai.
   ```cpp
   void printMessage() {
       cout << "Hello, World!" << endl;
   }
   ```
2. **Fungsi dengan Return Value**: Fungsi yang mengembalikan nilai tertentu.
   ```cpp
   int add(int a, int b) {
       return a + b;
   }
   ```

3. **Fungsi Overloaded**: Fungsi dengan nama yang sama tetapi dengan parameter yang berbeda.
   ```cpp
   int multiply(int a, int b) {
       return a * b;
   }

   double multiply(double a, double b) {
       return a * b;
   }
   ```

4. **Fungsi Rekursif**: Fungsi yang memanggil dirinya sendiri.
   ```cpp
   int factorial(int n) {
       if (n <= 1)
           return 1;
       else
           return n * factorial(n - 1);
   }
   ```

5. **Fungsi Inline**: Fungsi kecil yang diekspansi oleh kompiler pada saat pemanggilan, mengurangi overhead pemanggilan fungsi.
   ```cpp
   inline int square(int x) {
       return x * x;
   }
   ```

6. **Fungsi Lambda**: Fungsi anonim yang dapat didefinisikan secara langsung tanpa nama.
   ```cpp
   auto add = [](int a, int b) { return a + b; };
   ```

7. **Fungsi dengan Default Parameter**: Fungsi yang memiliki nilai default untuk beberapa atau semua parameter.
   ```cpp
   void display(char c = '*', int n = 1) {
       for (int i = 0; i < n; i++) {
           cout << c;
       }
       cout << endl;
   }
   ```

8. **Fungsi dengan Parameter Variadic**: Fungsi yang dapat menerima jumlah argumen yang berbeda.
   ```cpp
   void printValues(int count, ...) {
       va_list args;
       va_start(args, count);
       for (int i = 0; i < count; ++i) {
           cout << va_arg(args, int) << " ";
       }
       va_end(args);
   }
   ```

9. **Fungsi Static**: Fungsi yang bersifat lokal pada file sumber di mana ia didefinisikan dan tidak dapat diakses dari file sumber lain menggunakan kualifikasi `static`.
   ```cpp
   static void internalFunction() {
       // ...
   }
   ```

10. **Fungsi Templat**: Fungsi yang dapat bekerja dengan berbagai tipe data, serupa dengan kelas templat.
  ```cpp
   template <typename T>
   T getMax(T a, T b) {
       return (a > b) ? a : b;
   }
   ```

11. **Fungsi `constexpr`**: Fungsi yang dievaluasi pada saat kompilasi dan digunakan untuk komputasi konstan.
   ```cpp
   constexpr int square(int x) {
       return x * x;
   }
   ```


12. **Fungsi `noexcept`**: Fungsi yang menjamin bahwa ia tidak akan melempar pengecualian selama eksekusi.
   ```cpp
   void myFunction() noexcept {
       // ...
   }
   ```

13. **Fungsi `inline` pada Implementasi**: Dalam banyak kasus, fungsi `inline` dapat didefinisikan secara eksplisit di luar deklarasi kelas, memungkinkan definisi lebih fleksibel.
   ```cpp
   class MyClass {
   public:
       inline void display();
   };

   void MyClass::display() {
       // implementasi
   }
   ```

14. **Fungsi `virtual`**: Dikombinasikan dengan polimorfisme untuk memungkinkan fungsi yang berbeda dalam kelas turunan.
   ```cpp
   class Base {
   public:
       virtual void myFunction() {
           cout << "Base function." << endl;
       }
   };

   class Derived : public Base {
   public:
       void myFunction() override {
           cout << "Derived function." << endl;
       }
   };
   ```

15. **Fungsi `explicit` pada Konstruktor**: Meskipun ini adalah konstruktor, konsepnya mirip dengan fungsi dalam konteks bahwa ia memiliki parameter dan dapat memiliki kualifikasi `explicit`.
   ```cpp
   class MyClass {
   public:
       explicit MyClass(int x) {
           // ...
       }
   };
   ```
16. **Fungsi `delete` dan `default` pada Konstruktor**: Memberikan kontrol tambahan atas fungsi khusus seperti konstruktor dan destruktor.
   ```cpp
   class MyClass {
   public:
       MyClass() = default;   // menghasilkan konstruktor default
       MyClass(const MyClass&) = delete;  // mencegah copy constructor
   };
   ```

17. **Fungsi `decltype`**: Mengembalikan tipe dari ekspresi atau variabel.
   ```cpp
   decltype(42) myFunction() {
       return 42;
   }
   ```

18. **Fungsi `decltype(auto)`**: Menggunakan `decltype` untuk menentukan tipe kembalian fungsi.
   ```cpp
   auto myFunction() -> decltype(auto) {
       return 42;
   }
   ```

19. **Fungsi Friend**: Memberi akses ke fungsi private atau protected dalam sebuah kelas kepada kelas atau fungsi lain.
   ```cpp
   class MyClass {
   private:
       int value;
   public:
       friend void setValue(MyClass& obj, int val);
   };

   void setValue(MyClass& obj, int val) {
       obj.value = val;
   }
   ```

20. **Fungsi `constexpr` pada Konstruktor**: Menggunakan `constexpr` pada konstruktor untuk memastikan objek dapat dibuat sebagai konstanta ekspresi.
   ```cpp
   class Circle {
   public:
       constexpr Circle(double r) : radius(r) {}
       double area() const { return 3.14159 * radius * radius; }
   private:
       double radius;
   };

   constexpr Circle smallCircle(2.0);
   ```

21. **Fungsi `extern "C"`**: Menggunakan fungsi C dalam konteks C++ dengan menyatakan spesifikasi eksternal C.
   ```cpp
   extern "C" {
       void cFunction(int value);
   }
   ```

22. **Fungsi `throw()` atau `noexcept`**: Mendefinisikan spesifikasi untuk pengecualian yang mungkin dihasilkan oleh fungsi.
   ```cpp
   void myFunction() throw() {
       // ...
   }

   void myOtherFunction() noexcept {
       // ...
   }
   ```
23. **Fungsi `mutable` pada Variabel Anggota**: Mengizinkan variabel anggota sebuah objek yang bersifat `const` untuk tetap dapat diubah.
   ```cpp
   class MyClass {
   private:
       mutable int value;
   public:
       void setValue(int val) const {
           value = val;
       }
   };
   ```

24. **Fungsi `typename`**: Digunakan dalam beberapa konteks template untuk menunjukkan bahwa suatu nama merupakan tipe.
   ```cpp
   template <typename T>
   void printTypeName(T value) {
       typename T::iterator it; // menganggap T memiliki tipe iterator
       // ...
   }
   ```

25. **Fungsi `decltype` dalam Template**: Menggunakan `decltype` dalam konteks template untuk mendapatkan tipe variabel atau ekspresi.
   ```cpp
   template <typename T, typename U>
   auto add(T a, U b) -> decltype(a + b) {
       return a + b;
   }
   ```

26. **Fungsi `virtual` dengan Override dan Final**: Menambahkan kata kunci `override` dan `final` untuk memberi tahu kompilator tentang penggunaan kelas dan fungsi virtual.
   ```cpp
   class Base {
   public:
       virtual void myFunction() {
           // ...
       }
   };

   class Derived : public Base {
   public:
       void myFunction() override final {
           // ...
       }
   };
   ```

27. **Fungsi `thread`**: Menginisialisasi thread baru untuk menjalankan fungsi secara paralel.
   ```cpp
   #include <thread>

   void myThreadFunction() {
       // ...
   }

   int main() {
       std::thread t1(myThreadFunction);
       t1.join();
       return 0;
   }
   ```

28. **Fungsi `static_assert`**: Memastikan bahwa sebuah ekspresi konstan diperiksa pada saat kompilasi.
   ```cpp
   static_assert(sizeof(int) == 4, "int harus berukuran 4 byte");
   ```

29. **Fungsi `constexpr` pada Fungsi Anggota**: Menggunakan `constexpr` untuk mendeklarasikan fungsi anggota sebagai konstanta ekspresi.
   ```cpp
   class MyClass {
   public:
       constexpr int getValue() const {
           return 42;
       }
   };
   ```

30. **Fungsi `std::function`**: Menggunakan objek fungsi yang dapat menyimpan dan mengambil fungsi atau lambda yang berbeda tipe.
   ```cpp
   #include <functional>

   void executeFunction(const std::function<void()>& func) {
       func();
   }
   ```