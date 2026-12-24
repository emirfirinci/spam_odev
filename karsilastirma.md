# Yapay Zekâ Araçlarının Çıktı Karşılaştırması ve Doğruluk Kontrolü

Bu dosyada, aynı promptun **iki farklı üretken yapay zekâ aracında** (Gemini ve ChatGPT) denenmesiyle elde edilen sonuçların gerçek karşılaştırması ve bilgilerin doğruluk kontrolü yer almaktadır.

## Test Edilen Ortak Prompt
> "Aşağıdaki e-posta metnini bir oltalama (phishing) analisti gibi incele. Analizini şu 4 başlık altında sun: (1) Risk Seviyesi, (2) Tespit Edilen Şüpheli İpuçları, (3) Kullanıcının Yapmaması Gerekenler, (4) Güvenli Aksiyon Adımları. Metin: 'Sayın müşterimiz, hesabınız 24 saat içinde kapanacaktır. Şifrenizi güncellemek için hemen tıklayın: http://banka-guvenlik-giris.xyz'"

## Araç Çıktılarının Karşılaştırması

| Karşılaştırma Kriteri | Gemini | ChatGPT |
| :--- | :--- | :--- |
| **Risk Tespiti** | Yüksek risk (Oltalama / Phishing) | Yüksek risk (Oltalama girişimi) |
| **Şüpheli İpuçları** | Sahte `.xyz` uzantısı, `http://` (şifresiz bağlantı), aciliyet/korku dili ve genel hitap ("Sayın müşterimiz") vurgulandı. | Aciliyet/tehdit oluşturma, genel hitap, şüpheli `banka-guvenlik-giris.xyz` alan adı, şifre talebi ve **sosyal mühendislik** vurgulandı. |
| **Güvenlik Önerileri** | Linke tıklamama, resmi uygulamadan kontrol etme ve spam olarak bildirme adımlarını sundu. | Buna ek olarak **e-postayı doğrulamadan başkalarına iletmeme**, **cevap vermeme** ve şifre girildiyse hemen resmî kanaldan değiştirme adımlarını ekledi. |
| **Açıklama Kalitesi ve Format** | Madde işaretleri ve kalın vurgularla hızlı taranabilir, sade ve pratik bir yapı sundu. | 4 başlığı numaralı ve ayrıntılı bir rapor formatında verdi; ayrıca **CISA** (ABD Siber Güvenlik ve Altyapı Güvenliği Ajansı) kaynağına atıf yaptı. |
| **Eksik veya Dikkat Çeken Nokta** | Dış kurum/kaynak referansı vermeden doğrudan pratik çözüme odaklandı. | `http://` (şifresiz protokol) detayına ayrıca değinmedi, ancak sosyal mühendislik ve resmi kaynak doğrulaması açısından çok kapsamlı bir yanıt verdi. |

## Doğruluk Kontrolü (Fact-Check)
Her iki yapay zekâ aracının verdiği siber güvenlik önerileri temel bilgi güvenliği prensipleri ve CISA'nın oltalama belirtileriyle karşılaştırılarak doğrulanmıştır:
- Resmi bankalar ve kurumlar e-posta üzerinden şifre güncelleme linki göndermez veya 24 saatlik tehdit dili kullanmaz.
- `http://` protokolü veri şifrelemesi sağlamaz; hassas işlem yapılan resmi siteler `https://` kullanır.
- Kısaltılmış veya alakasız uzantılı (`.xyz` vb.) alan adları oltalama saldırılarında sıkça kullanılır.
- **Not:** Yapay zekâ araçlarının hiçbiri gerçek bir URL'ye doğrudan tıklayarak canlı güvenlik taraması yapamaz; sadece metin ve alan adı örüntüsü üzerinden analiz yapar.
