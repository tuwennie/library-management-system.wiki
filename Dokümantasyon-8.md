---

## Sayfalama ve Sıralama (Pagination & Sorting)

Bu aşamada, API'nin büyük veri setlerini yönetebilmesi için **Spring Data JPA**'nın sayfalama yetenekleri entegre edildi.

### Yapılan Geliştirmeler

#### 1. Service Katmanı
`BookService` sınıfındaki `getAllBooks` metodu, tüm listeyi dönmek yerine `Pageable` nesnesi alıp `Page<Book>` dönecek şekilde güncellendi.

#### 2. Controller Katmanı
`/api/books` ucuna (endpoint) şu parametreler eklendi:
* `page`: Hangi sayfanın istenildiği (Varsayılan: 0).
* `size`: Sayfa başına kaç kayıt gösterileceği (Varsayılan: 10).
* `sortBy`: Sıralamanın hangi alana göre yapılacağı (Varsayılan: id).

### Test Sonuçları
Swagger üzerinden yapılan testte:
`GET /api/books?page=0&size=5&sortBy=title` isteği atıldığında, sadece ilk 5 kitabın isme göre sıralı geldiği ve `totalElements`, `totalPages` gibi meta verilerin döndüğü doğrulandı.