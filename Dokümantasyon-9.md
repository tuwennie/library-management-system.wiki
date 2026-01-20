---

## Level 9: Dockerizasyon (Containerization)

Proje, "Her yerde çalıştır (Write Once, Run Anywhere)" prensibine uygun olarak Dockerize edilmiştir.

### Yapılan İşlemler

#### 1. Dockerfile
`eclipse-temurin:17-jdk-jammy` taban imajı kullanılarak uygulama paketlendi.

#### 2. Bağlantı Ayarları
Konteynerin, host makinedeki (bilgisayarımızdaki) MySQL veritabanına erişebilmesi için `host.docker.internal` adresi kullanıldı.

### Çalıştırma Komutu
```bash
docker build -t library-app .
docker run -p 8080:8080 -e SPRING_DATASOURCE_URL="jdbc:mysql://host.docker.internal:3306/library_db?useSSL=false&serverTimezone=UTC&allowPublicKeyRetrieval=true" library-app