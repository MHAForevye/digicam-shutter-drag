# Shutter Drag + A4 Foto Kartı

Tek dosyalı HTML kamera uygulaması. Fotoğraflar **yatay (4:3)** çekilir; canlı kadraj, albüm ve A4 baskı düzeni yatay fotoğraflara göre çalışır. Çekimler IndexedDB üzerinde aynı cihazdaki albümde saklanır.

## Kullanım
1. `index.html` dosyasını HTTPS üzerinden açın.
2. Alttan `Dikey` (3:4) veya `Yatay` (4:3) seçin.
3. Ayar için görüntüye basılı tutun: yukarı/aşağı ayar seçer, sağa/sola değeri değiştirir.
4. Diğer özellikler `Menü` içindedir.
5. Albümde yönü seçip `A4 PDF oluştur`, ardından `PDF indir` veya `Paylaş`. Dikey: sayfada 9 kart; yatay: 8 kart. Yazdırırken %100 ölçek kullanın.

Fotoğraflar sunucuya yüklenmez; aynı tarayıcı/cihazdaki IndexedDB alanında kalır. Tarayıcı verileri temizlenirse albüm de silinebilir. Önce normal kâğıtta deneme çıktısı alıp kesme yönünü kontrol edin.

## Kalite güncellemesi
- **Çözünürlük**: Ayarlar → Çözünürlük (640 / 960 / 1280 / 1600). Seçim hatırlanır; yüksek değerler daha ağırdır, telefon takılırsa 960'a dön. Galeriden açılan fotoğraflar da seçilen çözünürlükte işlenir.
- **Ton**: renk tonlama artık karışım modlarıyla yapılır; iOS Safari dahil her tarayıcıda aynı görünür.
- **Lens**: `Vinyet` ve `Parlama` (parlak alanlarda hafif ışıma) ayarları eklendi. CCD grain hazır 5 dokudan seçilir; tekrar eden desen görünmez.
- **Albüm**: `Tümü` / `Hiçbiri`, seçili sayısı ve A4 sayfa sayısı, her fotoğraf için `Kaydet` (paylaşım menüsü veya indirme). Uyarılar artık bildirim olarak çıkar.
- **Depolama**: IndexedDB yazamazsa fotoğraf o oturumda bellekte kalır ve yine yazdırılabilir; tarayıcıdan kalıcı depolama istenir.
- **Kamera**: uygulama arka plandan dönünce akış koptuysa kamera otomatik yeniden açılır.
