# 🚀 C# EĞİTİM KAMPI PROJELERİ (Detaylı — Proje 1 → 10)

Bu repo, Murat Yücedağ eğitmenliğinde tamamladığım ilk 10 C# projesini içerir. Aşağıda her proje için amaç, uygulama detayları, öğrenilen teknik konular ve bir-iki pratik ipucu yer almaktadır.

## Proje 1 — Merhaba Dünya!
- Amaç: Konsol uygulaması yapısını ve temel çıktı komutlarını öğrenmek.  
- Uygulama: `Console.WriteLine` ve `Console.Write` ile metinler yazdırıldı; `Main` metodu ile program akışı gözlendi.  
- Öğrenilenler: Proje/derleme akışı, derleyici hataları (syntax), çalışma zamanı akışı ve temel namespace kullanımı (`using System`).  
- İleri adım: `Console.ReadLine` ile kullanıcı girdisi alıp basit string işleme ekleyin.

## Proje 2 — Değişkenler
- Amaç: Temel veri tiplerini, atama ve dönüşümlerini öğrenmek.  
- Uygulama: `int`, `double`, `string`, `char`, `bool` tipleriyle hesaplama ve çıktı örnekleri; `int.Parse`, `double.Parse` kullanımı.  
- Öğrenilenler: Tip güvenliği, kutulama/dokulama (boxing/unboxing) kavramlarına giriş, ondalık ayırıcı ve kültür farklılıkları.  
- İpucu: Girdi doğrulaması için `int.TryParse`/`double.TryParse` kullanın.

## Proje 3 — Diziler (Arrays)
- Amaç: Tek boyutlu diziler ve temel array işlemlerini kavramak.  
- Uygulama: Diziler oluşturuldu, elemanlara erişim, `for` ile iterasyon, `Array.Sort`, `Array.Reverse`, `Array.IndexOf` kullanımı; max/min bulma örneği.  
- Öğrenilenler: Sabit uzunluklu yapıların sınırlamaları, sınır kontrolleri, dizilerde performans ve bellek davranışı.  
- İleri adım: `List<T>` ile dinamik koleksiyonlara geçiş yapın; LINQ ile sorgulama deneyin.

## Proje 4 — Karar Yapıları (If-Else)
- Amaç: Program akışını koşullara göre yönlendirmek.  
- Uygulama: `if`, `else if`, `else`, mantıksal operatörler (`&&`, `||`, `!`) ve karşılaştırma operatörleri ile örnek senaryolar (şifre kontrolü, not değerlendirme).  
- Öğrenilenler: Koşullarda kısa devre değerlendirme, kapsam (scope) kuralları, iyi ifade yazımı ve erken çıkış (early return) tekniği.  
- İpucu: Karmaşık koşulları okunabilir alt parçalara ayırın veya `switch` kullanın.

## Proje 5 — Döngüler (Loops)
- Amaç: Tekrarlayan işlemleri otomatikleştirmek ve desenler oluşturmak.  
- Uygulama: `for`, `while`, `do-while`, `foreach` ile örnekler; iç içe döngülerle şekil/pattern çizimleri (piramit, üçgen); sayaç ve akümülasyon kullanımı.  
- Öğrenilenler: Döngü değişkenlerinin kapsamı, sonsuz döngülerden kaçınma, döngü performansı ve erken çıkış için `break`/`continue`.  
- İleri adım: Döngüleri LINQ ve koleksiyon metodlarıyla azaltmayı deneyin.

## Proje 6 — Metotlar (Methods)
- Amaç: Kodu parçalayarak yeniden kullanılabilir ve okunabilir hale getirmek.  
- Uygulama: `void` ve geri değer döndüren metotlar, parametreli metotlar, basit kart/bilgi üretme metotları.  
- Öğrenilenler: Metot imzaları, dönüş tipleri, parametre geçişi (by value), kod tekrarından kaçınma ve `return` kullanımı.  
- İpucu: Bir işlev tek sorumluluk prensibine (SRP) uygun olmalı; test edilebilir küçük metotlar yazın.

## Proje 7 — Foreach Döngüsü ve Sınav Sistemi
- Amaç: Koleksiyonlarla gerçek dünyaya daha yakın bir senaryo uygulamak.  
- Uygulama: Kullanıcıdan öğrenci sayısı alınması, isim ve not dizileri oluşturma, her öğrenci için 3 sınav notu toplanıp ortalamaları hesaplanması; `for` ve `foreach` kombinasyonu ile listeleme.  
- Öğrenilenler: Kullanıcı girdisini dizi boyutuna göre yönetme, çok boyutlu düşünme (öğrenci × sınav), basit veri doğrulama ve koşullara göre çıktı üretme.  
- İpucu: Gelecekte `List<T>` veya sınıf (`Student`) kullanarak veriyi nesne odaklı yönetin.

## Proje 8 — Geriye Değer Döndüren Fonksiyonlar
- Amaç: Fonksiyonların veri döndürmesini kullanarak daha esnek akışlar oluşturmak.  
- Uygulama: String ve sayısal değer döndüren fonksiyonlar, öğrenci veya ülke kartı örnekleri; fonksiyonların birleşimiyle çıktı üretimi.  
- Öğrenilenler: Fonksiyonların test edilebilir olması, yan etkisiz (pure) fonksiyonlar ve fonksiyon içinde hata/validation stratejileri.  
- İleri adım: Birim testleri ekleyin; exception yerine `Try` pattern kullanın.

## Proje 9 — Veritabanı Tabanlı Ürün-Kategori Bilgi Sistemi (ADO.NET)
- Amaç: C# ile SQL Server arasında temel veri okuma-yazma bağlantısı kurmak.  
- Uygulama: `SqlConnection`, `SqlCommand`, `SqlDataAdapter`, `DataTable` kullanarak `SELECT` sorgularıyla tablo verilerini konsola listeleme; bağlantı açma/kapatma yönetimi.  
- Öğrenilenler: Parametreli sorguların önemi, bağlantı nesnesinin yaşam döngüsü (`using` ile yönetim önerisi), `DataTable` ve `DataReader` farkları.  
- Güvenlik notu: SQL enjeksiyonunu önlemek için parametre kullanımı zorunludur; connection string hassas bilgidir.  
- İleri adım: `using` bloğu ile kaynak yönetimini garantiye alın; `SqlDataReader` ile satır satır okuma deneyin.

## Proje 10 — Menü Sipariş İşlem Paneli (CRUD)
- Amaç: Temel CRUD işlemlerini uygulayarak veri yönetimini pekiştirmek.  
- Uygulama: `INSERT`, `UPDATE`, `DELETE`, `SELECT` operasyonları; `SqlCommand.ExecuteNonQuery` ile veri değiştirme; parametreli sorgular ve kullanıcı girdisiyle etkileşim.  
- Öğrenilenler: Transaction yönetimine giriş, hata yakalama (`try/catch`), sorgu parametreleme, veri doğrulama ve kullanıcı geri bildirimi.  
- İleri adım: Basit bir repository katmanı oluşturup veri erişimini soyutlayın; daha sonra Entity Framework veya Dapper ile karşılaştırma yapın.

---


