# SEVKİYAT PANELİ — SON KARARLAR VE MASTER PROMPT EKLERİ

Bu belge, `Sevkiyat_Paneli_MASTER_PROMPT.md` ana şartnamesine ek olarak, 22.12.2026 tarihinde kullanıcı tarafından onaylanan veya düzeltilen daha yeni kararları toplar. Ana şartnameyle çelişen bir noktada burada açıkça belirtilen daha yeni karar esas alınır. Burada belirtilmeyen konularda ana şartname aynen geçerlidir. Yeni tasarım veya özellik önerisi eklenmemiştir.

## 1. Proje için bağlayıcı çalışma kuralı

- Uygulama, kullanıcının daha önce seçtiği tasarım ve işlevlere sadık kalacak.
- Asistanın kendi tasarım yorumu, yeni özellik önerisi veya keyfî sadeleştirmesi eklenmeyecek.
- Statik maket ya da yalnızca görünüşten ibaret prototip nihai teslimat sayılamaz.
- Altı ana sekmenin tamamı, kararlaştırılmış gerçek işlevleriyle çalışır durumda olmalı.
- Çalışmayan veya platform tarafından garanti edilemeyen özellik çalışıyormuş gibi sunulmayacak.
- Bir değişiklik istendiğinde yalnızca istenen bölüm değiştirilecek; diğer mevcut kararlar, veriler ve işlevler bozulmayacak.

## 2. Tasarım sistemi ve gezinme ek kararları

- Genel görünüm: CARBON RED. Zemin `#030303`; vurgu `#D52F38`; beyaz/açık gri metinler ve ince koyu gri ayırıcılar.
- Görünüm kompakt, premium, kutusuz ve iPhone dikey kullanımına odaklıdır.
- Alt gezinme çubuğunun dış kapsülü ve seçili sekme yüzeyi önceki taslaktan daha saydam olacak. Arka plan camın içinden belirgin biçimde görünür kalacak; ince kenar yansıması ve ikon/yazı okunabilirliği korunacak.
- Alt gezinme çubuğunun saydamlığı, Görünüm Tercihleri içindeki global Liquid Glass saydamlık sistemiyle uyumlu olacak.
- Alt gezinmede altı sekme eşit genişlikte kalır; ikon ve tek satırlık etiket birlikte, ikon etikete göre ortalanmış şekilde yer alır. Aktif sekmede ince kırmızı alt çizgi kullanılır. Ana şartnamedeki Liquid Glass kapsül davranışı ve ikon sırası korunur.
- Başlık metni `Sevkiyat paneli` olarak belirlenmiştir; ortalanmış kırmızı başlık tüm sekmelerde aynı boyut ve görünümde kalır. Kullanıcı tarafından onaylanan mevcut başlık ölçüsü korunur. Ana şartnamedeki kullanıcı adı ve profil fotoğrafı yerleşimi de korunur.
- Rotalar ekranında A ROTASI ve B ROTASI iki eşit yatay cam seçim alanı olarak gösterilir. Seçili rota kırmızı ve hafif ışıklı; seçilmeyen rota koyu füme cam görünümündedir. Geçiş akıcıdır ve her rotanın verisi bağımsız korunur.

## 3. Ürün listeleri

Ayarlar > Ürün Yönetimi tek bölüm olarak kalır ve içinde üç bağımsız ürün listesi bulunur:

1. `GENEL ÜRÜNLER` — Notlar sekmesinde kullanılır.
2. `GÜN SONU ÜRÜNLERİ` — Gün Sonu sekmesinde kullanılır.
3. `SİPARİŞ ÜRÜNLERİ` — Sipariş sekmesinde kullanılır.

Her liste kendi içinde bağımsız ürün ekleme, silme, ad düzenleme ve sürükle-bırak sıralama işlemlerine sahiptir. Bir listedeki değişiklik diğer iki listeyi değiştirmez. Ana şartnamedeki satır tutamacı, düzenle/sil ve silme onayı davranışları korunur.

Varsayılan ürün adı ve sırası, ana şartnamede belirtildiği şekildedir:

`CONNEX, ÜÇGEN, SAC, HAMBURGER, SANDVİÇ, LAVAŞ, KANEPE, BAZLAMA, RULO, AÇMA, HAŞHAŞ, GALETA EL YAPIMI`.

## 4. Kayıtlar > SEVKİYAT arşivi

- Uygulama yeniden açıldığında bütün sevkiyat kayıt kartları kapalı başlar. Önceki oturumda açık kalan kart yeniden açılmaz.
- Aynı anda yalnızca bir sevkiyat kayıt kartı açık olabilir. Kullanıcı başka kartı açtığında önceki kart otomatik kapanır.
- Ana şartnamedeki arşiv filtreleri, tarih seçimi, kart içeriği, salt okunur ayrıntı ve kalıcı silme kuralları aynen geçerlidir.

## 5. Kayıtlar > GÜN SONU arşivi ve düzenleme

- Düzenleme panelindeki ürün satırlarının sırası, Gün Sonu ana sekmesindeki ürün sıralamasıyla tamamen aynı olur.
- Kayıtlı miktarı olmayan ürünler de dahil olmak üzere Gün Sonu ürün listesinin tamamı gösterilir. Miktarı olmayan ürünlerin alanları boş kalır.
- Ana şartnamedeki Bottom Sheet, taslak kaydı, değişiklikleri at/devam et onayı, yinelenen tarih engeli, işlem güvenliği ve başarı/hata bildirimleri korunur.

## 6. Kayıtlar > PRİM arşivi

- PRİM aylık arşivindeki ay seçimi, Prim ana sekmesindeki ay seçiciyle aynı tasarım ve davranışta olmayacak.
- Arşiv için ayrı ay seçici tasarımı henüz belirlenmemiştir. Bu konuda yeni tasarım varsayımı yapılmayacak.
- Ana şartnamedeki Prim ana sekmesi ay seçimi ve arşivdeki diğer hesaplama, kayıt, düzenleme ve silme davranışları korunur.

## 7. Yedekleme kapsamı ve zamanlama

Yedekleme dosyası aşağıdaki kalıcı veri türlerinin tamamını içerecek:

- Rota paketleri, rotalar ve mağazalar.
- Ürün listelerinin tamamı.
- Notlar.
- Kayıtlar > SEVKİYAT kayıtları.
- GÜN SONU kayıtları; İADE ve KALANLAR verileri dahil.
- PRİM kayıtları; günlük ciro, hesaplanan prim ve tarih dahil.
- Profil, ayarlar ve görünüm tercihleri.

Sipariş sekmesinin geçici oturum miktarları ana şartnamedeki gibi yedek kapsamına girmez.

Otomatik yedekleme seçenekleri ve saatleri:

- Günlük: her gün 00:00.
- Haftalık: her Pazartesi 00:00.
- Aylık: her ayın 1'inde 00:00.
- Saat, telefonun yerel tarih/saat ayarına göre yorumlanır.
- PWA/iOS uygulama kapalıyken arka planda tam zamanlı çalışma garanti edilemez. Uygulama açıldığında/devam ettiğinde son başarılı yedek ve takvim karşılaştırılır; kaçırılmış yedek uygun olduğunda o sırada oluşturulur.
- En fazla 12 otomatik yedek cihazda tutulur. Manuel dışa aktarılan yedek dosyaları bu otomatik silme politikasından etkilenmez.
- Depolama alanı yetersizse önce yeni yedek oluşturma denenir. Başarısız olursa en eski otomatik yedek silinerek alan açılır ve yeni yedek yeniden denenir. Yeni yedek başarıyla oluşturulmadan eski yedek silinmez. Başarısızlık/sonuç kullanıcıya bildirilir.
- Ana şartnamedeki geri yükleme öncesi güvenlik kopyası, atomik işlem, bozuk dosyada mevcut veriyi koruma, eski yedek dönüşümü ve sıfırlama sırasında yedekleri koruma kuralları aynen geçerlidir.

## 8. Çevrimdışı çalışma ve veri kalıcılığı

- Uygulamanın temel işlevleri internet bağlantısı olmadan çalışır.
- Kalıcı veriler cihazda saklanır; uygulama kapatılıp yeniden açıldığında korunur ve uygulama kaldığı yerden devam eder.
- Kalıcı verilerin otomatik kaydı ve ana şartnamedeki taslak kurtarma davranışları korunur.
- Sipariş sekmesindeki miktar girişleri geçicidir. Sekmeler arasında geçişte korunur; uygulama tamamen kapatılıp yeniden açıldığında sıfırlanır.
- Hosting yalnızca uygulama dosyalarını ve güncellemeleri sunar; kullanıcı verileri sunucuya gönderilmez.

## 9. Profil açılır penceresi

- Profil fotoğrafına dokunulduğunda açılan menü, Profilim ve Ayarlar seçeneklerini içerir.
- Profil fotoğrafı, açılır pencerenin dışında/üstünde bağımsız kalmaz. `Profilim` satırının karşısında, pencerenin kendi sınırları içinde yuvarlak fotoğraf alanı olarak görünür.
- Menü dışına dokunulduğunda menü kapanır.
- Profilim ve Ayarlar seçimleri kendi ayrı ekranlarını açar.
- Profil fotoğrafı seçme, kırpma, yakınlaştırma/konumlandırma, kaydetme ve kaldırma davranışları ana şartnamedeki şekilde korunur.

## 10. Öncelik ve çakışma çözümü

1. Kullanıcının daha sonra açıkça düzelttiği karar, önceki kararın yerine geçer.
2. Bu ek belgede belirtilen 22.12.2026 tarihli son kararlar, ana şartnamedeki aynı konuya ilişkin eski/eksik ifadeleri tamamlar.
3. Bu ek belgede değişiklik yapılmayan tüm konularda `Sevkiyat_Paneli_MASTER_PROMPT.md` aynen uygulanır.
4. Bir kararın tasarımı henüz belirlenmemişse (ör. PRİM aylık arşiv ay seçicisi), tasarım uydurulmaz; açıkça belirlenmemiş olarak bırakılır.

---

## Teslimat kapsamı hakkında not

Bu paket, kullanıcının onayladığı proje şartnamesini ve son karar eklerini GitHub'a yüklenebilir biçimde bir araya getirir. Bu belgeler uygulama kaynak kodu veya çalışan PWA değildir. Uygulama kodu, bu şartnameye göre ayrıca geliştirilip test edilmelidir. Bu not, şartname paketinin yanlışlıkla bitmiş uygulama sanılmasını önlemek içindir.

## 11. Sultangazi başlangıç rota verisi

Kullanıcının başlangıç paketi olarak istediği Sultangazi rota listeleri aşağıdaki sırayla eklenir. A ve B rotaları birbirinden bağımsızdır; mağaza sırası aynen korunur.

### A ROTASI — 25 mağaza

1. MAVI MARMARA
2. AHI EVRAN
3. GÖNEN
4. ESENTEPE
5. MEVLANA
6. SANKO
7. SAĞLIK OCAĞI
8. GÖÇMENLER
9. DURAK
10. NENE HATUN
11. SELÇUKLU
12. İKLİM
13. MEKK KONUTLARI
14. DOST
15. YUNUS EMRE
16. ÇAVUŞBAŞI
17. GAZİ
18. ASLANGAZİ
19. HEYKEL
20. HUZUREVLERİ
21. ZÜBEYDE
22. SEKİZEVLER
23. KARDELEN
24. 75.YIL
25. DÖRTYOL

### B ROTASI — 21 mağaza

1. ÜÇTEPE
2. ENDER
3. GÜZELTEPE
4. EMNİYETTEPE
5. SANTRAL
6. OSMANLI PARK
7. MAREŞAL
8. ALİBEYKÖY
9. NAMIK KEMAL
10. TAŞDELEN
11. 100.YIL
12. ŞENGÜZEL
13. VEYSEL KARANİ
14. YENİ NESİL
15. FETİH
16. ALPEREN
17. YEŞİLPINAR
18. CANAN SOKAK
19. KARADENİZ
20. ZÜMRE
21. HİLAL

Mağaza adresi ve telefon bilgisi yalnızca güvenilir biçimde doğrulanabildiğinde eklenir; doğrulanamayan alanlar boş bırakılır. Bir genel merkez/çağrı merkezi numarası şube telefonu gibi gösterilmez.
