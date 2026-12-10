# Shutter Drag + A4 Foto Kartı

Tek dosyalı HTML kamera uygulaması. Fotoğraflar **yatay (4:3)** çekilir; canlı kadraj, albüm ve A4 baskı düzeni yatay fotoğraflara göre çalışır. Çekimler IndexedDB üzerinde aynı cihazdaki albümde saklanır.

## Kullanım
1. `index.html` dosyasını HTTPS üzerinden açın (kamera izni için).
2. Telefonu yan çevirin. Dikey tutarsanız görüntü ortadan yatay 4:3 kadraja kırpılır ve üstte uyarı çıkar. `Yatay tam ekran` düğmesi destekleyen tarayıcılarda yatay kilit dener (iOS Safari desteklemez).
3. Fotoğraf çekin veya cihazdan fotoğraf açın (dikey fotoğraflar ortadan yatay 4:3'e kırpılır), deklanşöre basarak albüme kaydedin.
4. `Çekimlerim` veya `A4 Foto Kartı` ile albümü açın; basılacakları seçin, istemediğinizi `Sil` ile kaldırın.
5. `A4 foto kartı hazırla`: A4 dikey sayfada 2×4 = 8 yatay kart (95×70 mm). 8'den fazla fotoğraf yeni sayfaya geçer.
6. `A4 YAZDIR / PDF KAYDET`: A4 dikey, %100 ölçek, “sayfaya sığdır” kapalı. Çıktı renklidir; `Siyah-beyaz` ve `Kesim çizgileri` seçenekleri baskı sayfasının üstündedir.
7. `Mini zine (4×4)`: eski tek yaprak zine düzeni korunur; yatay fotoğraflar panelde 90° döndürülerek yerleşir.

Fotoğraflar sunucuya yüklenmez; aynı tarayıcı/cihazdaki IndexedDB alanında kalır. Tarayıcı verileri temizlenirse albüm de silinebilir. Önce normal kâğıtta deneme çıktısı alıp kesme yönünü kontrol edin.

## Kalite güncellemesi
- **Çözünürlük**: Ayarlar → Çözünürlük (640 / 960 / 1280 / 1600). Seçim hatırlanır; yüksek değerler daha ağırdır, telefon takılırsa 960'a dön. Galeriden açılan fotoğraflar da seçilen çözünürlükte işlenir.
- **Ton**: renk tonlama artık karışım modlarıyla yapılır; iOS Safari dahil her tarayıcıda aynı görünür.
- **Lens**: `Vinyet` ve `Parlama` (parlak alanlarda hafif ışıma) ayarları eklendi. CCD grain hazır 5 dokudan seçilir; tekrar eden desen görünmez.
- **Albüm**: `Tümü` / `Hiçbiri`, seçili sayısı ve A4 sayfa sayısı, her fotoğraf için `Kaydet` (paylaşım menüsü veya indirme). Uyarılar artık bildirim olarak çıkar.
- **Depolama**: IndexedDB yazamazsa fotoğraf o oturumda bellekte kalır ve yine yazdırılabilir; tarayıcıdan kalıcı depolama istenir.
- **Kamera**: uygulama arka plandan dönünce akış koptuysa kamera otomatik yeniden açılır.
- **Baskı**: A4 kartta `Siyah-beyaz` tam çözünürlükte piksel dönüşümüyle yapılır; JPEG kalitesi .95.
