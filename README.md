Appointment and Patient Registration System (Health Center)
Bu proje, bir sağlık merkezi veya diş kliniği için uçtan uca tasarlanmış, veri bütünlüğü ve verimlilik odaklı bir veritabanı yönetim sistemidir. Proje kapsamında kavramsal tasarımdan (ERD) ileri seviye veritabanı programlama aşamalarına kadar tüm süreçler uygulanmıştır.

🚀 Proje Özellikleri

Kapsamlı Veri Yönetimi: Hasta kayıtları, doktor uzmanlıkları, randevu takvimleri ve ödeme geçmişinin sistematik takibi.



Gelişmiş Veritabanı Mantığı: * Veri Bütünlüğü: Randevu çakışmalarını önleyen kısıtlamalar ve tetikleyiciler (Triggers).




Performans: Karmaşık raporlar için Stored Procedure ve View kullanımı.




Güvenli İşlemler: Veri tutarlılığını garanti altına alan ACID uyumlu Transaction yapıları.


🏗️ Veritabanı Mimarisi
Sistem, 3. Normal Form (3NF) standartlarına uygun olarak tasarlanmış 6 ana tablodan oluşmaktadır:



Patients: Kişisel bilgiler ve iletişim detayları.


Doctors: Uzmanlık alanları ve departman bilgileri.


Departments: Klinik birimleri.


Appointments: Randevu tarih, saat ve durum takibi.


Medical Records: Teşhis, reçete ve doktor notları.


Payments: Ödeme miktarları ve yöntemleri.

🛠️ Öne Çıkan SQL Uygulamaları
1. Stored Procedures (Saklı Yordamlar)

GetDoctorMonthlyStats: Belirli bir doktorun aylık randevu sayısını ve toplam gelirini raporlar.


GetAppointmentsByDateRange: İki tarih arasındaki tüm randevu trafiğini listeler.

2. Triggers (Tetikleyiciler)

Geriye Dönük Randevu Engeli: Geçmiş bir tarihe randevu oluşturulmasını engeller.



Ödeme Kontrolü: Negatif tutarlı hatalı ödeme girişlerini bloke eder.


3. Views (Görünümler)

View_Detailed_Appointments: Hasta, doktor ve departman bilgilerini birleştiren kapsamlı bir tablo sunar.



View_Department_Finance: Departman bazlı finansal performans analizi yapar.


4. Transactions (İşlemler)

Eş Zamanlı Kayıt: Yeni bir hasta kaydı oluşturulurken aynı anda ilk randevusunun da hatasız bir şekilde atanmasını sağlar.


Güvenli İptal: Bir randevu iptal edildiğinde ilişkili ödemenin iadesini tek bir atomik işlemle gerçekleştirir.
