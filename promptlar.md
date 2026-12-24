# Prompt Hazırlama ve İyileştirme Çalışması

Bu dosyada, e-posta spam ve oltalama (phishing) analizi için hazırlanan **5 farklı ilk (basit) prompt** ve bunların **iyileştirilmiş (ayrıntılı) hâlleri** ile aralarındaki farklar yer almaktadır.

---

## Prompt 1: Genel Spam Tespiti
* **İlk Prompt:**
  > Bir e-postanın spam olup olmadığını nasıl anlarız?
* **İyileştirilmiş Prompt:**
  > Sen bir siber güvenlik uzmanısın. Teknik bilgisi olmayan günlük bir e-posta kullanıcısına hitaben, bir e-postanın spam veya oltalama (phishing) olup olmadığını anlamasını sağlayacak 6 temel kontrol maddesi hazırla. Her madde için gerçekçi ama uydurma bir örnek ver (örneğin sahte banka/kargo adresi). Çıktıyı madde işaretleri hâlinde, sade ve anlaşılır bir Türkçe ile sun.
* **Karşılaştırma / Fark:**
  İlk prompt genel bir açıklama verirken; iyileştirilmiş prompt **rol tanımlaması, hedef kitle, somut örnek şartı ve format kısıtlaması** eklediği için doğrudan uygulanabilir, çok daha öğretici bir yanıt üretmiştir.

---

## Prompt 2: Şüpheli E-posta Metni Analizi
* **İlk Prompt:**
  > Bu mail güvenli mi? "Sayın müşterimiz, hesabınız 24 saat içinde kapanacaktır. Şifrenizi güncellemek için hemen tıklayın: http://banka-guvenlik-giris.xyz"
* **İyileştirilmiş Prompt:**
  > Aşağıdaki e-posta metnini bir oltalama (phishing) analisti gibi incele. Analizini şu 4 başlık altında sun: (1) Risk Seviyesi, (2) Tespit Edilen Şüpheli İpuçları, (3) Kullanıcının Yapmaması Gerekenler, (4) Güvenli Aksiyon Adımları. Metin: "Sayın müşterimiz, hesabınız 24 saat içinde kapanacaktır. Şifrenizi güncellemek için hemen tıklayın: http://banka-guvenlik-giris.xyz"
* **Karşılaştırma / Fark:**
  İlk prompt sadece "hayır, güvenli değil" şeklinde yüzeysel bir cevap verebilirken; iyileştirilmiş prompt **yapılandırılmış bir risk raporu** ve net bir aksiyon planı oluşturmuştur.

---

## Prompt 3: Gönderen Adresi (Domain) Kontrolü
* **İlk Prompt:**
  > Sahte mail adresleri nasıl anlaşılır?
* **İyileştirilmiş Prompt:**
  > E-posta adreslerinde kullanılan sahtecilik yöntemlerini (ör. harf oyunu/typosquatting, alakasız alt alan adları, şüpheli uzantılar) 3 başlıkta açıkla. Her yöntem için "Gerçek Görünüm" ve "Sahte Örnek" karşılaştırmasını bir Markdown tablosu hâlinde sun. Gerçek bir kurum adı kullanma, kurgusal bir banka adı (ör. OrnekBank) kullan.
* **Karşılaştırma / Fark:**
  Tablo formatı ve gerçek/sahte karşılaştırması eklendiği için görsel olarak çok daha okunabilir ve eğitim materyali olarak kullanıma uygun bir çıktı elde edilmiştir.

---

## Prompt 4: Şüpheli E-postaya Müdahale Senaryosu
* **İlk Prompt:**
  > Yanlışlıkla spam maile tıkladım ne yapmalıyım?
* **İyileştirilmiş Prompt:**
  > Bir kullanıcı şüpheli bir e-postadaki bağlantıya yanlışlıkla tıkladı ve açılan sayfada kart bilgilerini girdi. Kullanıcının ilk 15 dakika içinde paniklemeden sırasıyla yapması gerekenleri öncelik sırasına göre (1'den 5'e kadar) adım adım listele. Gereksiz teknik terim kullanma.
* **Karşılaştırma / Fark:**
  Senaryo netleştirildiği için (kart bilgisi girme durumu) genel tavsiyeler yerine **zaman öncelikli ve kriz anına özel** net adımlar verilmiştir.

---

## Prompt 5: Pratik Kontrol Listesi (Nihai Ürün İçin)
* **İlk Prompt:**
  > Spam mail kontrol listesi yap.
* **İyileştirilmiş Prompt:**
  > E-posta kullanıcılarının gelen kutusundaki bir mesajı açmadan ve linke tıklamadan önce 30 saniyede uygulayabileceği, "Evet / Hayır" şeklinde işaretlenebilecek 8 maddelik kısa bir kontrol listesi (checklist) oluştur. Markdown onay kutusu formatı (`- [ ]`) kullan.
* **Karşılaştırma / Fark:**
  Kullanıcının doğrudan kopyalayıp kullanabileceği veya yazdırabileceği somut bir **kontrol listesi ürününe** dönüşmüştür.
