# Ece Flovers (Çiçekçi Sitesi): Devir Teslim

Son güncelleme: 2 Ocak 2027. Bu dosya, bilgisayar sıfırlansa bile işe buradan devam edilebilsin diye yazıldı. Tahminler "tahmin", bulunamayan bilgiler "bilinmiyor" diye belirtildi.

## 1. Özet

| | |
|---|---|
| Ne | İstanbul Nişantaşı'ndaki çiçek atölyesi Ece Flovers'ın tanıtım ve sipariş sitesi. İlk commit'te adı "demo sitesi" |
| Yayın adresi | https://orkuntarlaci.github.io/ece-flovers/ |
| Yönetim paneli | https://orkuntarlaci.github.io/ece-flovers/admin.html |
| Depo | https://github.com/OrkunTarlaci/ece-flovers (herkese açık, dal: `main`) |
| Yayınlama | GitHub Pages; `main`e gönderilen her şey kendiliğinden yayına girer |
| Yerel klasör | `/mnt/SSD/001 - Tüm Yaptıklarım/001 - Web Sitelerim/002 - Çiçekçi Sitesi` |
| Son commit | `1895eed`, 2 Ocak 2027 |
| Durum | Site yayında. `1895eed` (müzik düzeltmesi) yerelde commit'lendi, GitHub girişi olmadığı için push bekliyor; `git status` ile kontrol edin |

Site statiktir: sunucu, veritabanı, üyelik ve çevrimiçi ödeme yoktur. Siparişler WhatsApp mesajı olarak gelir (0552 387 52 72).

## 2. Site ne yapıyor

**Ana sayfa (`index.html`)**
- Açılış videosu ve arka plan müziği. Müzik ilk dokunuşta başlar, yalnızca video ekrandayken çalar.
- Ürün koleksiyonu: kategori, arama, fotoğraf galerisi, süreli indirim.
- "Kendi buketini tasarla": çiçek, kâğıt rengi, ekstra ve not seçilir; 3D görünümlü buket canlı çizilir. Seçimler ve teslimat bilgisi WhatsApp mesajına dönüşür.
- Sipariş adımları, kurumsal, hakkımızda, SSS ve iletişim bölümleri.
- Her siparişe 13 karakterlik kod eklenir (zaman, tutar ve tür içerir). Panel bu kodu doğrular.
- Basit bot koruması vardır: "çiçek olanı seç" sorusu ve deneme sınırı.

**Yönetim paneli (`admin.html`)**
- Sekmeler: Ürünler, Çiçek Fiyatları, Ekstralar, Sipariş Doğrula, Ayarlar (işçilik ücreti, toplu zam, indirimler, kullanılmayan fotoğraf temizliği).
- Giriş şifresi, bu depoya "Contents: Read and write" izni olan bir GitHub erişim anahtarıdır. Anahtar depoda yoktur. Kimde, nerede saklandığı ve ne zaman biteceği **bilinmiyor**. Kaybolursa kullanıcı GitHub'dan yenisini kendisi oluşturur.
- "Kaydet ve Yayınla", `urunler.json` ile fotoğrafları doğrudan GitHub'a commit'ler. Bu yüzden yerelde çalışmadan önce **mutlaka `git fetch`** yapılmalı.

**`urunler.json` şu an:** 7 ürün, 26 çiçek, 4 ekstra (çikolata 250 ₺, ayıcık 180 ₺, balon 50 ₺, cam vazo 150 ₺), ambalaj ve işçilik ücreti 120 ₺. Etkin ürün indirimi yok.

## 3. Klasör yapısı

| Yol | Görevi |
|---|---|
| `index.html` | Sitenin tamamı (HTML, CSS ve JavaScript tek dosyada) |
| `admin.html` | Yönetim paneli |
| `urunler.json` | Ürünler, çiçekler, ekstralar, fiyatlar |
| `image/` | Ürün fotoğrafları ve logo. Panel yenilerini `image/urunler` ve `image/ekstralar` altına koyar |
| `video/` | Açılış videoları (masaüstü ve mobil), poster görselleri, `arka-muzik.m4a` |
| `assets/site.css`, `assets/icons.js` | **Otomatik üretilir, elle düzenlenmez** (`npm run build`) |
| `assets/cicek-kutuphane.js` | Paneldeki hazır çiçek listesi; **otomatik üretilir** (`uret.mjs`) |
| `assets/cicek3d.js` | 3D çiçek animasyonlarını oynatan kod. İçindeki görsel listesini de üretim aracı günceller |
| `assets/cicek3d/` | Hazır 3D kareler: 2708 dosya, yaklaşık 160 MB |
| `tools/build-assets.mjs` | CSS ve ikon derlemesi; `?v=` önbellek damgalarını da yeniler |
| `tools/cicek3d/` | 3D çiçeklerin modelleri ve üretim araçları. Kılavuzu: `tools/cicek3d/OKU.md` |
| `tools/validate-catalog.py` | `urunler.json` çiçek denetimi |
| `tools/import-flower-models.py` | Hazır çiçekleri kataloğa aktarır (**uyarı: bölüm 7**) |
| `tailwind.config.cjs`, `tools/tailwind.css` | Renkler, yazı tipleri, Tailwind girişi |
| `.github/workflows/build-assets.yml` | `index.html` veya derleme dosyaları değişince GitHub'da derler, fark varsa kendisi commit atar |
| `robots.txt`, `sitemap.xml` | Arama motorları |

**3D çiçek dosyaları (`tools/cicek3d/`)**
- `liste.mjs`: çiçek ve renk listesi. Yeni çiçek için buraya bir satır eklenir.
- `cicekler.js`: ilk modeller, kâğıt ve kurdele. `turler.js`: diğer türler. `vazo.js`: cam vazo.
- `motor.js`: görüntüleme. `three.js`: Three.js r164.
- `uret.mjs`: bütün görselleri üretir. `ambalaj.mjs`: kâğıt, kurdele ve vazo. `dene.mjs`: tek model önizleme. `cek.mjs`: Chrome'u açıp kare alan ortak kod.
- `uretilen.json`: üretilenlerin kaydı. **Silinirse her şey baştan üretilir.**

## 4. Baştan bugüne yapılanlar

30 Aralık 2026 öncesinin git geçmişi yok; site depoya hazır halde tek commit olarak girmiş. Öncesi **bilinmiyor**. Koddaki "Ebru Çiçek" izleri (bölüm 7), sitenin o adlı daha eski bir siteden uyarlandığını düşündürüyor (tahmin).

| Tarih | Commit | Yapılan |
|---|---|---|
| 30 Ara 2026 | `f602726` | Ece Flovers demo sitesi: site, panel, 3D çiçekler, araçlar |
| 30 Ara | `b29f2e2` | Telefonda açılış yazılarının alt satırları artık gizlenmiyor |
| 30 Ara | `4b10d7a` | Cam vazo seçilince buket vazoya konuyor; kurdele yeniden yapıldı |
| 30 Ara | `eabd843` | Buket adımları bilgisayarda sabit boyda; video durdurma düğmesi kaldırıldı |
| 30 Ara | `fc983a4` | Buket boş başlıyor: yalnızca yeşillik var, çiçekleri müşteri seçiyor |
| 30 Ara | `28d21ba` | Çok dallı bukette türler karışmıyor, düğmeler kaymıyor; başlangıç buketine lavanta eklendi |
| 30 Ara | `5b406d0` | Çiçek eklendikçe diğerleri küçülmüyor |
| 30 Ara | `2cec6c5` | Buket kâğıdı rengi kayarak ve yumuşak ışıkla değişiyor |
| 31 Ara | `0772575` | Açılış videosuna bahçe sesi eklendi |
| 31 Ara | `84aeb0d` | Kuş sesi yerine çok hafif piyano ve fon müziği |
| 31 Ara | `d2722e3` | Müzik düğmesi kaldırıldı, müzik sürekli dönüyor |
| 31 Ara | `0eefeac` | Müzik yalnızca video ekrandayken çalıyor, aşağı inince yavaşça susuyor |
| 2 Oca 2027 | `1895eed` | Müzik sayfa açılırken indirilip hazırlanıyor, kaydın sessiz başı atlanıyor; ilk dokunuştan sonra yaklaşık 2,5 yerine 0,6 saniyede duyuluyor |
| 1-2 Oca 2027 | commit yok | Klasörler yeniden adlandırılıp bugünkü yola taşındı, her site için ayrı Claude oturumu açıldı, GitHub'a gönderme kuralı kondu ve bu dosya yazıldı |

Bu commit'lerdeki tercihler (müzik ve video düğmelerinin olmaması, buketin boş başlaması) bilerek yapılmıştır; sorulmadan geri alınmamalı.

Müzik kaynakları: "First Light Particles" (Yoiyami, OpenGameArt, CC0) ve "Birdsong mild sunny day" (stephan, pdsounds.org, kamu malı). Açılış videosunun ve ürün fotoğraflarının kaynağı ile kullanım hakkı **bilinmiyor**.

Bu klasör için kayıtlı `.claude` notu yok.

## 5. Git durumu ve commit edilmemiş değişiklikler

2 Ocak 2027'de `main`, `origin/main`in 1 commit önündeydi (`1895eed`, push bekliyor). Başka dal veya stash yok.

`git status` 15 dosyayı değişmiş gösteriyor:

```
.github/workflows/build-assets.yml   .gitignore   tailwind.config.cjs   urunler.json
assets/cicek3d.js
tools/build-assets.mjs   tools/tailwind.css
tools/import-flower-models.py   tools/validate-catalog.py
tools/cicek3d/: cicekler.js  index.html  liste.mjs  motor.js  three.js  turler.js
```

**Bunların hiçbirinde içerik değişikliği yok; fark yalnızca satır sonlarında.** Yereldeki dosyalar Windows satır sonu (CRLF) kullanıyor (`tools/build-assets.mjs` ve `tools/cicek3d/index.html` karışık), depodakiler LF. `git diff` bu yüzden 1730 satır eklenmiş, 1730 satır silinmiş gösteriyor. 15 dosyanın her biri, satır sonu işaretleri çıkarılınca son commit'teki haliyle birebir aynı çıktı. Yani:

- `urunler.json` içinde gönderilmemiş ürün, çiçek veya fiyat değişikliği **yok**.
- 3D çiçek dosyalarında yarım kalmış veya yeni model **yok**.
- Bilgisayar sıfırlanırsa bu farklar yüzünden kaybolacak bir iş **yok**; içerik GitHub'da. (Bu `DEVIR-TESLIM.md` hariç: o yalnızca yerelde.)

Önceki bir oturum kullanıcıya "gönderilmemiş değişiklikler var, yayında görünmez" demişti; bu yanlıştı.

Nedeni (tahmin): dosyalar Windows'ta düzenlenmiş, sonra klasör Linux'a (CachyOS) kopyalanmış.

Yeniden doğrulama (çıktı boşsa içerik farkı yoktur):

```bash
git diff --ignore-cr-at-eol
```

Kullanıcı onaylarsa, yukarıdaki komut **boş çıktı verdiği sürece** aşağıdaki komut listeyi temizler. O sırada gerçek bir değişiklik varsa onu da siler:

```bash
git restore .
```

**Dikkat:** Bu 15 dosyadan birini düzenlerken dosyayı LF satır sonuna getirin; yoksa commit'te bütün dosya değişmiş görünür. `git add .` kullanmayın, dosyaları tek tek ekleyin.

## 6. Sıfırdan kurulum, çalıştırma ve yayınlama

**Gerekenler:** Git ve Node.js 20 veya üstü. Denetim betikleri için Python 3. Yalnızca 3D görsel üretimi için Google Chrome ve ekran kartı.

**1. Depoyu indir**

```bash
git clone https://github.com/OrkunTarlaci/ece-flovers.git
```

**2. Yerelde çalıştır** (klasörün içinde; sonra http://localhost:8000 açılır). Dosyayı çift tıklayarak açmak yetmez, `urunler.json` yüklenmez.

```bash
python3 -m http.server 8000
```

**3. Derle.** Yalnızca `index.html`e yeni Tailwind sınıfı veya ikon eklenince ya da `tailwind.config.cjs` veya `assets/cicek3d.js` değişince gerekir.

```bash
npm ci
```

```bash
npm run build
```

2 Ocak 2027'de temiz bir klonda denendi (Node 26): derleme başarılı, depodaki dosyalarla hiç fark çıkmadı, yerel sunucu siteyi açtı.

**4. Ürün dosyasını denetle** (son sonuç: "26 çiçek, Katalog geçerli"; yalnızca çiçekleri denetler, bir GitHub işi bunu çalıştırmaz)

```bash
python3 tools/validate-catalog.py
```

**5. Yayınla.** Önce `git fetch`; geride kalınmışsa önce uzaktaki değişiklikler alınır. Sonra yalnızca o işin dosyaları eklenir:

```bash
git fetch
```

```bash
git add index.html assets/site.css assets/icons.js
```

```bash
git commit -m "Yapılan işin kısa Türkçe açıklaması"
```

```bash
git push origin main
```

GitHub Pages birkaç dakika içinde yayınlar. `index.html` değiştiyse GitHub Actions da derler ve gerekirse ayrıca commit atar; bu yüzden sonraki işten önce yine `git fetch` gerekir. Sonuç deponun **Actions** sekmesinde görünür. 31 Aralık'taki son derleme ve yayın başarılıydı.

**GitHub girişi:** Terminalde GitHub girişi kurulu değil (`gh` yok, kayıtlı git kimlik aracı yok); `git push` bu yüzden girişte takılıyor (2 Ocak 2027'de denendi). GitHub Desktop yüklü; commit'ten sonra orada "Push origin" düğmesine basılır. Sıfırlanan bilgisayarda GitHub Desktop yeniden kurulup giriş yapılmalı.

**6. 3D görselleri yeniden üret** (yalnızca yeni çiçek, renk, kâğıt veya vazo gerekince)

```bash
node tools/cicek3d/uret.mjs
```

Kâğıt, kurdele veya vazo değiştiyse önce `node tools/cicek3d/ambalaj.mjs`, ardından `node tools/cicek3d/uret.mjs liste`. Sonunda `npm run build`. Ayrıntı: `tools/cicek3d/OKU.md`. Linux sorunu için bölüm 7'ye bakın.

## 7. Bilinen sorunlar ve yarım işler

**Gerçek kullanımdan önce bakılması gerekenler**
- **"Ebru Çiçek" kalıntıları:** E-posta hâlâ `merhaba@ebrucicekcilik.com.tr` (`index.html` içinde altbilgide ve arama motoru verisinde). Yedek açılış videosunun adresi de `Ebru_cicek.mp4` adlı Cloudinary dosyası. Doğru e-posta **bilinmiyor**.
- **İşletme bilgileri:** Adres (Teşvikiye Mah. Atiye Sok. No:14/A Nişantaşı), telefon, çalışma saatleri (her gün 08:30-21:00) ve fiyatların gerçek mi örnek mi olduğu **bilinmiyor**.
- **Yasal sayfalar yok:** Altbilgideki Gizlilik Politikası, Mesafeli Satış Sözleşmesi ve Teslimat Koşulları yalnızca yazı; sayfaları hazırlanmamış.
- **Sosyal medya yok:** Hesap adresleri bilinmediği için eklenmemiş. Nasıl ekleneceği `index.html` altbilgisinde yorum olarak yazılı.

**Teknik**
- **Sipariş kodu kesin kanıt değildir:** İmza anahtarı herkese açık site kodunda durduğu için bilen biri geçerli kod üretebilir. Ödeme ve tutar ayrıca teyit edilmeli. Anahtar değiştirilirse `index.html` ve `admin.html` içinde aynı olmalı; eski kodlar doğrulanmaz olur.
- **3D üretim Windows'a göre yazılmış:** `cek.mjs` varsayılan olarak Windows'taki Chrome'u ve `d3d11` ekran kartı seçeneğini kullanır. Chrome yolu `CHROME` ortam değişkeniyle verilebilir; `d3d11` kısmının da Linux için değişmesi gerekir (tahmin, denenmedi). Bu bilgisayarda `google-chrome-stable` ve `chromium` komutları bulunamadı.
- **`import-flower-models.py --apply` çalıştırılmamalı:** Kataloğa 132 çiçek ekler, 26'yı 158'e çıkarır. Liste panelde bilerek yaklaşık 25 çiçeğe indirilmiş. Betik `--apply` olmadan yalnızca listeler.
- **Eksik yedek görseller:** Hakkımızda bölümünde yedek olarak gösterilen `image/cicek3.png` ve `image/cicek5.png` depoda yok. Asıl fotoğraflar yerinde olduğundan şu an görünür bir etkisi yok.
- **Büyük depo:** `assets/` yaklaşık 161 MB. Görselleri topluca yeniden üretmek git geçmişini hızla büyütür.
- **npm uyarıları:** `npm ci` güvenlik uyarısı gösteriyor. Paketler yalnızca derlemede kullanılıyor; `npm audit fix` denenmedi.
- Dosya adları alt çizgiyle başlamamalı; `OKU.md`ye göre GitHub Pages bunları yayınlamaz.

Devam eden, yarım bırakılmış bir geliştirme yok. Site bu belge için tarayıcıda baştan sona denenmedi; yalnızca sayfaların açıldığı ve derlemenin çalıştığı kontrol edildi.

## 8. Sıradaki adımlar

Kullanıcının verdiği bekleyen bir geliştirme isteği yok. Aşağıdakiler öneridir, kullanıcının onayıyla yapılır:

1. Bu dosyanın nerede saklanacağına karar ver (aşağıdaki nota bak).
2. 15 dosyadaki satır sonu farkını temizle (bölüm 5).
3. Doğru e-postayı, işletme bilgilerini ve sosyal medya hesaplarını kullanıcıdan alıp güncelle.
4. Yasal sayfaların metinlerini hazırlat ve ekle.
5. Yedek videoyu değiştir ya da kaldır.
6. Özel alan adı istenirse GitHub Pages'e bağla. `index.html` ve `robots.txt` ile `sitemap.xml` içindeki adresler de değişmeli. Böyle bir plan olup olmadığı **bilinmiyor**.

> **Bu dosya henüz GitHub'da değil.** Depo herkese açık ve Pages depodaki dosyaları yayınlar; gönderilirse herkes okuyabilir. Kararı kullanıcı verecek. Yalnızca bu klasörde durursa disk silindiğinde kaybolur; bilgisayar sıfırlanmadan önce USB bellek, bulut veya özel bir depoya kopyalanmalı.

## 9. Kullanıcının kalıcı kuralları

- Kullanıcıyla **Türkçe** konuşulur.
- Her sitenin ayrı oturumu vardır; bu klasörün oturumu yalnızca bu siteyle ilgilenir.
- Kullanıcı bir geliştirme istediğinde iş bitip kontrol edilince **yalnızca o işin değişiklikleri** commit'lenir ve `origin main`e gönderilir. Önce `git fetch` yapılır. **Force push yapılmaz.**
- Push girişte takılırsa commit yerelde bırakılır; kullanıcıdan GitHub Desktop'ta "Push origin"e basması veya kendisinin giriş yapması istenir.
- Şifre, token veya anahtar istenmez, girilmez, dosyalara yazılmaz.
- Önceden kalma commit edilmemiş değişiklikler (bölüm 5) kullanıcıya sorulmadan commit'lenmez ve silinmez.
- Bu dosya kullanıcı karar vermeden commit'lenmez veya gönderilmez.
