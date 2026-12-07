# jetiptv-lists

JetIPTV Player uygulamasının **Online Kanal Listeleri** sayfasını besleyen uzaktan katalog.

Uygulama açılışta ve "🔄 Listeleri güncelle" düğmesinde `listeler.json` dosyasını okur.
Buradaki kayıtları değiştirmek **APK güncellemesi gerektirmez**.

Yayın adresleri:
- https://cdn.jsdelivr.net/gh/aynuta/jetiptv-lists@main/listeler.json  (CDN, önerilen)
- https://raw.githubusercontent.com/aynuta/jetiptv-lists/main/listeler.json  (yedek)

## Biçim
```json
{ "surum": 1, "guncelleme": "2026-12-07",
  "listeler": [ { "grup": "🇹🇷 Türkçe", "ad": "Türkiye", "url": "https://.../tr.m3u", "not": "186 kanal" } ] }
```
