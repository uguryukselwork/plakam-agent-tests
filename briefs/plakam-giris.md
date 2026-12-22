# Görev: PLAKAM giriş ekranını yeni bir kullanıcı gibi test et (girişsiz)

personas.json içindeki PERSONA kişisini oyna. Site telefonun tarayıcısında açık.
Raporu Türkçe yaz.

## Araçlar (yalnızca bunlar)
- Ekranı gör: `python3 scripts/web/screen.py results/<persona> <NN>` (NN = 01, 02...), sonra PNG'yi oku.
- `bash scripts/web/gesture.sh tap X Y | scroll down|up | swipe X1 Y1 X2 Y2 | back | enter | reload`
- Yaz: `python3 scripts/web/type.py "metin"` (önce alana dokun).

## Bilinen durum
Sunucu bu testte BİLEREK kapalı. Giriş yapılamaması, "Test ile Gir" düğmesinin hata vermesi ve
boş içerik hata DEĞİLDİR. Yalnızca uyarının anlaşılır olup olmadığını ve ekranın takılıp takılmadığını yaz.

## Kurallar
- Her hareketten sonra ekran görüntüsü al ve bak.
- Gerçek e-posta, telefon, plaka veya şifre yazma. Örnek: `deneme@example.com`, `Deneme123`.
- Apple veya Google ile girişe en fazla bir kez dokun; dış sayfada bilgi girme, geri dön.
- PLAKAM dışındaki sitelerde gezinme.
- Yaklaşık 25 hareket, sonra rapor. Yalnızca `results/<persona>/` altına yaz.

## Kontrol et
1. Açılış animasyonu bitiyor mu, ekran takılıyor mu?
2. Giriş ekranı: kesilen yazı, taşan düğme, üst üste binen öğe, yana kayma.
3. Boş, hatalı ve çok uzun bilgi; ğ, ş, İ harfleri; uyarıların anlaşılırlığı.
4. Gizlilik ve kullanım koşulları bağlantıları açılıyor mu, geri dönülüyor mu?
5. Koyu temada okunabilirlik, küçük dokunma alanları, adsız düğmeler.

## Rapor (Write aracıyla iki dosya)
1. `results/<persona>/report.md`: 5 satır özet; sonra en ciddiden başlayarak sorunlar
   (görüntü numarası, adımlar, ne oldu, ne olmalıydı, blocker/major/minor/cosmetic); 10 üzerinden puan.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Giriş", "screens": ["05"]}]}`
