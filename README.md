# Altium Designer ile PCB tasarımları

Bu depoda STM32 ve ESP32 tabanlı bir kontrol kartı, 3,3 V regülatör ve adreslenebilir RGB LED kartı için hazırladığım şema ve PCB yerleşimlerini paylaşıyorum.

## Kontrol kartı

[Blok diyagramı](./kontrol-karti/blokdiyagram%C4%B1.SchDoc) üzerinden güç dağıtımını, haberleşme arayüzlerini ve sensör bağlantılarını inceleyebilirsiniz.

| Tasarım dosyası | İçerik |
| --- | --- |
| [Mikrodenetleyici ve çevre birimleri](./kontrol-karti/Microcontroller.SchDoc) | STM32F103C6T6A, ESP32-WROOM-32E, M41T00 gerçek zaman saati ve MAX6662 sıcaklık sensörü |
| [Güç yönetimi](./kontrol-karti/Power%20Mananget.SchDoc) | Transformatör, köprü doğrultucu, gerilim regülatörleri ve röle sürme devresi |
| [PCB yerleşimi](./kontrol-karti/PCB1.PcbDoc) | Kontrol kartının fiziksel yerleşimi ve bağlantıları |

## Diğer kartlar

| Kart | Şema | PCB |
| --- | --- | --- |
| MIC5317 ile 5 V’tan 3,3 V’a regülasyon | [Şemayı aç](./regulator/REG5-3.3.SchDoc) | [Yerleşimi aç](./regulator/PCB1reg%C3%BClat%C3%B6r.PcbDoc) |
| Entegre sürücülü NeoPixel RGB LED | [Şemayı aç](./rgb-led/RGB%20LED%20Shett.SchDoc) | [Yerleşimi aç](./rgb-led/RGB%20LED.PcbDoc) |

Dosyaları indirerek Altium Designer’da açabilirsiniz. `.SchDoc` dosyaları devre şemalarını, `.PcbDoc` dosyaları ise kart yerleşimlerini içerir.

[Sinan Savucu · Mühendislik portfolyosu](https://savucu.github.io/)
