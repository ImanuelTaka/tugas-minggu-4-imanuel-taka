# Proyek Pengujian API REST

Proyek ini adalah contoh proyek pengujian API REST menggunakan Java, Maven, dan TestNG. Proyek ini bertujuan untuk menunjukkan bagaimana melakukan pengujian API secara otomatis untuk layanan web RESTful.

## Deskripsi

Proyek ini berisi kumpulan pengujian otomatis untuk [Fake Store API](https://fakestoreapi.com/). Pengujian ini mencakup fungsionalitas-fungsionalitas penting seperti otentikasi pengguna dan operasi CRUD (Create, Read, Update, Delete) pada produk.

## Fitur

-   **Pengujian Otentikasi**: Memverifikasi proses login pengguna dan validasi token.
-   **Pengujian Produk**: Melakukan pengujian CRUD pada endpoint produk.
-   **Data-Driven Testing**: Menggunakan TestNG DataProvider untuk memasok data pengujian dari sumber eksternal (dalam hal ini, data JSON).
-   **Pelaporan**: Menghasilkan laporan pengujian terperinci menggunakan Maven Surefire.

## Prasyarat

-   Java Development Kit (JDK) 21 atau lebih tinggi
-   Apache Maven

## Dependensi

-   [TestNG](https://testng.org/): Framework pengujian.
-   [REST Assured](https://rest-assured.io/): Library untuk pengujian API REST di Java.
-   [Jackson](https://github.com/FasterXML/jackson): Library untuk memproses JSON.
-   [SLF4J](https://www.slf4j.org/): Logging facade untuk Java.

## Struktur Proyek

```
rest-api-test/
├── pom.xml
└── src/
    ├── main/
    │   └── java/
    └── test/
        ├── java/
        │   └── com/
        │       └── juaracoding/
        │           └── resttest/
        │               ├── api/
        │               │   ├── LoginAPITest.java
        │               │   └── ProductAPITest.java
        │               └── provider/
        │                   └── UserProvider.java
        └── resources/
            └── testng.xml
```

-   `src/main/java`: Berisi kode utama aplikasi (jika ada).
-   `src/test/java`: Berisi kelas-kelas pengujian.
    -   `api/LoginAPITest.java`: Berisi pengujian untuk otentikasi pengguna.
    -   `api/ProductAPITest.java`: Berisi pengujian untuk operasi CRUD produk.
    -   `provider/UserProvider.java`: Menyediakan data pengujian (username dan password) untuk `LoginAPITest`.
-   `src/test/resources`: Berisi file konfigurasi untuk pengujian.
    -   `testng.xml`: File suite TestNG yang mendefinisikan pengujian mana yang akan dijalankan.
-   `pom.xml`: Berisi konfigurasi proyek Maven dan dependensi.

## Menjalankan Pengujian

1.  **Clone repositori ini:**
    ```bash
    git clone <URL_REPOSITORI>
    cd rest-api-test
    ```

2.  **Jalankan pengujian menggunakan Maven:**
    Buka terminal atau command prompt di direktori root proyek dan jalankan perintah berikut:
    ```bash
    mvn clean test
    ```
    Perintah ini akan mengompilasi proyek, menjalankan pengujian yang ditentukan dalam `testng.xml`, dan menghasilkan laporan.

## Melihat Hasil Pengujian

Setelah pengujian selesai, laporan akan tersedia di direktori `target/surefire-reports`.

-   **`emailable-report.html`**: Laporan ringkas dalam format email.
-   **`index.html`**: Laporan HTML interaktif yang lebih detail.
-   **`TEST-*.xml`**: File XML yang berisi hasil pengujian dalam format JUnit.

Buka `index.html` di browser Anda untuk melihat laporan hasil pengujian yang lengkap.

## Detail Pengujian

### LoginAPITest

Pengujian ini memverifikasi endpoint `/auth/login`.

-   **`loginTest`**:
    -   Menggunakan `DataProvider` dari `UserProvider` untuk mendapatkan beberapa set kredensial pengguna (username dan password).
    -   Mengirim permintaan POST ke `/auth/login` dengan setiap set kredensial.
    -   Memverifikasi bahwa status respons adalah `201 Created`.
    -   Memverifikasi bahwa respons body berisi token otentikasi dalam format JWT (JSON Web Token).

### ProductAPITest

Pengujian ini memverifikasi endpoint `/products` dan diatur untuk berjalan dalam urutan tertentu menggunakan `priority`.

-   **`findAllTest` (Priority 1)**:
    -   Mengirim permintaan GET ke `/products` untuk mengambil semua produk.
    -   Memverifikasi bahwa status respons adalah `200 OK`.
    -   Memverifikasi bahwa respons body adalah array JSON yang tidak kosong.
    -   Memvalidasi tipe data dari setiap field dalam objek produk (id, title, price, dll.).

-   **`createTest` (Priority 2)**:
    -   Mengirim permintaan POST ke `/products` untuk membuat produk baru.
    -   Memverifikasi bahwa status respons adalah `201 Created`.
    -   Memverifikasi bahwa respons body berisi detail produk yang baru dibuat, termasuk ID yang dihasilkan oleh server.

-   **`findDetailProductTest` (Priority 3)**:
    -   Mengirim permintaan GET ke `/products/{id}` untuk mengambil detail produk tertentu.
    -   Memverifikasi bahwa status respons adalah `200 OK`.
    -   Memverifikasi bahwa detail produk yang diterima sesuai dengan yang diharapkan.

-   **`updateTest` (Priority 4)**:
    -   Mengirim permintaan PUT ke `/products/{id}` untuk memperbarui produk yang ada.
    -   Memverifikasi bahwa status respons adalah `200 OK`.
    -   Memverifikasi bahwa respons body berisi detail produk yang telah diperbarui.

-   **`deleteTest` (Priority 5)**:
    -   Mengirim permintaan DELETE ke `/products/{id}` untuk menghapus produk.
    -   Memverifikasi bahwa status respons adalah `200 OK`.

## Kustomisasi

-   **Menambah Pengguna untuk Pengujian Login**: Anda dapat menambah atau mengubah data pengguna di `UserProvider.java` dalam variabel `JSON_DATA`.
-   **Mengubah Suite Pengujian**: Anda dapat mengedit `src/test/resources/testng.xml` untuk mengubah kelas pengujian atau metode yang akan dijalankan.
-   **Mengubah Base URI**: Base URI untuk API diatur di setiap kelas pengujian dalam metode yang dianotasi dengan `@BeforeTest`. Anda dapat mengubahnya jika API berjalan di host atau port yang berbeda.