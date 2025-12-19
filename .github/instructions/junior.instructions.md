
# JuniorLedger Projesi — Gereksinimler, Çözüm Yöntemleri ve Geliştirme Planı

## 1. Proje Özeti
JuniorLedger, çocuklara alışkanlık kazandırmayı hedefleyen, ebeveyn kontrollü bir mobil uygulamadır. Uygulama iki tip kullanıcıya (ebeveyn ve çocuk) sahiptir. Ebeveynler görevler tanımlar, çocuklar bu görevleri tamamlayarak elmas kazanır ve biriktirdikleri elmaslarla uygulama içi marketten alışveriş yapabilirler. Tüm süreçler güvenli, anlık ve rol tabanlı olarak yönetilir.

## 2. Sorunlar ve Çözüm Yöntemleri
- **Kimlik Doğrulama ve Güvenlik:**
	- JWT tabanlı kimlik doğrulama, Google/Apple ile giriş desteği.
	- 2 faktörlü doğrulama opsiyonu.
- **Rol ve Yetki Yönetimi:**
	- Kullanıcı rolleri: ebeveyn ve çocuk. Rol bazlı erişim ve işlem kısıtlamaları.
- **Görev Yönetimi:**
	- Ebeveyn görev tanımlar, elmas değeri atar. Görevler anlık olarak çocuğa iletilir.
	- Çocuk görev tamamlayınca görsel/not ekler, ebeveyn onaylarsa elmas kazanılır.
- **Cihazlar Arası Anlık İletişim:**
	- Görev ve onay süreçleri için anlık bildirim (push notification, websocket veya benzeri).
- **Market ve Elmas İşlemleri:**
	- Market içeriğini ebeveyn yönetir. Çocuk biriktirdiği elmaslarla alışveriş yapar.
	- Tüm elmas işlemleri transactional ve doğrulanabilir olmalı.
- **Erişim Kontrolü:**
	- Çocuk uygulama erişimi ebeveyn onayıyla açılır/kapanır.
- **Süreli Görevler:**
	- Backend tarafında görev süresi takibi ve zamanlayıcılar.
- **AI Entegrasyonu:**
	- Çocuğun görev tamamlama verilerine göre ebeveyne rapor ve öneri sunan AI servis entegrasyonu.
- **Bulut ve Depolama:**
	- Uygulama bulutta barındırılır (AWS, Azure, Google Cloud). Medya ve veri depolama için bulut servisleri kullanılır.

## 3. Backend Geliştirme Kanban Planı
### TODO
- Proje temel yapılandırması (Spring Boot, PostgreSQL, temel bağımlılıklar)
- Kullanıcı ve rol modeli (ebeveyn/çocuk) oluşturulması
- JWT tabanlı kimlik doğrulama ve 3. parti login (Google/Apple) altyapısı
- Ebeveyn/çocuk kayıt ve giriş API’ları
- Görev modeli ve görev CRUD API’ları
- Elmas işlemleri ve transactional yapı
- Market modeli ve market CRUD API’ları
- Erişim kontrol API’ları (ebeveyn onayı ile çocuk erişimi)
- Bildirim/iletişim altyapısı (push notification/websocket)
- Süreli görevler için zamanlayıcı servisler
- AI servis entegrasyonu için altyapı
- Testler ve hata yönetimi

### IN PROGRESS
- Gereksinim analizi ve mimari tasarım

### DONE
- —

## 4. Gereksinim Netliği ve Açık Noktalar
- Gereksinimler büyük ölçüde net. Aşağıdaki noktalar ileride detaylandırılabilir:
	- Bildirim altyapısı için tercih (push notification mı, websocket mi?)
	- AI servis entegrasyonu için kullanılacak platform/servis
	- Market ürünlerinde görsel veya ek bilgi gereksinimi
	- Elmas işlemlerinde üst limit, işlem geçmişi gereksinimi
	- Medya depolama için tercih edilen bulut servisi

Sorularınız veya eklemek istediğiniz detaylar varsa belirtiniz. Plan ve özet bu dosyada güncellenmiştir.