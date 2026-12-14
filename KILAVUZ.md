# MathSpace XR

Dinamik eğriler, yüzeyler ve fotoğraftan modelleme için Türkçe ve İngilizce bir web uygulaması. Construction Lab'den bağımsızdır. GeoGebra ile resmî bir bağlantısı yoktur.

## Çalıştırma

Paketi aç. Bilgisayarda doğrudan `index.html` dosyasını açabilirsin. GitHub Pages için bu tek dosyayı ayrı deponun yayın köküne yükle. ZIP dosyasını olduğu gibi yükleme. Ağ bağlantısı olmadan denklem çizimi, örnekler, yerel resim ve dışa aktarma çalışır. VR ve AR için sayfayı uyumlu tarayıcıda HTTPS üzerinden doğrudan aç. Kameraya yalnızca Kamera düğmesine basıldığında erişim istenir.

## Ders anlatırken

1. **Ders** düğmesine bas. İlk açılışta kalem seçilir. Fare, parmak veya uyumlu bir ekran kalemiyle yaz. Fosforlu kalemle işaretle, ok veya doğru parçası çiz. Renk ve kalınlığı üst şeritten seç. **T** ile grafiğe dokunup klavyeden metin gir. Seçim aracıyla metni taşı veya dokunarak değiştir. Silgi tek bir ekran notunu kaldırır. 3B çizgileri nesne listesinden silebilirsin.
2. **Gezin** ile modeli döndür. Ekrandaki yazılar yerlerinde kalır. **3B kalem** bakışa paralel bir düzleme çizer. **Yüzeye çiz** en öndeki görünür yüzeye dokunduğun noktaları birleştirir. Çizgi derinlikteki bir kopuklukta bitebilir. Bu iki araç ayrı 3B nesneler üretir. Bir sürgü yüzeyi değiştirdiğinde çizgi çizildiği koordinatlarda kalır.
3. **+** ile boş bir tahta aç, aynı sayfayı çoğalt ya da grafiği ve 3B çizgileri koruyup ekran notları olmayan yeni bir sayfa aç. Sayfa numarasına dokunarak sayfaları gör, başlık ver ve aralarında geçiş yap. Bir derste en çok 60 sayfa, her sayfada 24 denklem ve 180 adet 3B çizgi olabilir. Geri al geçmişi geçerli sayfa açıkken kullanılabilir.
4. **Dersi kaydet** menüsünden aşağıdaki biçimlerden birini seç. Kayıt otomatik yapılmaz. Sekmeyi kapatmadan veya başka bir proje açmadan önce dosyanı indir. Özellikle uzun dersleri bölümler halinde kaydet.

| Amaç | Biçim |
| --- | --- |
| Sonraki derste düzenlemeye devam etmek | **JSON** dosyasını indir. Ctrl+S veya ⌘S aynı işi yapar. Dosya menüsündeki Aç seçeneğiyle geri getir. İçe aktarma sınırı 100 MB. |
| Öğrencilerin grafikleri ve sürgüleri kullanması | **HTML** uygulamayı, sayfaları, notları ve 3B nesneleri tek bir dosyaya koyar. İndirilen index.html dosyasını ayrı bir klasöre kaydet. Öğrenci dosyayı tarayıcıda açıp düzenleyebilir. |
| Tüm sayfaları not olarak paylaşmak | **PDF** başlıkları, grafik görüntülerini, çizimleri ve denklem özetlerini taşır. |
| O anki sayfanın görüntüsünü almak | **PNG** grafik ve ekran notlarını birlikte kaydeder. |
| Dersi sesli veya sessiz izlemek | **Video** dosyasını kayıt bittikten sonra ayrıca indir. |

Ekran notlarının konumu grafik alanının genişliği ve yüksekliğine göre saklanır. Ekran oranı değişirse not ile grafiğin hizası değişebilir. Birebir görünüm için PDF veya PNG’yi de sakla. JSON ve HTML son durumu saklar. Video, geri alma geçmişi ve ham kamera görüntüleri bu dosyalara eklenmez.

### Ders videosu

**Video** düğmesine dokun. Mikrofon başlangıçta kapalıdır. Sesli anlatım için kayıt başlamadan önce mikrofon seçeneğini işaretleyip tarayıcı iznini ver. **Kaydı başlat** ile grafiği, çizimleri, yazıları ve istersen denklem özetini kaydet. İstediğin yerde duraklat ve devam et. **Kaydı bitir** ile önizlemeye geç ve **Videoyu indir** bağlantısını kullan. Yeni kayıttan önce videoyu indir. Dosya biçimini tarayıcı belirler. Sekme arka plana geçince kayıt duraklar. Bellek sınırı 384 MiB olduğundan uzun dersleri parçalara ayır.

Kayıt grafik alanıyla sınırlıdır. Masaüstü, menüler, VR ve AR oturumları videoya girmez. Kayıt tarayıcıda oluşturulur. Video için uyumlu bir tarayıcı, ses için ayrıca mikrofon izni gerekir.

## Geometrik dönüşümler

**Araçlar → Dönüşüm deneyi** ile turuncu noktayı sürükle. Mor nokta orijin etrafında c derece döndürmeyi, mavi nokta (h,k) kadar ötelemeyi, yeşil nokta x eksenine göre yansımayı gösterir. Sürgülerle açıyı ve öteleme vektörünü değiştir. Bu örnek pakette Donusumler.json adıyla da bulunur.

Başka bir denklem veya 3B kalem izi için nesnenin yanındaki üç noktadan **Dönüşümler** seçeneğini aç. Döndürmede merkezi veya ekseni ve derece cinsinden açıyı, ötelemede vektörü, yansıtmada doğruyu veya düzlemi belirle. **Kopyaya uygula** özgün çizimi korur. Birden çok nesneyi birlikte hareket ettirmek için görünür nesnelerin tümünü seç. Görünür 3B nesneler dönüşümleriyle birlikte GLB, STL ve OBJ çıktısına girer. Ekrana yazdıkların bu dosyalara girmez.

Dönüşümler kaynak denkleme bağlı çizime uygulanır. Analiz ve kesit araçları kaynak denklemi kullanır. Denklem alanında trigonometrik fonksiyonların açı birimi radyandır.


## Üç kısa deney

Örneği açmak için Dosya menüsünden Aç seçeneğiyle paketteki JSON dosyalarından birini seç. Geçerli çizimi saklamak için önce Dosya menüsünden Projeyi kaydet seçeneğini kullan.

1. **Küre ve enlem** — b sürgüsünü hareket ettir. Kürenin z=b düzlemiyle kesiştiği çemberin yarıçapı karekök(9−b²) olur. Yürü düğmesine ve ardından Merkez'e bas. W, A, S, D ile ilerle, Q ve E ile alçal veya yüksel, fareyle çevrene bak. Dışarı düğmesiyle tüm modeli gör.
2. **Dalga ve kesit** — b sürgüsüyle y=b düzleminin yüzey üzerindeki izini kaydır. a sürgüsüyle genliği değiştir. Bir denkleme dokunarak düzenleyebilir, renkli noktayla geçici olarak gizleyebilirsin. Araçlar menüsünden Türev ve integral'i seç. Bir noktada gradyanı hesapla ve teğet düzlemi ekle.
3. **Möbius bandı** — u parametresi 0'dan 2π'ye ilerlerken v sabit bir değer alsın. Eğrinin sonu, u=0 kesitindeki hangi v değerine gelir? Eğri bir turdan sonra karşı tarafta sona erir. v=0 için tek turda kapanır. Çizim aralığını düzenleyip eğrinin t üst sınırını 4π yaparak ikinci turu gör. Baskı için turuncu eğriyi gizle ve bant için pozitif bir kalınlık belirle.

## Fotoğraf ve kamera

Fotoğraftan modelle seçeneğinde önce örnek vazoyu dene. Tek renkli arka planda, nesnenin tamamı görünecek şekilde çekilmiş önden bir görüntü seç. Dönme eksenini ortaya getir. Gerekirse tek kenar üzerinde farklı yüksekliklerde noktalar seç. Uydurulan eğri ve piksel cinsinden RMS hatası görünür. Silüetten hesaplanan dönel yüzey, eksen etrafında simetri varsayar. Hata, profilin seçilen noktalara ne kadar yaklaştığını ölçer. Nesnenin gerçek boyutunu veya görünmeyen kısmının doğruluğunu ölçmez. Uçlar açık olabilir. Görüntü tarayıcıda işlenir.

## Gözlük ve AR

VR'da kumanda tetiğiyle Denklem'e dokun. Klavyede Temizle, Çiz ve Geri al seçenekleri bulunur. Kavrama tuşları seçili parametreyi değiştirir. Birden fazla parametre varsa değerinin üzerine dokunarak aralarında geç. Sol çubukla gezin, sağ çubukla döndür ve ölçekle. Tetiği basılı tutarak modeli taşı. Merkez ve Dışarı arasında geçiş yapabilirsin. Merkez, nesnenin koordinat sınırlarının ortasına yakın bir konumdur. Bir torus için bu konum delikte olabilir. Gizlenen paneli yeniden açmak için boşluğa tıkla.

Oturum içindeki **Kalem** seçeneğiyle uyumlu kumandalar üzerinden 3B çizim yapabilirsin. XR oturumundan çıktıktan sonra çizimlerini proje dosyasına kaydet. Ekrana sabit notlar ve klavye metinleri tarayıcıdaki ders görünümünde kullanılır.

AR'da kamerayı yatay bir düzleme yönelt, uygun konumda dokun. Düzlem algılama yoksa konum yaklaşık seçilir. XR özellikleri cihaza ve tarayıcıya bağlıdır. Fiziksel gözlük ve telefon kamerasında doğrulama yapılmadı. Çevrende güvenli bir hareket alanı bırak.

## Dosyalar ve kapsam

- JSON, çizimi ve parametre değerlerini saklar. HTML uygulamayla açık çizimi birlikte taşır. PNG ekran görüntüsü, GLB renkli model, OBJ üçgen ağı, STL milimetre ölçeğinde geometri sağlar.
- GGB aktarımı deneyseldir. Desteklenen bazı denklem, nokta ve komutlar okunur. Sayı ve noktalar kayıt anındaki değerleridir. Betikler çalıştırılmaz. Tam bağımlılık grafiği ve komut geçmişi aktarılmaz.
- Eğri ve yüzey örneklemesi sayısaldır. Dar ayrıntılar, bazı tekillikler ve işaret değiştirmeyen kökler kaçabilir. Tam bir sembolik cebir veya elektronik tablo sistemi yoktur.
- STL üretimi açık yüzeylere istenirse kalınlık verir. Kenar testi özkesişimleri, birleşmeyen parçaları ve yazıcı sınırlarını saptamaz. Dilimleyici önizlemesini kontrol et. Ayrı nesnelere Boolean birleştirme uygulanmaz.
- Kaynaklar bölümü GeoGebra Mixed Reality, GeoGebra 3D, CalcVR, XR Graph, Desmos 3D ve tek görüntüden modelleme çalışmalarına bağlantılar içerir.
