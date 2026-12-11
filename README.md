# Shutter Drag

Tek dosyalı HTML kamera uygulaması (`index.html`, HTTPS gerekir).

- **Yön:** `DİKEY` (3:4) veya `YATAY` (4:3).
- **Ayar:** görüntüye basılı tut; yukarı/aşağı ayar seçer, sağa/sola değiştirir.
- **Tarih damgası:** takvim düğmesi açar/kapatır. Bugünün tarihi basılır; cihazdan açılan fotoğrafta varsa çekim tarihi (EXIF). Albümde sonradan kaldırılabilir. Eski sürümde çekilenlerde damga fotoğrafa gömülüdür.
- **Albüm:** küçük resme dokun. `Seç` ile A4 PDF veya toplu silme.
- **A4 PDF:** sayfada dikey 9, yatay 8 kart. Yazdırırken %100 ölçek.

Fotoğraflar sunucuya yüklenmez, tarayıcıda (IndexedDB) saklanır. iPhone'da ana ekrana eklenen sürümün albümü Safari'den ayrıdır.

## Film modu

Sol üstteki film şeridi düğmesi film kamera ekranını açar; sol üstteki geri okuyla Shutter Drag'a dönülür. Tek dosya, derleme yok, GitHub Pages ana dizininde çalışır. Tüm kamera, lens ve film çizimleri SVG'dir.

- **15 kamera:** Classic S, Pro SLR, Tek Kullanımlık, Panorama 65, Half Frame (tek ve çift/diptik), Pocket 110, Square TLR, Medium 645, 6×7, Körüklü 6×9, Kutu Kamera, Plastik 120, Instant Square, Instant Mini. Her kameranın oranı, poz sayısı ve karakteri farklıdır.
- **19 lens:** 24, 28, 35, 40, 50, 58, 85, 105, 135 mm, fisheye, soft, makro, tilt-shift, anamorfik, pinhole ve 3 zoom (cetvelden sürükle).
- **24 film:** renkli, siyah-beyaz, slayt, sinema ve özel filmler. Seçici, kendi görüntünle canlı önizleme gösterir.
- **Boyut / oran:** dikey-yatay ve Kamera, 1:1, 5:4, 4:3, 3:2, 16:9, 2:1, 65:24.
- **Vizör:** dokun veya sürükle, odak noktasını seç (alan derinliği ve tilt-shift buna göre). Pozlama, tane, ışık sızıntısı, toz, ızgara, film kenarı (delikli şerit), flaş, tarih damgası, ses ve titreşim ayarları vitesli düğmede.
- **Çekim:** yüksek çözünürlükte JPEG olarak aynı albüme kaydedilir. Instant kameralarda beyaz çerçeve, film kenarında delikli şerit basılır. Poz sayacı biter, yeni film otomatik takılır.
- WebGL2 yoksa basit 2B yedek çizim devreye girer.
