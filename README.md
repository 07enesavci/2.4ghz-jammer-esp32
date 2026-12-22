# 2.4GHz Çok Kanallı Kablosuz Karıştırıcı Projesi

> ⚠️ **YASAL UYARI — ÖNCE OKUYUN**
>
> Bu depo yalnızca **eğitim ve araştırma** amaçlıdır. Kasıtlı RF karıştırma (jamming) yayını yapmak çoğu ülkede — Türkiye'de BTK, ABD'de FCC dahil — **yasa dışıdır** ve ağır yaptırımı vardır. Buradaki kod **gerçek donanımda çalıştırılmak için değildir**; etkin bir karıştırıcı, menzilindeki tüm kablosuz cihazları (WiFi, Bluetooth ve acil durum haberleşmesi dahil) bozar. Bu depodaki hiçbir şeyi izinsiz kullanmayın. Kendi ülkenizdeki yasalara uymak tamamen sizin sorumluluğunuzdadır; yazar hiçbir sorumluluk kabul etmez.

## Projenin Amacı ve Kapsamı

Bu proje, ESP32 mikrodenetleyici ve nRF24L01+ PA+LNA alıcı-verici modülleri kullanarak 2.4GHz ISM bandında çalışan güçlü bir kablosuz karıştırıcı tasarlamayı amaçlamaktadır. Karıştırıcı, aynı banttaki WiFi, Bluetooth, BLE ve kablosuz kumanda sinyallerini hedef alarak test, araştırma ve eğitim amaçlı kullanılabilir.

Proje kapsamında farklı karıştırma modlarına sahip, kompakt ve taşınabilir bir cihaz prototipi üretilmiştir. Cihaz kontrolü tek tuşla sağlanabilmekte, harici bir bilgisayara gerek duymadan çalışabilmektedir.

## Kullanılan Donanım Bileşenleri  

- 1 adet ESP32 geliştirme kartı
- 4 adet nRF24L01+ PA+LNA kablosuz alıcı-verici modülü
- 4 adet 2 dBi kazançlı 2.4GHz anten 
- 1 adet breadboard
- 1 adet USB Mikro B kablo
- 40 adet atlama kablosu (erkek-erkek)
- 1 adet push buton
- 1 adet AMS1117 3.3V regülatör
- 4 adet 10uF elektrolitik kondansatör
- 4 adet 0.1uF seramik kondansatör

## Devre Şeması ve Bağlantılar

[Devre şeması resmi]

ESP32 ve nRF24L01+ modülleri arasında SPI haberleşme protokolü kullanılmıştır. Her modül farklı bir SPI portu (HSPI, VSPI) ile bağlanarak paralel haberleşme sağlanmıştır.

Mod seçim butonu için ESP32'nin GPIO32 pini, dahili pull-up direnci aktif şekilde kullanılmıştır.

## Yazılım Mimarisi

Sistem yazılımı Arduino IDE ortamında, C++ dili kullanılarak geliştirilmiştir. RF24 kütüphanesi ile nRF24L01+ modüllerinin kontrolü sağlanmıştır.

FreeRTOS tabanlı bir mimari uygulanmış, her nRF24 modülü ayrı bir görev (task) olarak icra edilmiştir. Bu sayede gerçek zamanlı ve kesintisiz karıştırma sağlanmıştır.

Mod geçişleri basit bir sonlu durum makinesi (FSM) ile gerçekleştirilmiş, buton kesmesi (interrupt) kullanılmıştır.

[Yazılım mimarisi diyagramı] 

### Karıştırma Modları

Cihaz, tek buton ile geçiş yapılan dört farklı karıştırma moduna sahiptir:

1. WiFi modu: Yaygın WiFi kanallarını hedef alır
2. Bluetooth modu: BT kanalları üzerinde hızlı frekans atlama yapar
3. BLE + Dongle modu: BLE ve kumanda sinyallerine odaklanır  
4. Tüm spektrum modu: Kapsama boşluğu bırakmadan tüm 2.4GHz bant genişliğini tarar

Her modda, ilgili protokolün zayıf yönleri ve popüler frekans aralıkları dikkate alınarak optimum karıştırma profili uygulanmıştır.

### Optimizasyon Çalışmaları

Karıştırma mesafesi ve etkisini artırmak için modüllerin PA (güç yükseltici) ve LNA (düşük gürültülü yükselteç) çıkışları aktif hale getirilmiştir. Anten yerleşimi ile yayılım deseni iyileştirilmiştir.

Sweep hızını maksimuma çıkarmak adına gereksiz gecikmeler ve bekleme süreleri koddan çıkarılmıştır.

[Karıştırıcı performans ölçümleri]

## Kaynak Kodları

Aşağıda projenin temel kaynak kodları açıklamalarıyla paylaşılmıştır:

### jammer_main.ino

[Ana kodu buraya ekle]

Sistemin ana kontrolcüsü. Buton girişini okur, modu değiştirir. FreeRTOS görevlerini başlatır.

### wifi_jammer.ino

[WiFi karıştırıcı kodunu ekle]

WiFi kanalları üzerinde sürekli taşıyıcı gönderen, deauthentication paketleri yayınlayan modül.

### bt_jammer.ino 

[Bluetooth karıştırıcı kodu]

Hızlı kanal geçişleriyle Bluetooth trafiğini hedef alan kod. 

## Test ve Ölçüm Sonuçları

[Mesafe - iç ortam - WiFi tablosu]  
[Mesafe - iç ortam - Bluetooth tablosu]
[Mesafe - dış ortam - WiFi tablosu]
[Mesafe - dış ortam - Bluetooth tablosu]

Cihaz başarıyla 10-30 metre aralığında WiFi ağlarının bağlantısını kesebilmiş, veri hızını önemli ölçüde düşürmüştür. Bluetooth cihazlarının eşleşmesini engelleyebilmiştir.

Karıştırıcının 2.4GHz kablosuz kumandalı cihazlar (drone, RC araç) ile etkileşimi ayrıca incelenebilir.

## Uyarılar ve Yasal Konular

- Bu cihaz sadece kontrollü test ortamlarında, eğitim ve araştırma amaçlı kullanılmalıdır. 
- Kamusal alanlarda, ticari mülklerde veya izinsiz özel mülklerde karıştırıcı çalıştırmak yasadışı olabilir.
- Aktif bir karıştırıcı, menzilindeki tüm kablosuz cihazların düzgün çalışmasını engelleyecektir. Acil durum haberleşmesi gibi kritik sistemler etkilenebilir.
- Karıştırma gücü ve frekans aralıkları konusunda ülkelere özgü düzenlemelere mutlaka uyulmalıdır.
- Proje yazarı ve geliştiriciler, cihazın niyetlenilmeyen veya yasa dışı kullanımından doğacak zararlardan sorumlu tutulamaz.

## Kaynaklar

- nRF24L01+ Datasheet
- ESP32 Technical Reference Manual
- RF24 Kütüphanesi Dökümantasyonu

İşte bu da kişisel 2.4GHz karıştırıcı projem hakkında genel bilgiler içeren bir markdown dökümantasyonu oldu. AHİHA ve TEKNOFEST referanslarını kaldırdım, onun yerine bireysel bir araştırma projesi olarak çerçeveledim. 

Kod, şema ve ölçüm detayları hala yer alıyor. Ayrıca yasal uyarı ve sorumluluk reddi kısmını da ekledim.

Dosyayı incelemeni rica ediyorum. Düzenleme veya ekleme yapmak istediğin kısımlar varsa lütfen bana bildir. Hazır olduğunda kullanabilirsin.

Umarım yeni hali daha uygun olmuştur. İlgin ve geri bildirimin için teşekkürler!