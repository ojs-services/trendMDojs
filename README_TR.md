# OJS için TrendMD Öneri Aracı Eklentisi

[English](README.md)

[TrendMD](https://www.trendmd.com/) makale öneri aracını OJS 3.3 dergi makale sayfalarına entegre eder.

Tema dosyalarında düzenleme gerektirmez — derginizin TrendMD tanımlayıcısını girin, eklenti gerisini halleder.

## Ekran Görüntüleri

### Eklenti Ayarları
![Eklenti Ayarları](screenshots/trendmdsettings.png)

### Makale Sayfasında TrendMD Aracı
![TrendMD Aracı](screenshots/trendmdfront.png)

## Özellikler

- **Kolay Kurulum** — Derginizin TrendMD UUID'sini girin. Kod yapıştırma veya tema düzenleme gerekmez.
- **Otomatik Entegrasyon** — `trendmd.min.js` dosyasını doğru `data-trendmdconfig` yapılandırmasıyla sayfa başlığına yükler ve `#trendmd-suggestions` kapsayıcısını seçtiğiniz konuma yerleştirir.
- **Dergiye Özel Yapılandırma** — Her dergi bağlamı kendi TrendMD tanımlayıcısını saklar. Çoklu dergi kurulumlarını tam olarak destekler.
- **Yapılandırılabilir Konum** — Aracı özetin altına, kenar çubuğuna veya sayfa alt bilgisine yerleştirin.
- **UUID Doğrulama** — Kaydetmeden önce tanımlayıcı formatını kontrol eden doğrulama butonu.
- **Yer Tutucu Modu** — Tanımlayıcı yapılandırılmadığında, oturum açmış dergi yöneticileri araç konumunda bir bildirim görür; böylece canlıya almadan önce yerleşimi doğrulayabilirler. Diğer ziyaretçiler hiçbir şey görmez.
- **Özel CSS Sınıfı** — Temaya özel stil için araç kapsayıcısına kendi sınıf adınızı ekleyin.
- **İki Dilli Arayüz** — İngilizce ve Türkçe. Başka bir arayüz dilinde eklentinin metinleri İngilizce görünür.

## Gereksinimler

- OJS 3.3 (3.3.0.x). OJS 3.4 ve 3.5 desteklenmez.
- PHP 7.4 – 8.2
- Dergi tanımlayıcısına sahip bir [TrendMD](https://www.trendmd.com/) hesabı

## Kurulum

1. [GitHub Releases](https://github.com/ojs-services/trendMDojs/releases) sayfasından son sürümü indirin
2. **Ayarlar → Web Sitesi → Eklentiler → Yeni Eklenti Yükle** bölümüne gidin
3. `.tar.gz` dosyasını yükleyin
4. **Genel Eklentiler** altında eklentiyi etkinleştirin

Manuel kurulum için arşivi `plugins/generic/trendMDojs/` dizinine çıkarın.

## Yapılandırma

1. Eklentiyi etkinleştirin ve **Ayarlar**'a tıklayın
2. Derginizin **TrendMD Tanımlayıcısını** (UUID) girin
3. Formatı doğrulamak için **Tanımlayıcıyı Doğrula**'ya tıklayın
4. **Araç Konumu**'nu seçin
5. Kaydetmek için **Tamam**'a tıklayın

Geçerli bir tanımlayıcı kaydedildiğinde araç makale sayfalarında görünecektir.

## Nasıl Çalışır

| Bileşen | Yöneten |
|---------|---------|
| `<script defer src="trendmd.min.js" data-trendmdconfig="...">` | Eklenti (otomatik) |
| `<div id="trendmd-suggestions"></div>` | Eklenti (seçilen konumda) |
| Dergi UUID | Yönetici (tek seferlik kurulum) |

## Araç Konumları

| Seçenek | OJS Hook | Açıklama |
|---------|----------|----------|
| Makale Özeti | `Templates::Article::Main` | Özetin altında (varsayılan) |
| Makale Detayları | `Templates::Article::Details` | Kenar çubuğu alanı |
| Sayfa Alt Bilgisi | `Templates::Article::Footer::PageFooter` | Makale sayfasının en altı |

Her konum, makale sayfasında listedeki kancayı çağıran bir tema ister. Araç bir konumda görünmüyorsa etkin tema o kancayı çağırmıyordur; başka bir konum seçin.

## Çoklu Dergi Desteği

OJS kurulumundaki her dergi kendi TrendMD tanımlayıcısını bağımsız olarak saklar. Her dergiyi kendi eklenti ayarları üzerinden yapılandırın.

## Uyumluluk

PHP 7.4, 8.0, 8.1 ve 8.2 üzerinde OJS 3.3.x. Standart OJS makale sayfası kancalarını çağıran her temayla çalışır (bkz. Araç Konumları).

## Sorun Giderme

Yeni bir sürümün üzerine eski bir sürüm kurduktan sonra eklentinin bir metni `##plugins.generic.trendMDojs…##` biçiminde görünürse veri önbelleğini temizleyin (Yönetim → Önbellekteki Verileri Temizle).

## Lisans

GNU Genel Kamu Lisansı v3. Ayrıntılar için OJS kurulumunuzdaki `docs/COPYING` dosyasına ya da <https://www.gnu.org/licenses/gpl-3.0.html> adresine bakın.

## Destek

- [GitHub Issues](https://github.com/ojs-services/trendMDojs/issues)
- [OJS Services](https://ojs-services.com)

**OJS Services** tarafından geliştirilmiştir.
