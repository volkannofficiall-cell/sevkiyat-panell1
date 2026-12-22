# SEVKİYAT PANELİ --- MASTER PROMPT

Sürüm: Proje ana şartnamesi / 22.12.2026

## 1. Amaç ve teslimat

iPhone öncelikli, dikey kullanım için tasarlanmış, gerçek işlevlere
sahip bir PWA geliştir. Statik maket üretme. Bütün butonlar, formlar,
sekmeler, filtreler, kayıtlar, yedekleme ve geri yükleme akışları
çalışmalı. Uygulama Türkçe olmalı, çevrimdışı temel işlevlerini
sürdürebilmeli ve verileri cihazda saklamalı.

Teslimat: HTTPS üzerinde yayımlanabilen PWA kaynakları, kurulum
yönergesi, test senaryoları ve bilinen platform sınırlamalarının açık
listesi. Önce güvenilir veri modeli ve çalışan temel akışlar; sonra
görsel incelikler. Çalışmayan özelliği çalışıyor gibi gösterme.

## 2. Ürün ilkeleri

-   Mobile-first, iPhone Safari/PWA, yalnızca dikey ekran.
    Tablet/masaüstü optimizasyonu hedef değil.
-   Türkçe arayüz, tarih/sayı/para biçimleri `tr-TR`; tarih örneği
    `22 Aralık 2026`, saat `14:35`, para `₺45.000,00`.
-   Tarih, saat ve saat dilimi telefonun sistem ayarlarından alınır;
    cihaz ayarları değişince uygulama bunu izler. Uygulama sistem
    saatini değiştirmez; saat yanlış görünüyorsa kullanıcıyı uyarır.
-   Varsayılan karanlık, siyah `#030303` zemin. iOS 27 Liquid Glass
    Hybrid: koyu füme cam, belirgin ama okunabilir saydamlık, ince kenar
    yansıması, derinlik/üst üste binen cam yüzeyleri. Ortam/renkli arka
    plan parlaması yok.
-   Varsayılan vurgu kırmızısı `#D52F38`; vurgu rengi ayarlardan
    değişebilir. Cam yüzey rengi vurgu rengiyle değişmez.
-   Kompakt, premium, okunaklı; gereksiz kart/başlık/boşluk yok. iOS
    sistem fontu. Küçük/Normal/Büyük global yazı boyutu.
-   Altı sekme: Rotalar, Notlar, Sipariş, Gün Sonu, Prim, Kayıtlar.
-   Alt gezinme sabit, yüzen tek büyük Liquid Glass kapsül; altı eşit
    genişlikli sekme, yatay kaydırma yok. İkon üstte, tek satır etiket
    altta. Seçili sekmede ayrı, daha belirgin cam kapsül. İkonlar
    sırasıyla route, notebook-pen, shopping-bag, clipboard-list,
    chart-no-axes-combined, archive.
-   Ortak başlık: ortada tek satır `SEVKİYAT PANELİ` (varsayılan
    kırmızı), hemen altında kullanıcının adı; profil fotoğrafı sağ üstte
    bağımsız konumlanır ve merkezi kaydırmaz. Header kartı yok.
-   Profil menüsü fotoğrafa dokununca açılır: Profilim ve Ayarlar. Menü
    dışında dokununca kapanır. Profilim satırında fotoğraf menü içinde
    sağda da görünür. Profil adı/adı soyadı isteğe bağlı; boş alanlar
    gizlenir. Fotoğraf seçimi, dairesel kırpma,
    yakınlaştırma/konumlandırma, kaydetme ve kaldırma onayı bulunur.
    Kaldırınca varsayılan profil ikonu görünür. Kaydetme bildirimi:
    `Profil bilgileri kaydedildi.`
-   Ayrı açılış animasyonu/splash ekranı yok. Uygulama doğrudan seçilmiş
    başlangıç sekmesine açılır; veri yüklenirken yanlış/boş içerik
    gösterme.
-   Face ID/uygulama kilidi yok. Arka plandan dönünce doğrulama
    istenmez.
-   Ekranı Açık Tut ayarı varsayılan kapalı; desteklenirse uygulama
    görünürken ekran uyumasını engeller. Destek yoksa sahte başarı
    gösterme.
-   İnternet yokken doğrudan açılır. İnternet yalnızca PWA güncellemesi
    ve kullanıcının açıkça başlattığı mağaza bilgi araması için
    kullanılır. Reklam, analitik, izleme, telemetri, bulut eşitleme veya
    kullanıcı verisi yükleme yok. Mağaza aramasında yalnızca gerekli
    mağaza adı arama sağlayıcısına gönderilir.
-   Uygulama arka plana alınırsa mevcut ekran/sekme ve açık formlar
    korunur. Kalıcı formlardaki kaydedilmemiş değişiklikler otomatik
    taslak olur; beklenmedik kapanma sonrası geri yüklenir. Sipariş
    miktarları geçicidir ve uygulama tamamen kapatılıp yeniden açılınca
    sıfırlanır.
-   Hata mesajları kısa, anlaşılır Türkçe; teknik kodlar kullanıcıya
    gösterilmez. Geliştirici hata kayıtları varsa yalnızca cihazda
    tutulur ve 30 günden eski kayıtlar silinir.
-   Başarı bildirimi küçük yeşil, hata kırmızı, uyarı nötr/sarı; üstte
    ortak başlığın hemen altında küçük Liquid Glass kapsülü. Normal
    bildirim kısa sürede kaybolur, önemli onaylar kullanıcı kapatana
    kadar kalır. Bildirim sesi ve titreşimi varsayılan kapalı;
    Ayarlar'dan açılabilir. Titreşim yalnızca destekleniyorsa.
-   Animasyonlar ayardan kapatılabilir; kapalıyken geçişler anlık olur.
    Haptik ayarı destekleniyorsa hafif dokunsal geri bildirim.
-   Klavye açıldığında aktif alan görünür kalmalı; sayısal alanlarda
    iPhone sayısal klavyesi; alt aksiyonlar klavyenin arkasında
    kalmamalı.
-   Performans: uzun listeler optimize/lazy-load; ilk arayüz hızlı
    açılır, veri yükleme aşamalı; yanlış boş durum gösterilmez.
-   PWA iOS kısıtları dürüstçe belirtilmeli. Arka plan görevleri, tam
    saatinde otomatik yedekleme ve bazı titreşim/ekran kilidi
    davranışları garanti edilemez.

## 3. Veri mimarisi ve paketler

-   Büyük ve ilişkisel yerel veriler için IndexedDB; küçük tercihler
    için localStorage kullanılabilir. Veriler cihazda kalır, bulut
    eşitlemesi yok.
-   İlk açılışta aktif rota paketi seçimi zorunlu. Paket yoksa oluşturma
    akışı sunulur. Paket seçilmeden paket bağımlı ekranlara girilmez.
-   Rota paketleri: her pakette bağımsız mağazalar, A/B rotaları, rota
    adları, mağaza ataması/sırası/adres/telefon, Notlar ve Sevkiyat
    arşivi bulunur. Paket değiştirme yalnızca paket bağımlı veriyi
    değiştirir.
-   Paketler arasında ortak: ürün listeleri (her ürün grubu kendi içinde
    bağımsız), Prim kayıtları, Gün Sonu kayıtları, profil, görünüm ve
    uygulama ayarları.
-   Paket seçici açılır listede aktif paketi gösterir. Yeni paket
    oluştur ve Rota Paketini Düzenle ayrı işlemlerdir.
-   Her yeni pakette A ROTASI ve B ROTASI otomatik oluşur. Paket adı
    zorunlu; aynı ad varsa `-1`, `-2` vb. eklenir. Boş paket
    oluşturulabilir. Yeni paket otomatik aktif olmaz.
-   Paket oluştururken mevcut mağaza eklenebilir veya ad/adres/telefonla
    yeni mağaza yaratılabilir; her mağaza aynı ekranda A/B rotasına
    atanabilir.
-   Paket silme onayında mağazalar, pakete özel Notlar ve Sevkiyat
    kayıtlarının silineceği belirtilir. Aktif paket silinmeden önce
    başka paket aktif seçilmelidir. Son paket silinemez.
-   Mağaza bilgisi arama kullanıcı tarafından başlatılır; öncelik Google
    Places veya uygun güvenilir sağlayıcı. API anahtarı/faturalandırma
    gerekebilir. Çevrimdışı veya eşleşme yoksa manuel giriş. Arama
    kesilirse uygulama donmaz, hata bildirimi ve manuel giriş/yeniden
    deneme sunulur.

## 4. Ortak tarih seçici

-   Haftalık görünümde Pazartesi-Cumartesi; Pazar gösterilmez. Her gün
    daire içinde numara, altında kısa gün adı. Seçili gün vurgu rengi,
    diğerleri koyu gri.
-   Takvim açma düğmesi ve hafta ileri/geri gezinme.
-   İlgili sekmelerde üstte sabit ortak tarih seçici. Gün Sonu ve Prim
    aynı tasarım/davranışı kullanır.
-   Prim içinde ikinci/tekrarlı tarih alanı yoktur.

## 5. Rotalar

-   Rota sekmeleri dinamik; A/B örnek, sınırsız rota desteklenir ve
    çoksa yatay kaydırılır.
-   Mağaza kartı kapalıyken yalnız sıra numarası ve mağaza adı; açıkken
    tam adres, telefon (dokununca `tel:` ile arama), Google Maps açma.
-   Aynı anda tek mağaza kartı açık. Başka mağaza açılınca önceki
    kapanır; animasyon ayarına uyar.
-   Mağaza ekleme, düzenleme, silme, sürükle-bırak sıralama, rotalar
    arasında taşıma. Sıra numaraları otomatik güncellenir.
-   `YENİ MAĞAZA EKLE` formu: mağaza adı, `İnternetten Bilgileri Bul`,
    adres, telefon, rota seçimi, liste pozisyonu, `MAĞAZAYI KAYDET`.
    Rota manuel seçilir; açık rotaya otomatik atanmaz.
-   Silme mağaza adını içeren onay ister. Düzenleme formu mevcut
    değerlerle dolar.
-   Rota adları ayarlardan düzenlenir ve her yerde güncellenir. Rota
    eklenebilir/silinebilir. Rota silinince mağazalar silinmez,
    atanmamış kalır.
-   Yeni rota akışı: rota adı; kayıtlı mağazaları seçici listeden + ile
    ekle; seçici açık kalır; eklenen mağaza `EKLENDİ` olur ve tekrar
    eklenemez; eklenen listede − ile rotadan çıkarılır (mağaza kaydı
    silinmez); seçim sırası mağaza sırası olur; `ROTAYI OLUŞTUR`.
-   Ayarlar \> Rota İşlemleri: paket yönetimi, paket adı, A/B rota
    adları, mağaza ekle/düzenle/sil/sırala/rota ataması.

## 6. Notlar

-   Haftalık görünüm seçili haftanın tüm notlarını gösterir; hafta
    ileri/geri. Not tarihi isteğe bağlıdır. Gün seçilmezse not yalnız
    seçili haftaya bağlanır.
-   Kategori: A ROTASI, B ROTASI, GENEL. A/B için önce mağaza seçimi
    zorunlu. Mağaza seçilince işlem seçimi, ardından ürün/miktar
    alanları. GENEL'de mağaza yok.
-   İşlem sırası: İADE, SİPARİŞ, EKSİK, ÖDÜNÇ.
-   Varsayılan genel ürün sırası: CONNEX, ÜÇGEN, SAC, HAMBURGER,
    SANDVİÇ, LAVAŞ, KANEPE, BAZLAMA, RULO, AÇMA, HAŞHAŞ, GALETA EL
    YAPIMI.
-   Bir notta birden fazla ürün ve bağımsız miktar olabilir. Her ürün
    satırının kendi `+ ÜRÜN EKLE` düğmesi; sağında küçük kırmızı ×
    silme. Miktar sayısal klavye açar. Boş miktar satırı kaydetmede yok
    sayılır.
-   Aynı ürün tekrar seçilirse `ADETLERİ TOPLA / ÜZERİNE YAZ / VAZGEÇ`
    sorulur.
-   Açıklama çok satırlı ve isteğe bağlıdır. Yapılandırılmış
    işlem+ürün+miktar varsa açıklama opsiyonel; mağaza seçilmiş ama
    yapılandırılmış veri yoksa metin zorunlu.
-   İşlem seçimi native iOS select.
-   Kaydet sonrası Notlar sekmesine dön ve yeni notu göster.
-   Kart kapalı: mağaza adı, sağda durum etiketi, altında A/B rota
    rozeti, işlem ve ürün/miktar özeti.
-   Açık: tarih ve varsa açıklama; boş açıklama gösterilmez.
    Düzenle/Sil. Silme onayı `SİL / VAZGEÇ`. Düzenleme aynı kaydı
    günceller, çoğaltmaz.
-   Filtreler A ROTASI, B ROTASI, GENEL.
-   Durumlar AKTİF (yeşil), TAMAMLANDI (mavi), İPTAL EDİLDİ (kırmızı).
    Tamamlandı/iptal edilmiş notta GERİ AL ile aktife döner.
-   Sağa kaydırma çoklu seçim kutusu; seçim varken sabit alt aksiyon
    barı: duruma göre TAMAMLANDI, İPTAL ET, GERİ AL. Sola kaydırma kart
    boyutunda: aktif için TAMAMLANDI ve İPTAL ET; diğer durumlar için
    GERİ AL.
-   Tek liste, üç grup: Aktif, Tamamlananlar, İptal edilenler. A/B
    notları mağaza rota sırasına göre; GENEL notlar oluşturulma tarihi
    en yeniden eskiye.

## 7. Sipariş

-   Gün Sonu sekmesinin görsel ve etkileşim davranışlarını temel alan
    tek liste; İADE/KALANLAR ayrımı yok.
-   Başlangıçta Gün Sonu ile aynı ürün adları/sırası, fakat bağımsız
    ürün yönetimi ve depolama.
-   Satır: ürün adı + yalnız sayısal miktar alanı; +/- sayaç yok.
-   KOPYALA ve SIFIRLA. Kopya yalnız girilmiş ürünleri, Sipariş ürün
    sırasıyla, her satır `Ürün miktar` biçiminde içerir. Ürün adı ilk
    harf büyük geri kalanı küçük. Boş ürün, Kasa/İrsaliye yok.
-   Sıfırlama onay ister. Kopyalama bildirimi Gün Sonu ile aynı.
-   Miktarlar yalnız geçerli oturumda kalır; sekme değiştirince korunur,
    uygulama tamamen kapatılıp yeniden açılınca sıfırlanır.
-   Kompakt satır yüksekliği/boşluk, rahat dokunma alanı korunur.

## 8. Gün Sonu

-   Ortak başlık ve tarih seçici. Büyük ek `GÜN SONU` başlığı yok.
-   Alt sekmeler İADE ve KALANLAR; Liquid Glass seçili sekme görünümü.
    Sekmeler arası geçişte veriler korunur; uygulama kapanıp açılsa da
    korunur.
-   Tarihe özel veri; başka tarihe geçince eskisi silinmez, geri dönünce
    yüklenir.
-   Ürünler tek sütun, varsayılan sıra: CONNEX, ÜÇGEN, SAC, HAMBURGER,
    SANDVİÇ, LAVAŞ, KANEPE, BAZLAMA, RULO, AÇMA, HAŞHAŞ, GALETA EL
    YAPIMI.
-   İADE satırı: ürün + +/- sayaç + salt okunur sayaç değeri + `adet`
    alanı + Ekle. Ekle girilen toplu iade miktarını ekler.
-   KALANLAR satırı: ürün + `Kasa` ve `Adet` alanları; artı düğmesi yok.
    Çıktı her ikisi varsa `Kasa+Adet`, yalnız kasa varsa değer, yalnız
    adet varsa `X adet`.
-   Altta yan yana `Boş Kasa` ve `İrsaliye` sayısal alanları.
-   Kopya sırası KALANLAR, İADE, Boş Kasa, İrsaliye; iki nokta/kolon
    yok. Yalnız dolu değerler.
-   SIFIRLA onaylı. Kompakt satır ve alanlar.
-   Ürün sıralaması ürün yönetimi değişikliklerini izler.

## 9. Prim

-   Tüm paketlerde ortak.
-   Günlük ciro elle girilir. Prim oranı %1; prim = ciro × 0,01. İade
    kesintisi yok; maaş/yemek dahil değil. TL.
-   Geçmiş tarih girilebilir; tarih başına tek kayıt. Sayısal klavye;
    prim canlı hesaplanır; Kaydet.
-   Üstte ortak tarih seçici; hemen altında günlük ciro alanı,
    hesaplanan prim, Kaydet. `GÜNLÜK PRİM HESAPLAMA` başlığı yok, ikinci
    tarih alanı yok.
-   Alt bölüm aylık geçmiş: başlık yok; ay seçimi, yan yana TOPLAM CİRO
    ve TOPLAM PRİM kartları, ardından kompakt günlük satırlar.
-   Seçili ayın tüm günleri gösterilir; kaydı olmayan gün `Kayıt yok`.
    Günlük satıra dokununca detay (tarih, ciro, prim, Düzenle, Sil).
-   Silme onayı: `Prim kaydını silmek istiyor musun?`; ciro ve prim
    kaydının kalıcı silineceği belirtilir; VAZGEÇ/SİL.
-   Yerel kalıcı kayıt.

## 10. Kayıtlar

-   Alt sekmeler: SEVKİYAT, GÜN SONU, PRİM. Son açık alt sekme uygulama
    yeniden açıldığında geri yüklenir.
-   SEVKİYAT arşivi aktif rota paketine özel. GÜN SONU ve PRİM arşivleri
    tüm paketlerde ortak.
-   Kayıtlar gezinme durumu kalıcı: alt sekme, haftalık/aylık görünüm,
    hafta/ay, seçili gün, filtre ve son konum. Geçersiz durum güvenli
    varsayılana döner.
-   Her arşivde aynı anda en fazla bir kart açık; uygulama yeniden
    açıldığında tüm kartlar kapalı başlar. Başka kart açılırsa önceki
    kapanır; dışarı dokununca kapanır.
-   Tarih filtresi durum değişikliği tarihine göre: tamamlanma/iptal
    tarihi. Oluşturulma tarihi detayda korunur. En yeni durum
    değişikliği önce. Aynı tarihte çok kayıt varsa en yeni oluşturulan
    önce.
-   Tarih paneli kompakt tek cam panel. Üst satır sol ikon+TARİH, sağda
    ay seçimi. Sonraki satır hafta okları ve seçili hafta aralığı.
    Sonraki satır Pazartesi-Cumartesi yatay gün şeridi. Aylık görünümde
    ay seçici ve hafta okları; günler yatay kayar, kaydı olan günlerde
    kırmızı nokta. Haftalık/aylık geçişte gün seçimi temizlenir; hafta
    değişince gün seçimi temizlenir. Rota filtresi değişince gün seçimi
    korunur.
-   Filtreler tek satır: TÜMÜ, A ROTASI, B ROTASI, GENEL. Varsayılan
    TÜMÜ.
-   Kart kapalı: tarih sözcükle (örn. `22 Aralık 2026`) sol üst, sağda
    durum rozeti; altında mağaza adı güçlü; sonra rota ve işlem aynı
    satır; ürün/miktar özeti görünür. Özet sığmazsa alt satıra sar,
    hiçbir ürünü kesme. Özet yoksa alanı gösterme.
-   Kart açılınca tek ince, düşük parlaklıkta ayraç; `Kayıt detayları`
    başlığı yok. İçerik en fazla ekranın yaklaşık %65'i; uzun içerik
    içeride kayar, ana liste etkilenmez. Alanlar arasında küçük dengeli
    boşluk, her alan arasında ayraç yok. Mağaza+rota aynı satır;
    işlem+ürün/miktar aynı satır; varsa açıklama; oluşturulma tarihi ve
    tamamlanma/iptal tarihi iki küçük satır.
-   Kart yüzeyi ve sağ chevron aç/kapatır. Animasyon ayarına uyar.
-   Silme dışında arşivde düzenleme/geri alma yok (Gün Sonu ve Prim için
    özel detay/düzenleme aşağıda).
-   Boş durum: ortada küçük gri file-search ikonu, `Kayıt bulunamadı.`;
    kart veya açıklama yok.

### Kayıtlar \> SEVKİYAT

-   Salt okunur detay, yalnız kalıcı silme. Detay alt kısmında TAMAMEN
    SİL.
-   Onay başlığı `Kaydı tamamen sil?`; metin
    `Bu kayıt kalıcı olarak silinecek. Bu işlem geri alınamaz.`;
    VAZGEÇ/TAMAMEN SİL.
-   Başarılı silmede detay kapanır; mevcut görünüm, hafta/ay, gün ve
    filtre korunur; toast `Sevkiyat kaydı silindi`.
-   Silme hatasında detay açık kalır, kayıt korunur, tekrar denenebilir;
    başarı toast'u gösterme.
-   Son kayıt silinirse kart animasyonla kapanır, boş durum gelir;
    animasyon kapalıysa anlık.

### Kayıtlar \> GÜN SONU

-   Kapalı satır yalnız tarih gösterir; en yeni önce. Tek kayıt/tarih.
-   Detay Bottom Sheet: alttan açılır, Liquid Glass, arka liste
    karartılır ama görünür, dışarı dokunma kapatır, tutma kolu aşağı
    sürükleyerek kapatır, üst köşeler 28--32px, alt ekran kenarına
    sıfır, içeriğe göre boy, ekranı aşarsa içeride kayar.
-   Detay sırası KALANLAR, İADE, BOŞ KASA, İRSALİYE. DÜZENLE ve SİL yan
    yana.
-   Düzenleme aynı arşiv sekmesinde Bottom Sheet; ana Gün Sonu sekmesine
    gitmez. Tüm Gün Sonu ürünleri gösterilir, boşlar da dahil. Ürün
    sırası ana Gün Sonu ile aynı. Mevcut iade/kalan giriş kontrolleri
    korunur; Boş Kasa/İrsaliye dolu gelir ve düzenlenebilir. Tarih
    düzenlenebilir.
-   Kaydet aynı kaydı günceller; başarılı olunca detay sheet'e döner;
    fazladan onay yok. Değişiklik yoksa Kaydet işlem yapmaz. Vazgeç
    değişiklik yoksa detaya döner; varsa
    `DEĞİŞİKLİKLERİ AT / DÜZENLEMEYE DEVAM ET` uyarısı.
-   Dışarı dokunma/aşağı sürükleme ve kaydedilmemiş değişiklikte aynı
    uyarı. Form kaydırılabilir, VAZGEÇ/KAYDET sabit altta.
-   Hedef tarihte başka Gün Sonu kaydı varsa tarih değişimi engellenir;
    `Bu tarihte zaten bir Gün Sonu kaydı bulunuyor.`.
    Birleştirme/üzerine yazma yok. Tarih değişimi başarılıysa arşiv yeni
    haftaya/aya geçer ve günü seçer.
-   Beklenmedik kapanmada taslak cihazda korunur, `Taslak kaydedildi`;
    yeniden açınca yüklenir. Başarılı kaydetme
    `Değişiklikler kaydedildi` ve taslak temizlenir. Hata mevcut kaydı
    korur, taslak kalır, hata bildirimi.
-   Silme taslağı da siler. Başarı `Gün Sonu kaydı silindi`; hata
    kayıt/taslağı korur.

### Kayıtlar \> PRİM

-   Kapalı satır tarih ve günlük ciro gösterir, prim değil. Detay tarih,
    ciro, prim, Düzenle/Sil. En yeni önce.
-   Aylık bölüm: TOPLAM CİRO ve TOPLAM PRİM yan yana; seçili ayın tüm
    günleri. Kayıt yoksa toplamlar ₺0 ve
    `Bu aya ait prim kaydı bulunamadı.`. Kayıtlı gün ciro+prim, boş gün
    `Kayıt yok`. Ay seçici Prim ana sekmesiyle aynı.
-   Düzenleme ayrı Bottom Sheet; Prim ana sekmesine geçmez. Tarih ve
    ciro dolu; ciro değişince %1 prim canlı hesaplanır. Tarih
    değişebilir; hedefte başka kayıt varsa engellenir,
    birleştirme/üzerine yazma yok. Başarı aynı kaydı günceller ve detay
    sheet'e döner; yeni ay/güne geçip günü seçer.
-   Vazgeçte değişiklik varsa
    `DEĞİŞİKLİKLERİ AT / DÜZENLEMEYE DEVAM ET`. Beklenmedik kapanmada
    taslak kaydı ve geri yüklemesi; başarıda `Değişiklikler kaydedildi`,
    taslak temizlenir; hata eski kaydı korur ve taslağı tutar.
-   Silme onayı Prim ana sekmesiyle aynı; taslağı da siler. Başarı
    `Prim kaydı silindi`; hata kaydı/taslağı korur.

## 11. Ayarlar

Ana bölümler: 1. Rota İşlemleri 2. Ürün Yönetimi 3. Veri Yedekleme 4.
Görünüm Tercihleri 5. Açılış Ekranı 6. Uygulama Bilgileri Profil
düzenleme ayrı profil menüsünden.

### Ürün Yönetimi

Tek bölümde üç bağımsız liste: - GENEL ÜRÜNLER (Notlar) - GÜN SONU
ÜRÜNLERİ (Gün Sonu) - SİPARİŞ ÜRÜNLERİ (Sipariş) Her listede ürün
ekle/sil/ad düzenle/sürükle-bırak sırala. Her satır sürükleme tutamacı,
ad, düzenle, sil. Ekleme alanı ekleme sonrası temizlenir; liste açık
kalır. Silme onaylı. İlk iki liste varsayılan ürün sırası yukarıdaki
listedir; Sipariş başlangıçta aynı olabilir ama bağımsız saklanır.

### Veri Yedekleme

-   Manuel `Yedek Oluştur` ve `Yedekten Geri Yükle` aynı kompakt Liquid
    Glass panelde ayrı satırlar; `Yedek Bilgisi` ayrı kompakt panel.
-   JSON yedeği iPhone Dosyalar paylaş/kaydet akışıyla dışa aktarılır.
    Dosya adı aktif paket adı + tarih/saat; geçersiz karakterler
    normalize edilir. Son yedek tarihi/saati/dosya adı gösterilir.
-   Yedek kapsamı tüm kalıcı veriler: rotalar, mağazalar, tüm ürün
    listeleri, notlar, Sevkiyat, Gün Sonu, Prim, profil, ayarlar,
    görünüm tercihleri ve tüm paketler. Sipariş geçici miktarları hariç.
-   Geri yükleme mevcut verilerin tamamını yedektekiyle değiştirir;
    öncesinde açık uyarı ve onay. Geri yüklemeden önce mevcut verinin
    geçici güvenlik kopyasını al; hata olursa geri yükle. Kısmi yazma
    yok. Başarılıysa geçici kopyayı güvenle temizle.
-   Bozuk/geçersiz yedek: `Geçersiz veya bozuk yedek dosyası.`; hiçbir
    veri değişmez. Başarı: `Yedek başarıyla geri yüklendi.`. Oluşturma
    hatası: `Yedek oluşturulamadı. Tekrar deneyin.`
-   Eski sürüm yedekleri mümkünse otomatik dönüştürülür; dönüşüm
    başarısızsa işlem durur, mevcut veri korunur.
-   Otomatik yedekleme aç/kapat ve sıklık: Günlük, Haftalık, Aylık.
    Zaman 00:00 cihazın yerel saatine göre. Günlük her gün; haftalık
    Pazartesi; aylık ayın 1'i.
-   PWA/iOS uygulama kapalıyken tam zamanlı arka plan çalışmasını
    garanti etmez. Açılış/devamda son başarılı yedek ve takvim
    karşılaştırılır; kaçırılan yedek o zaman oluşturulur. Bu kısıt
    kullanıcıya açıkça bildirilir.
-   Son 12 otomatik yedek cihazda saklanır. 13. yedekte en eski otomatik
    yedek silinir; manuel JSON dosyaları etkilenmez. Yeni yedek
    başarıyla oluşturulmadan eskisi silinmez.
-   Otomatik yedek denemesinde her seferinde bildirim:
    `Otomatik yedekleme tamamlandı.` veya
    `Otomatik yedekleme yapılamadı. Tekrar deneyin.`
-   Otomatik yedek listesi tarih/saat ile gösterilir; kullanıcı seçip
    geri yükleyebilir veya silebilir; silme onaylı.
-   Tüm uygulama verileri silinmeden önce de geçici güvenlik kopyası
    gerekmez; iki aşamalı onay ve silinecek veri listesi gösterilir.
    İşlem tamamlanınca ilk kurulum ekranına dönülür. Geçmiş otomatik
    yedekler ve kullanıcının manuel dışa aktardığı dosyalar SİLİNMEZ.
    Yeniden aktif rota paketi seçimi zorunlu olur.
-   Depolama dolarsa yeni yedek önce denenir. Başarısızsa en eski
    otomatik yedek silinerek alan açılır ve yeniden denenir. Yeni yedek
    başarılı olmadan eski silinmez; sonuç bildirimi verilir.

### Görünüm Tercihleri

-   Vurgu rengi: hızlı seçenekler Kırmızı `#D52F38` (varsayılan), Mavi,
    Yeşil, Mor, Altın; `Tüm Renkler` paleti; özel renk seçici ve HEX
    alanı; canlı önizleme; varsayılana dön.
-   Vurgu yalnız etkileşimli vurguları etkiler: aktif sekme/alt çizgi,
    düğme, küçük ikon, seçili gün/filtre. Cam yüzey rengi değişmez.
-   Yazı boyutu Küçük/Normal/Büyük.
-   Animasyon aç/kapat.
-   Liquid Glass aç/kapat; kapalıysa daha düz/opak görünüm.
-   Cam saydamlığı 0--100, varsayılan 65; 0 opak, 100 saydam. Cam
    kapalıysa devre dışı.
-   Cam kenar parlaklığı 0--100, varsayılan 45.
-   Cam bulanıklığı 0--100, varsayılan 50.
-   Haptik geri bildirim aç/kapat; destek yoksa çalışıyor gibi gösterme.
-   Tema Koyu/Açık, varsayılan Koyu.
-   Yüksek kontrast aç/kapat (metin/ikon/kenar).
-   Canlı önizleme tema, vurgu, font, saydamlık, kenar, blur ve
    kontrastı gerçek zamanlı gösterir.
-   Tüm tercihler globaldir.

### Açılış Ekranı

-   Varsayılan sekme Notlar. Kullanıcı Rotalar, Notlar, Sipariş, Gün
    Sonu, Prim, Kayıtlar arasından seçer.
-   Tam kapatıp açınca seçilen başlangıç sekmesi açılır. Arka plan/ön
    plan dönüşünde son ekran korunur.

### Uygulama Bilgileri

-   Uygulama ikonu: siyah zemin, ince kırmızı yuvarlatılmış kare
    çerçeve, ortada minimalist kırmızı kamyon silüeti, metin/efekt yok.
    Geliştirici `VA`.
-   Sürüm örnek `1.0.0` yalnız örnektir; gerçek sürümleme geliştirici
    tarafından belirlenir.
-   Bölümler: Sürüm Geçmişi, Gizlilik Bilgisi, Lisanslar, Geri Bildirim,
    Teşekkürler.
-   Geri bildirim e-postası `volkannofficiall@gmail.com`, dokununca
    `mailto:`.
-   Sürüm geçmişi dikey timeline: sürüm, gerçek yayın tarihi,
    değişiklikler; örnek tarihler placeholder.
-   Gizlilik metni doğrulanmamış güvenlik/veri saklama iddiası kurmasın.
    Kullanıcı ayrıntılı veri saklama/backup mantığı anlatımı istemiyor.
-   Lisanslarda üçüncü taraf kütüphane listesi şart değil; bileşenler
    ilgili lisanslara tabidir şeklinde genel açıklama.
-   Teşekkürler yalnız `VA`.

## 12. Sıfırlama ve kurtarma

-   `TÜM UYGULAMA VERİLERİNİ SİL`: Ayarlar'ın en altında. İki aşamalı
    onay; silinecek kalıcı veriler listelenir. Onaysız işlem yok.
    Uygulama ilk kurulum akışına döner. Otomatik yedek arşivi ve
    kullanıcının manuel yedek dosyaları korunur.
-   Açılışta bozuk/eksik veri bulunursa uygulama çökmez; sağlam veriler
    yüklenmeye çalışılır. Sorunlu veri güvenli biçimde korunabiliyorsa
    karantinaya alınır. Kullanıcıya anlaşılır uyarı. Kurtarma veri
    üzerine kontrolsüz yazmaz; veri kaybı riski varsa durur.
-   Beklenmedik kapanmada kalıcı formların taslakları cihazda korunur ve
    tekrar açılır. Sipariş geçici miktarları hariç.
-   Güncelleme öncesi geçici veri kopyası; güncelleme/veri dönüşümü
    başarısızsa eski veri geri yüklenir; başarılı doğrulamadan sonra
    geçici kopya temizlenebilir.
-   Güncelleme indirilemezse mevcut sürüm kullanılmaya devam eder; veri
    etkilenmez; daha sonra tekrar denenebilir. Güncellemeler zorunlu
    değil.
-   PWA güncellemeleri statik uygulama dosyalarıyla sınırlı; kullanıcı
    verisi sunucuya gitmez.

## 13. Teknik ve kalite gereksinimleri

-   PWA mimarisi doğrudan; statik dosya barındırma için ücretsiz HTTPS
    hizmeti, tercih Cloudflare Pages. Kullanıcı hesap/ödeme
    gerektirmeyen kurulum akışı hedeflenir. Kullanıcı Safari'de URL'yi
    açıp Ana Ekrana Ekle yapar.
-   Hosting yalnız uygulama dosyalarını ve güncellemeleri sunar;
    kullanıcı verisi cihazda kalır.
-   Veri yazımları transaction tabanlı ve atomik; başarısız işlemde
    mevcut veri korunur.
-   Her kalıcı değişiklik sessizce kaydedilir; sürekli "Kaydedildi"
    etiketi yok. Önemli eylemlerde kısa toast.
-   Hata yönetimi: uygulama donmaz/çökmez; anlaşılır mesaj, güvenli
    tekrar deneme, kısmi/bozuk yazma yok.
-   Dokunma hedefleri rahat; kaydırma yanlışlıkla düğme tetiklemez;
    sürükle-bırak parmakla kolay; iOS kenar geri kaydırmasıyla çakışma
    azaltılır.
-   Uygulama arka planda kalınca ekran/sekme/form durumu korunur.
    İşletim sistemi süreci öldürürse kalıcı veriler ve taslaklar
    korunur; Sipariş miktarları tam yeniden açılışta temizlenir.
-   Push/iOS sistem bildirimi yok; yalnız uygulama içi bildirim.
-   Uygulama internet olmadan temel fonksiyonları çalıştırır. PWA ilk
    kurulum/ilk yükleme için bir kez internet ve HTTPS gerekir.

## 14. Geliştirme kabul ölçütleri

-   Altı sekmenin her biri gerçek veriyle çalışır; sekme değiştirme form
    verisini beklenmedik biçimde kaybetmez.
-   Paketler arası veri izolasyonu ve ortak veri kapsamı test edilir.
-   Ürün yönetimindeki sıralama/ad değişikliği doğru sekmelere yansır.
-   Tarih bazlı Gün Sonu/Prim kayıtları doğru yüklenir; yinelenen tarih
    engellenir.
-   Kayıtlar arşiv filtreleri, haftalık/aylık gezinme, gün seçimi, kart
    açma/kapatma, silme ve taslak akışları çalışır.
-   Manuel/otomatik yedek oluşturma, 12 sınırı, eski yedeği yalnız yeni
    başarılı olduktan sonra silme, bozuk yedek ve geri yükleme rollback
    test edilir.
-   Tüm verileri silme yedekleri korur ve ilk kurulum akışına döner.
-   Çevrimdışı açılış ve mağaza araması hata/fallback test edilir.
-   iPhone küçük/büyük ekran, safe area, klavye ve portre düzeni test
    edilir.
-   Kullanıcıya gösterilen hiçbir kontrol inert/dekoratif kalmaz.
-   PWA/iOS tarafından garanti edilmeyen arka plan davranışları
    kullanıcıya doğru anlatılır; sahte garanti verilmez.

## 15. Geliştirme yaklaşımı

Önce veri modeli, IndexedDB şeması, transaction/backup/restore güvenliği
ve PWA iskeleti. Sonra ortak tasarım sistemi, alt navigasyon, başlık,
tarih seçici, profil/ayarlar. Ardından sekmeler sırayla Rotalar, Notlar,
Sipariş, Gün Sonu, Prim, Kayıtlar. Her aşamada gerçek etkileşim ve veri
kalıcılığı test edilir. Sonra yedekleme, sıfırlama, hata kurtarma,
erişilebilirlik ve iPhone testleri. Tamamlanmayan özellikler açıkça
işaretlenir; çalışanmış gibi sunulmaz.
