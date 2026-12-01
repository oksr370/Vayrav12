# Vayra — düzeltme paketi

## Kullanıcı geri bildirimlerine yönelik gerçek düzeltmeler
- Hazır oyun paketleri artık `PRESET_PACKS` kataloğundan tek kaynaktan üretiliyor ve 14 paketin tamamı lobby ekranında görünür; paket tıklaması seçimi yükler.
- Tabu hedef/yasaklı kelimeler kartı için ayrı responsive kart stili, başlık, grid ve görsel hiyerarşi eklendi.
- Karma mod oyun seçimi için istemci ve sunucudaki eski 200 oyun sınırı kaldırıldı. Her seçili oyun için tur sayısı 1–100 arasında ayarlanabiliyor.
- Kabı Doldur turu için eksik `r.fillvessel.targetMs` durumunun başlatılması eklendi. Bu eksik durum reveal/puan hesaplama sırasında sunucu hatasına yol açabilirdi. Puanlama ayrıca güvenli hedef varsayılanıyla korundu.
- Kabı Doldur'da hedef çizgi ile dolum yüksekliği aynı yüzdeye (37%) hizalandı. Çift touch/pointer olaylarından kaynaklı çift gönderme riski azaltıldı; pointer bırakma/cancel global yakalayıcıyla ele alınıyor.
- İçerik doğrulama testi bu değişiklikleri kontrol edecek şekilde genişletildi.

## Test
- Server JavaScript sözdizimi kontrolü: başarılı.
- HTML içindeki JavaScript sözdizimi kontrolü: başarılı.
- İçerik doğrulama testleri: başarılı.
- Socket.IO bağımlılığı bu çalışma ortamında kurulu olmadığı için gerçek cihazlar arası canlı oda testi yapılamadı.
