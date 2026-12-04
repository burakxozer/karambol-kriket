# Television v1.0 — Player Preview

Kişisel, doğrudan tarayıcıda çalışan video oynatıcı. Supabase, üyelik, ortak yayın dağıtımı ve bulut sunucusu bu önizlemede yoktur. Kaynaklar yalnızca sayfa belleğinde kalır; yenilemede silinir. Tema tercihi yerel olarak saklanır. IPTV aboneliğinin bağlantı ve kullanım koşulları geçerlidir.

## GitHub Pages
1. GitHub'da `television` adlı repository oluştur. Free plan için public repository kullan.
2. ZIP içindeki dosyaları ve `assets` klasörünü olduğu gibi repository köküne yükle. `index.html` kökte olmalı. `.nojekyll` dosyası isteğe bağlıdır.
3. Settings > Pages > Build and deployment > Source: Deploy from a branch > main > /(root) > Save.
4. Pages bağlantısı hazır olduğunda HTTPS adresinden aç: `https://KULLANICIADI.github.io/television/`.
5. Test yayınını aç. Ardından Kaynak ekle > M3U dosyası, M3U adresi veya HLS / MP4 seç. Kanala tıkla.

IPTV bilgilerini repo içine, HTML içine, issue'lara veya herkese açık dosyalara ekleme. M3U dosyanı GitHub'a yükleme. Sitede sadece kendi cihazında import et. GitHub Pages bir yayın dağıtım sunucusu değildir.

## Uyumluluk
- HLS.js 1.7.4 (jsDelivr CDN) ve Safari yerleşik HLS. CDN erişimi gerekir; bu sürüm CDN betiğini kendi içinde barındırmaz.
- HTTPS zorunlu. M3U adresi tarayıcıdan alınırken CORS izni gerekir; dosya importu liste erişimindeki CORS ihtiyacını ortadan kaldırır, video kaynağının CORS gereksinimini ortadan kaldırmaz.
- HLS veya tarayıcı uyumlu MP4/WebM. Ham TS, DRM, Xtream API ve HTTP kaynakları desteklenmez. Xtream sağlayıcından izinli HTTPS M3U/HLS adresi alabilirsin.
- Video oynatma, codec, internet ve sağlayıcıya bağlı. Her cihaz kendi kaynak bağlantısını açar. Test örneği herkese açık bir HLS videosudur, gerçek canlı kanal değildir.
- Ana ekran simgeleri ve manifest var, offline servis çalışanı yok. Gerçek iOS/TV testleri henüz yapılmadı.

## Güvenlik
Bu aşama üyelik olmadan sunulan kişisel oynatıcıdır; site herkese açık olabilir ancak kişisel listeler siteye kaydedilmez. Kaynak adresleri tarayıcı ve sağlayıcı tarafından görülebilir; HTTPS aktarım şifrelemesi anonimlik veya DRM değildir. CDN betiği üçüncü taraf bağımlılığıdır. Şifreli ve yetkilendirilmiş ortak yayın erişimi gelecekte, izinli dağıtım kaynağı ve uygun erişim denetimi ile ayrıca kurulmalıdır.

## Testler
`node --test tests/core.test.cjs`: 4/4 başarılı. JavaScript sözdizimi kontrolleri başarılı. Chromium'da HTML/CSS/JS içeriği doğrudan yüklenerek masaüstü dosya importu, arama, favori, oynatıcı seçimi/durdurma, tema, liste temizleme; mobil taşma, kaynak penceresi ve HTTP reddi kontrol edildi. Ortamın tarayıcı ağ/navigasyon kısıtı nedeniyle gerçek HTTPS HLS/CDN/video oynatma, GitHub deployment veya gerçek cihaz testleri tamamlanamadı.
