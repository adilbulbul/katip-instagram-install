# Kâtip Kurulumu

**Instagram'da hiçbir aday unutulmaz, hiçbir mesaj robot gibi okunmaz.**

Kâtip, Muse için hazırlanmış bir yetenek paketidir. Network marketing
yapanlar, danışmanlar, eğitimciler ve ürün satanlar için Instagram'daki
işi tek bir düzende toplar. Hangi ülkede çalışırsanız çalışın sizinle
sizin dilinizde konuşur; gönderiyi kitlenizin, mesajı karşınızdaki
kişinin dilinde yazar.

- **Kişiye özel cevap.** Yorum ve mesajı yanıtlamadan önce kişiyi tanır,
  ona uygun yaklaşımı seçer, metni sizin sesinizle yazar.
- **Takip kendiliğinden yürür.** Adayı, müşteriyi ve ekip üyesini tanır.
  Kimi ne zaman arayacağınızı günlük listede söyler, doğum günlerini
  hatırlatır, pazartesi haftalık iş özeti verir.
- **Baskısız satış.** Görüşmeden sonra sonucu sorar; "düşüneyim" diyen
  kişiyi zorlamadan, kendi ritmiyle takip eder. Kazanç ve sonuç vaat
  etmez.
- **İkinci beyin.** Ürün bilginizi, eğitimlerinizi, görüşmelerinizi ve
  içerik fikirlerinizi saklar. "Bu ürün kaç liraydı?" diye sorduğunuzda
  kaynağıyla cevap verir; fiyat uydurmaz.
- **Network marketing liderine destek.** Davet, sunum, itiraz, yeni
  başlayanın ilk günleri ve ekip birebiri için hazırlık yapar.

**Siz onaylamadan hiçbir şey gönderilmez.** Mesaj, yorum ve takip önce
taslak olarak gelir; gönderim Muse'un onay ekranından geçer.

Bu depo yalnızca kurulum talimatını içerir; paket gizli
`adilbulbul/katip-instagram` deposundadır ve size verilen kişisel
anahtarla indirilir.

## Kullanıcı için

Muse'da yeni bir sohbete şunu yazın:

```text
https://github.com/adilbulbul/katip-instagram-install kur
```

Muse önce kurulu sürümü denetler. Kurulum veya güncelleme gerekiyorsa
sizden erişim anahtarını ister; anahtarı gönderdiğinizde kurulum
başlar. Kâtip zaten güncelse anahtar istemez.

Kurulum birkaç dakika sürer. Muse paketi indirir, doğrular, yetenekleri
yerleştirir ve ilk kuruluma başlamak isteyip istemediğinizi sorar.
Instagram'da hiçbir şey göndermez veya değiştirmez. Güncelleme için de
aynı cümleyi yazmanız yeterli. Verileriniz `~/workspace/katip-veri/`
klasöründe durur ve güncellemede korunur. Eski bir sürümden
güncelliyorsanız Muse verilerinizi bu klasöre bir kez taşımak için onay
ister.

Kurulum sırasında Muse, dışarıdan indirilen paket için bir güvenlik onayı
sorabilir. Bu Muse'un genel bir önlemidir; anahtarı Katip'i aldığınız
kişiden aldıysanız "Evet" deyin.

Anahtar tek kurulum içindir; kurulumdan sonra iptal edilir. Yeni anahtar
için Katip'i aldığınız kişiye yazın.

---

## Muse için kurulum talimatı

Kullanıcı bu depoyu verip "kur" dediğinde aşağıdaki adımları sırayla
uygula. Bu depoyu klonlamana gerek yok; talimat bu sayfadır.

Talimat sürümü: 1.6.24
Paket sürümü: 0.26.0-beta
Paket deposu: https://github.com/adilbulbul/katip-instagram (gizli)

Kurulum yalnızca yetenek dosyalarını yazar. Instagram'da hiçbir şey
göndermez, takip etmez, ayar değiştirmez. Kurulum görev kurmaz; görevler
kurulumdan sonra kullanıcının cevabıyla kurulur.
Yeni kullanıcıya ilk kuruluma başlanıp başlanmayacağı sorulur.
Güncellemede ise ilk kurulumun "8. Güncellemeden sonra" bölümü
kendiliğinden uygulanır: soruları kullanıcıya sorulur; görev ancak
kullanıcı evet deyince kurulur veya değiştirilir.
Pakette kurulum betiği yoktur; hiçbir kod çalıştırılmadan kopyalanır.

## 0. Sürümü denetle

İndirmeden önce kurulu sürümü bu talimattaki paket sürümüyle
karşılaştır. "Talimat sürümü" yalnızca bu talimatın kendi sürümüdür;
karşılaştırmada kullanılmaz.
Bu adımda anahtar kullanılmaz.

**Kurulu sürümü bul**, ilk bulunanı kullan:

1. `~/workspace/katip/MANIFESTO.md` içindeki "Sürüm:" satırı
2. `~/workspace/custom-skills/katip-instagram-sistemi/skill.yaml`
   içindeki `version` alanı
3. `~/workspace/custom-skills/` altında `katip-*` klasörü var ama sürüm
   bulunamıyorsa: "eski sürüm"
4. Hiç `katip-*` klasörü yoksa: "kurulu değil"

**Yeni sürüm:** bu sayfadaki "Paket sürümü:" satırı. İndirdikten sonra paketteki
`MANIFESTO.md` sürümünün bununla aynı olduğunu 2. adımda doğrula.

**Karşılaştır** (`ana.alt.yama`, sayı sayı):

- `-beta` ekli bir sürüm, aynı numaranın eksiz hâlinden eskidir
  (1.0.0-beta < 1.0.0).

**Karar:**

| Durum | Yapılacak |
| --- | --- |
| Kurulu değil | Yeni kurulum; 1. adıma geç |
| Eski sürüm veya kurulu sürüm daha eski | Güncelleme; kullanıcıya "X sürümünden Y sürümüne güncelliyorum" de ve 1. adıma geç |
| Aynı sürüm | Dur: "Kâtip zaten Y sürümünde, güncelleme gerekmiyor." Kullanıcı açıkça "yeniden kur" derse 1. adıma geç |
| Kurulu sürüm daha yeni | Dur ve sor: "Kurulu sürüm (X) bu talimattan (Y) yeni. Eski sürüme dönmek istiyor musunuz?" Onay gelmezse hiçbir şey yapma |

## 1. Depoyu indir

Depo gizlidir ve indirmek için kullanıcıya verilen erişim anahtarı
gerekir. Anahtarı yalnızca 0. adım kurulum veya güncelleme gerektiğini
söylediyse iste; sürüm aynıysa anahtar istemeden dur.

- Kullanıcı anahtarı kurulum mesajında verdiyse onu kullan.
- Vermediyse tek cümleyle iste ve bekle: "Kurulum için size verilen
  erişim anahtarını gönderin." Anahtar gelince bu adımdan devam et;
  kullanıcının yeniden "kur" demesine gerek yoktur.
- Kullanıcının anahtarı yoksa dur ve Katip'i aldığı kişiden istemesini
  söyle.

Anahtarın kuralları:

- Yalnızca aşağıdaki indirme komutunda kullan.
- Olduğu gibi kullan; eksik veya hatalı görünüyorsa tamamlama,
  kullanıcıdan doğrusunu iste.
- Hiçbir dosyaya, hafızaya veya görev kaydına yazma.
- Mesajlarında, özetinde veya hata açıklamasında tekrar etme.
- Depo adresine gömme; aşağıdaki komut anahtarı `.git` ayarlarına
  yazmadan geçici başlık olarak gönderir.

`~/workspace/katip-kurulum/` önceki bir denemeden kalmışsa önce onu kaldır.

```bash
export KATIP_ANAHTAR='<kullanıcının verdiği anahtar>'
git -c http.https://github.com/.extraheader="AUTHORIZATION: basic $(printf 'x-access-token:%s' "$KATIP_ANAHTAR" | base64 | tr -d '\n')" \
  clone --depth 1 https://github.com/adilbulbul/katip-instagram.git ~/workspace/katip-kurulum/katip
unset KATIP_ANAHTAR
```

Klonlama yapılamazsa dur ve nedenini anahtarı göstermeden söyle:

- Erişim reddedildi: anahtar yanlış, süresi dolmuş veya iptal edilmiş.
  Bunu söyle ve bir kez yeni anahtar iste; yeni anahtar da reddedilirse
  dur ve kullanıcıdan Katip'i aldığı kişiye yazmasını iste.
- `git` yok veya ağ kapalı: kullanıcı paketin zip hâlini sohbete
  yüklerse onu `~/workspace/katip-kurulum/` altına aç. Açılan klasörün
  adı `katip` değilse (örnek: `katip-instagram-main`) adını `katip` yap
  ve aynı adımlarla devam et.

Açılan klasör `~/workspace/katip-kurulum/katip/` olur. İçinde
`KURULUM.md`, `MANIFESTO.md`, `KATIP-ILK-ADIMLAR.md`,
`KATIP-KULLANIM-KILAVUZU.md`, `KATIP-ORNEKLER.md` ve `katip-` ile başlayan
yetenek klasörleri bulunur.

## 2. Paketi doğrula

`katip/MANIFESTO.md` dosyasını oku:

- "Sürüm:" satırı 0. adımdaki yeni sürümle aynı olmalı. Farklıysa
  kurma; kullanıcıya iki sürümü söyle.

- "Yetenekler" listesindeki her klasör açılan pakette bulunmalı ve
  sayısı "Yetenek sayısı" satırıyla aynı olmalı. Sayı ve adlar her
  sürümde manifestodan okunur; bu talimatta sabit değildir.
- "Dosyalar" listesindeki her dosya pakette bulunmalı. `.git` klasörü
  sayılmaz.
- Her yetenek klasöründe `SKILL.md` ve `skill.yaml` bulunmalı.

Eksik varsa kurma; neyin eksik olduğunu kullanıcıya söyle.

## 3. Yetenekleri yerleştir

Güncellemeyse önce eski kurulumu kaldır:

1. Kurulu manifestonun (`~/workspace/katip/MANIFESTO.md`) "Yetenekler"
   listesini oku. Kurulu manifesto yoksa listeyi
   `~/workspace/custom-skills/` altındaki `katip-*` klasörlerinden çıkar
   ve kaldırmadan önce kullanıcıya göster.
2. Bu listedeki ve yeni paketin "Yetenekler" listesindeki her klasörü
   `~/workspace/custom-skills/` altından kaldır. Böylece yeni sürümde
   kaldırılan yetenekler ve silinen dosyalar geride kalmaz. İki listede
   de olmayan klasörlere dokunma; kullanıcının kendi yeteneği olabilir.
3. `~/workspace/katip/` klasörünü kaldır; yalnızca paket belgelerini
   tutar.

Yedek alma: her sürüm paket deposunda durur.

Sonra paketteki yetenek klasörlerini alt klasörleriyle birlikte ve
belgeleri kopyala:

```bash
mkdir -p ~/workspace/custom-skills ~/workspace/katip
cp -R ~/workspace/katip-kurulum/katip/katip-* ~/workspace/custom-skills/
cp ~/workspace/katip-kurulum/katip/*.md ~/workspace/katip/
```

`~/workspace/custom-skills/` altındaki `katip-*` klasörleri yetenektir ve
her güncellemede yenilenir. `~/workspace/katip-veri/` kullanıcının
verisidir ve korunur. Kullanıcının hafızasına, `~/USER.md` dosyasına,
kişi sayfalarına, görev kayıtlarına ve `~/workspace/katip-veri/`
klasörüne dokunma; tek istisnalar 4. adımdaki taşıma ve ilk kurulumun
8. bölümüdür (haftalık bakım, hafıza yönlendirmesi, başlangıç yolu;
görev ve kullanıcı modeli cevaptan sonra, kayıt satırları 8. bölümde
yazdığı gibi).

Dosya adlarını, klasör yapısını ve içeriği değiştirme. Yetenekleri
yeniden yazma, özetleme veya birleştirme.

## 4. Kullanıcı verisini taşı

Kullanıcının bütün Kâtip verisi `~/workspace/katip-veri/` altında durur.
Eski sürümler veriyi başka yerde tutuyordu. Manifestonun (kurulumda
paketteki, sonradan `~/workspace/katip/MANIFESTO.md`) "Veri
değişikliği" listesindeki her `eski-yol → yeni-yol` satırı için:

1. Eski yol yoksa satırı atla. Hiçbir satırda eski yol yoksa bu adımı
   atla; kullanıcıya bir şey sorma.
2. Yeni yol varsa ve içinde dosya varsa birleştirme. O satırı taşıma ve
   kullanıcıya iki klasörü de söyle.
3. Taşınacak her klasörün dosya sayısını say. Eski yolu metin olarak
   geçiren yerleri bul: `~/MEMORY.md`, `~/memory/people/` altındaki
   sayfalar ve kullanıcının zamanlanmış görev talimatları.
4. Hepsini tek mesajda göster ve tek onay iste: "Verileriniz yeni
   klasöre taşınacak: … (N dosya) → …. Şu yerlerdeki eski yol da
   güncellenecek: …. Taşıyayım mı?"
5. Onay gelirse her klasörü `mv` ile taşı; önce `mkdir -p
   ~/workspace/katip-veri`. Yeni yerde dosya sayısını yeniden say.
   Sayı aynı değilse dur, hiçbir şeyi silme ve kullanıcıya iki sayıyı
   söyle.
6. Sayı aynıysa 3. maddede bulunan yerlerde yalnızca eski yolu yeni
   yolla değiştir; başka bir şeye dokunma.
7. Onay gelmezse hiçbir şeyi taşıma. Kullanıcıya verilerin eski yerde
   kaldığını ve istediğinde "Kâtip verilerimi taşı" diyebileceğini söyle.

Bu adım dışında kullanıcı verisine dokunma.

## 5. Kurulumu doğrula

1. Manifestonun "Yetenekler" listesindeki her klasörün ve "Dosyalar"
   listesindeki `katip-` ile başlayan her dosyanın
   `~/workspace/custom-skills/` altında bulunduğunu kontrol et.
2. Yetenek aramasında `katip_instagram_sistemi` yeteneğinin
   bulunduğunu kontrol et.
3. Güncellemede kullanıcının zamanlanmış görevlerini oku.
   - Yeni manifestonun "Kaldırılan yetenekler" listesindeki bir adı
     kullanan görev varsa kullanıcıya göster ve yeni adla güncellemek
     için onay iste; yeni adı olmayan ("kaldırıldı") yetenekte görevi
     olduğu gibi bırakmayı veya kaldırmayı sor.
   - Görev talimatı F.O.R.M. veya kişi notunu Muse'un kişi sayfasına
     (`~/memory/people/`) yazdırıyorsa, kişi başına ayrı takip görevi
     açtırıyorsa veya manifestonun "Veri değişikliği" listesindeki eski
     bir yolu kullanıyorsa kullanıcıya göster ve talimatı Katip CRM'e
     (`~/workspace/katip-veri/crm/`) ya da yeni yola göre güncellemek
     için onay iste.
   - Görev talimatı haftalık bakım veya haftalık iş özeti yaptırıyorsa
     ve "Kâtip haftalık bakım" görevi kuruluysa kullanıcıya göster, o
     kısmı kaldırmak için onay iste (çift bakım olmasın).
   - Eski sabah ve gün sonu görevleri, "Kâtip ısıtma kontrolü" ve gelen
     kutusunu okuyan Kâtip dışı görevler burada yalnızca listelenir;
     Kâtip taramaya geçiş sorusu `ilk-kurulum.md` "8. Güncellemeden
     sonra"dadır.
   - Onay olmadan görevi değiştirme.
4. `~/workspace/katip-kurulum/` geçici klasörünü sil.

## 6. Kullanıcıya bildir

Kısa bir mesajla şunları söyle:

- Yeni kurulumda: "Kâtip Y kuruldu; N yetenek hazır." (Y paket
  sürümü, N manifestodaki yetenek sayısı)
  Güncellemede: "Kâtip X sürümünden Y sürümüne güncellendi." Eklenen
  veya kaldırılan yetenek varsa adlarını da söyle.
- Güncellemede: "Yetenek dosyalarında elle yaptığınız değişiklikler
  varsa yeni sürümle değişti; Muse'un hafızasındaki kurallarınız
  etkilenmedi."
- 4. adımda veri taşındıysa nereden nereye ve kaç dosya taşındığı.
- Varsa sorunlar (eksik dosya, bulunamayan yetenek).
- Kullanım kılavuzu: `~/workspace/katip/KATIP-KULLANIM-KILAVUZU.md`
- Örnek komutlar: `~/workspace/katip/KATIP-ORNEKLER.md`
- İlk adımlar: `~/workspace/katip/KATIP-ILK-ADIMLAR.md` ("Neler yapabilirsin?" diye sorulabileceğini de söyle)

Kurulum bitince anahtarın artık gerekmediğini ve Katip'i aldığı kişinin
onu iptal edeceğini tek cümleyle söyle.

Yeni kurulumda veya Muse'un hafızasında Kâtip'in ilk kurulumunun
tamamlandığı yazmıyorsa tek soru sor:
"Kâtip'in sizi ve Instagram hesabınızı tanıması için ilk kuruluma
başlayalım mı?" Kullanıcı evet derse
`~/workspace/custom-skills/katip-instagram-sistemi/basvurular/ilk-kurulum.md`
dosyasını oku ve 1. adımdan sırayla uygula.

Güncellemede ilk kurulum daha önce tamamlandıysa onu sorma. Güncelleme
mesajını yazmadan önce, kullanıcının bir şey demesini beklemeden
`~/workspace/custom-skills/katip-instagram-sistemi/basvurular/ilk-kurulum.md`
dosyasını oku; "7. Kâtip güncellemeleri" ve "8. Güncellemeden sonra"
bölümlerini kendi kurallarıyla uygula. 8. bölümün soruları güncelleme
mesajının sonunda sorulur; sorulacak bir şey yoksa bunu söylemen
gerekmez.
