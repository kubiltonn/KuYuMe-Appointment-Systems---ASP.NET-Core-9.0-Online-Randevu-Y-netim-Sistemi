-- KuYuMe Appointment Systems
KuYuMe Appointment Systems, bireylerin ve kurumların çevrim içi ortamda güvenli, hızlı ve esnek bir şekilde randevu almasını sağlayan modern bir web tabanlı uygulamadır.
Proje, kullanıcı deneyimini artırmayı, hizmet süreçlerini dijitalleştirerek zaman ve kaynak kullanımını optimize etmeyi hedefler.

-- Özellikler
- ASP.NET Core 9.0 (MVC + Web API)
- Entity Framework Core (Code First + Migration)
- ASP.NET Core Identity ile kimlik doğrulama
- Rol tabanlı erişim kontrolü (Admin, Çalışan, Müşteri)
- In-Memory Cache
- E-posta bildirim sistemi (MailKit)
- Docker konteyner desteği
- GitHub Actions ile otomatik derleme (CI)

-- Kullanıcı Rollerine Göre İşlevler
Müşteri: Hizmet seçme, çalışan filtreleme, randevu oluşturma/görüntüleme/iptal etme.

Çalışan: Kendisine atanmış randevuları yönetme.

Yönetici: Kullanıcı, çalışan ve hizmet yönetimi, istatistik takibi.

-- Güvenlik
ASP.NET Core Identity altyapısı

XSS’e karşı input validasyonu ve encoding

SQL Injection’a karşı parametreli sorgular

⚙️ Teknolojiler
ASP.NET Core 9.0, C#

Entity Framework Core

SQL Server

In-Memory Cache

Docker

GitHub Actions

Bu proje eğitim amaçlıdır ve açık kaynak lisansı ile paylaşılmıştır.
