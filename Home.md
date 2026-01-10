# Library Management System (Backend)

Bu proje, Spring Boot ile geliştirilmiş, RESTful mimariye uygun ve katmanlı yapı (Layered Architecture) kullanan bir Kütüphane Yönetim Sistemi backend projesidir.

Proje, yazılım geliştirme öğrenim sürecim kapsamında adım adım geliştirilmektedir.

---

## 1) Temel Mimari ve CRUD İşlemleri

Projenin ilk aşamasında temel veritabanı bağlantısı, API uçlarının yazılması ve veri bütünlüğünü koruyan silme (Soft Delete) işlemleri tamamlanmıştır.

### Kullanılan Teknolojiler
* **Java 17**
* **Spring Boot 3.x**
* **Spring Data JPA** (Veritabanı işlemleri için)
* **H2 Database** (In-Memory veritabanı - Geliştirme ortamı için)
* **Lombok** (Boilerplate kod temizliği için)
* **Maven** (Bağımlılık yönetimi)

### Mimari Yapı
Proje **Controller -> Service -> Repository -> Database** akışını takip eden katmanlı mimariye sahiptir.

1.  **Entity:** Veritabanı tablo tasarımı (`Book` sınıfı).
2.  **Repository:** Veritabanı erişim katmanı (`JpaRepository`).
3.  **Service:** İş mantığı kuralları (Örn: Soft delete mantığı).
4.  **Controller:** Dış dünyaya açılan REST API uçları.

---

### database Veritabanı Tasarımı (Book Entity)

`books` tablosu aşağıdaki sütunlara sahiptir:

| Alan Adı | Tip | Açıklama |
| :--- | :--- | :--- |
| `id` | Long | Otomatik artan birincil anahtar (Primary Key). |
| `title` | String | Kitap adı (Boş olamaz). |
| `author` | String | Yazar adı (Boş olamaz). |
| `isbn` | String | Uluslararası Standart Kitap Numarası (**Unique/Benzersiz**). |
| `isActive` | Boolean | **Soft Delete** için kullanılır. Silinen kitaplar `false` olur. |

---

### API Dokümantasyonu

Aşağıdaki uçlar (endpoints) geliştirilmiş ve test edilmiştir.

#### 1. Kitap Ekleme (POST)
Yeni bir kitap kaydeder.
* **URL:** `/api/books`
* **Örnek JSON Body:**
    ```json
    {
      "title": "Suç ve Ceza",
      "author": "Dostoyevski",
      "isbn": "123456789"
    }
    ```

#### 2. Kitapları Listeleme (GET)
Sadece silinmemiş (`isActive: true`) olan kitapları getirir.
* **URL:** `/api/books`

#### 3. Yazara Göre Arama (GET)
Belirli bir yazarın kitaplarını filtreler.
* **URL:** `/api/books/search?author=Dostoyevski`

#### 4. Kitap Güncelleme (PUT)
Var olan bir kitabın bilgilerini değiştirir.
* **URL:** `/api/books/{id}` (Örn: `/api/books/1`)
* **Örnek JSON Body:**
    ```json
    {
      "title": "Karamazov Kardeşler",
      "author": "Dostoyevski",
      "isbn": "123456789"
    }
    ```

#### 5. Kitap Silme - Soft Delete (DELETE)
Kitabı veritabanından tamamen silmez, sadece `isActive` alanını `false` yapar. Böylece veri kaybı önlenir.
* **URL:** `/api/books/{id}` (Örn: `/api/books/1`)

---

### Notlar
* **Soft Delete:** Listeleme metodu (`findAll`) override edilerek sadece aktif kitapların gelmesi sağlanmıştır.
* **Exception Handling:** Hatalı JSON formatı veya veri tipleri için temel kontroller mevcuttur.