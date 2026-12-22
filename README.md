# Kâtip Kurulumu

Kâtip, Muse için Türkçe bir Instagram, yazım, CRM ve wiki yetenek paketidir.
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
aynı cümleyi yazmanız yeterli.

Kurulum sırasında Muse, dışarıdan indirilen paket için bir güvenlik onayı
sorabilir. Bu Muse'un genel bir önlemidir; anahtarı Katip'i aldığınız
kişiden aldıysanız "Evet" deyin.

Anahtar tek kurulum içindir; kurulumdan sonra iptal edilir. Yeni anahtar
için Katip'i aldığınız kişiye yazın.

---

## Muse için kurulum talimatı

Kullanıcı bu depoyu verip "kur" dediğinde aşağıdaki adımları sırayla
uygula. Bu depoyu klonlamana gerek yok; talimat bu sayfadır.

Talimat sürümü: 1.5.0
Paket sürümü: 0.14.0-beta
Paket deposu: https://github.com/adilbulbul/katip-instagram (gizli)

Kurulum yalnızca yetenek dosyalarını yazar. Instagram'da hiçbir şey
göndermez, takip etmez, ayar değiştirmez ve zamanlanmış görev kurmaz.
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
`KURULUM.md`, `MANIFESTO.md`, `KATIP-KULLANIM-KILAVUZU.md`,
`KATIP-ORNEKLER.md` ve `katip-` ile başlayan yetenek klasörleri bulunur.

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

Kullanıcının hafızasına, `~/USER.md` dosyasına, kişi sayfalarına, görev
kayıtlarına, `~/workspace/katip-instagram-sistemi/` altındaki defter ve
kayıtlara ve `~/workspace/katip-wiki/` klasörüne dokunma. Bunlar kullanıcının verisidir; paket bunları
değiştirmez.

Dosya adlarını, klasör yapısını ve içeriği değiştirme. Yetenekleri
yeniden yazma, özetleme veya birleştirme.

## 4. Kurulumu doğrula

1. Manifestonun "Yetenekler" listesindeki her klasörün ve "Dosyalar"
   listesindeki `katip-` ile başlayan her dosyanın
   `~/workspace/custom-skills/` altında bulunduğunu kontrol et.
2. Yetenek aramasında `katip_instagram_sistemi` yeteneğinin
   bulunduğunu kontrol et.
3. Güncellemede yeni manifestoda "Kaldırılan yetenekler" listesi doluysa
   kullanıcının zamanlanmış görevlerini oku. Kaldırılan bir yeteneğin
   adını kullanan görev varsa kullanıcıya göster ve yeni adla
   güncellemek için onay iste. Onay olmadan görevi değiştirme.
4. `~/workspace/katip-kurulum/` geçici klasörünü sil.

## 5. Kullanıcıya bildir

Kısa bir mesajla şunları söyle:

- Yeni kurulumda: "Kâtip Y kuruldu; N yetenek hazır." (Y paket
  sürümü, N manifestodaki yetenek sayısı)
  Güncellemede: "Kâtip X sürümünden Y sürümüne güncellendi." Eklenen
  veya kaldırılan yetenek varsa adlarını da söyle.
- Güncellemede: "Yetenek dosyalarında elle yaptığınız değişiklikler
  varsa yeni sürümle değişti; Muse'un hafızasındaki kurallarınız
  etkilenmedi."
- Varsa sorunlar (eksik dosya, bulunamayan yetenek).
- Kullanım kılavuzu: `~/workspace/katip/KATIP-KULLANIM-KILAVUZU.md`
- Örnek komutlar: `~/workspace/katip/KATIP-ORNEKLER.md`

Kurulum bitince anahtarın artık gerekmediğini ve Katip'i aldığı kişinin
onu iptal edeceğini tek cümleyle söyle.

Yeni kurulumda veya Muse'un hafızasında Kâtip'in ilk kurulumunun
tamamlandığı yazmıyorsa tek soru sor:
"Kâtip'in sizi ve Instagram hesabınızı tanıması için ilk kuruluma
başlayalım mı?" Kullanıcı evet derse `katip-instagram-sistemi`
yeteneğinin "İlk kurulum" bölümünü 1. adımdan sırayla uygula.

Güncellemede ilk kurulum daha önce tamamlandıysa onu sorma. Yalnızca
"İlk kurulum" bölümünün 7. adımını (Kâtip güncellemeleri) kendi
kurallarıyla uygula.
