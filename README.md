# Kâtip Kurulumu

Kâtip, Muse için Türkçe bir Instagram, yazım ve CRM yetenek paketidir.
Bu depo yalnızca kurulum talimatını içerir; paket gizli
`adilbulbul/katip-instagram` deposundadır ve size verilen kişisel
anahtarla indirilir.

## Kullanıcı için

Muse'da yeni bir sohbete şunu yazın:

```text
https://github.com/adilbulbul/katip-instagram-install kur. Anahtarım: <size verilen anahtar>
```

Kurulum birkaç dakika sürer. Muse paketi indirir, doğrular, yetenekleri
yerleştirir ve ilk kuruluma başlamak isteyip istemediğinizi sorar.
Instagram'da hiçbir şey göndermez veya değiştirmez. Katip zaten kuruluysa
aynı cümle güncelleme yapar.

Anahtar tek kurulum içindir; kurulumdan sonra iptal edilir. Yeni anahtar
için Katip'i aldığınız kişiye yazın.

---

## Muse için kurulum talimatı

Kullanıcı bu depoyu verip "kur" dediğinde aşağıdaki adımları sırayla
uygula. Bu depoyu klonlamana gerek yok; talimat bu sayfadır.

Talimat sürümü: 1.1.0
Paket sürümü: 0.11.1-beta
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
  (0.11.1-beta < 0.11.0).

**Karar:**

| Durum | Yapılacak |
| --- | --- |
| Kurulu değil | Yeni kurulum; 1. adıma geç |
| Eski sürüm veya kurulu sürüm daha eski | Güncelleme; kullanıcıya "X sürümünden Y sürümüne güncelliyorum" de ve 1. adıma geç |
| Aynı sürüm | Dur: "Kâtip zaten Y sürümünde, güncelleme gerekmiyor." Kullanıcı açıkça "yeniden kur" derse 1. adıma geç |
| Kurulu sürüm daha yeni | Dur ve sor: "Kurulu sürüm (X) bu talimattan (Y) yeni. Eski sürüme dönmek istiyor musunuz?" Onay gelmezse hiçbir şey yapma |

## 1. Depoyu indir

Depo gizlidir. Kullanıcı kurulum mesajında kendisine verilen erişim
anahtarını yazar (örnek: "... kur. Anahtarım: github_pat_..."). Anahtar
yoksa dur ve kullanıcıdan Katip'i aldığı kişiden anahtar istemesini söyle.

Anahtarın kuralları:

- Yalnızca aşağıdaki indirme komutunda kullan.
- Olduğu gibi kullan; eksik veya hatalı görünüyorsa tamamlama,
  kullanıcıdan doğrusunu iste.
- Hiçbir dosyaya, hafızaya, görev kaydına veya kullanıcı modeline yazma.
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

- Erişim reddedildi: anahtar yanlış, süresi dolmuş veya iptal edilmiş;
  kullanıcı yeni anahtar istemeli.
- `git` yok veya ağ kapalı: kullanıcı paketin zip hâlini sohbete
  yüklerse onu `~/workspace/katip-kurulum/` altına aç. Açılan klasörün
  adı `katip` değilse (örnek: `katip-instagram-main`) adını `katip` yap
  ve aynı adımlarla devam et.

Açılan klasör `~/workspace/katip-kurulum/katip/` olur. İçinde
`KURULUM.md`, `MANIFESTO.md`, `KATIP-KULLANIM-KILAVUZU.md`,
`KATIP-ORNEKLER.md` ve `katip-` ile başlayan 9 klasör bulunur.

## 2. Paketi doğrula

`katip/MANIFESTO.md` dosyasını oku:

- "Sürüm:" satırı 0. adımdaki yeni sürümle aynı olmalı. Farklıysa
  kurma; kullanıcıya iki sürümü söyle.

- "Yetenek sayısı" 9 olmalı ve "Yetenekler" listesindeki 9 klasör
  açılan pakette bulunmalı.
- "Dosyalar" listesindeki her dosya pakette bulunmalı. `.git` klasörü
  sayılmaz.
- Her yetenek klasöründe `SKILL.md` ve `skill.yaml` bulunmalı.

Eksik varsa kurma; neyin eksik olduğunu kullanıcıya söyle.

## 3. Mevcut kurulumu kontrol et

0. adımdaki karara göre:

**Yeni kurulumsa** 4. adıma geç.

**Güncellemeyse:**

1. Mevcut `katip-*` klasörlerinin tamamını
   `~/workspace/katip-yedek/<YYYY-AA-GG>/` altına kopyala.
2. Aşağıdaki eski yetenekler yeni pakette başka yetenekleri birleşerek
   kaldırıldı. Varsa kullanıcıya listele ve silmek için onay iste:

   | Eski yetenek | Yeni yeri |
   | --- | --- |
   | `katip-icerik-yonetmeni` | `katip-instagram-sistemi` |
   | `katip-fikir-uretimi` | `katip-instagram-sistemi` |
   | `katip-metin-yazarligi` | `katip-yazim` |
   | `katip-dogal-dil` | `katip-yazim` |
   | `katip-pazarlama-psikolojisi` | `katip-yazim` |
   | `katip-kisa-video-metin-denetimi` | `katip-etki-mimarisi` |
   | `katip-form-insan-tanima` | `katip-crm` |
   | `katip-video-transkript` | `katip-instagram-analiz-plan` |

   Onay gelmezse eski klasörlere dokunma, ama iki sürümün yan yana
   çalışacağını kullanıcıya söyle.
3. Kullanıcının hafızasına, kişi sayfalarına, görev kayıtlarına,
   kullanıcı modeline ve `~/workspace/katip-instagram-sistemi/`
   altındaki defter ve kayıtlara dokunma. Bunlar kullanıcının verisidir;
   paket bunları değiştirmez.

## 4. Yetenekleri yerleştir

Güncellemeyse ve 3. adımdaki yedek tamamlandıysa önce
`~/workspace/custom-skills/` altındaki, paketteki 9 klasörle aynı adı
taşıyan eski klasörleri kaldır; böylece yeni sürümde silinmiş dosyalar
geride kalmaz. Yedek alınamadıysa kaldırma ve kurulumu durdur.

Sonra 9 yetenek klasörünü alt klasörleriyle (`basvurular/`, `sablonlar/`,
`araclar/`, `testler/`) birlikte kopyala:

```bash
mkdir -p ~/workspace/custom-skills ~/workspace/katip
cp -R ~/workspace/katip-kurulum/katip/katip-* ~/workspace/custom-skills/
cp ~/workspace/katip-kurulum/katip/*.md ~/workspace/katip/
```

Dosya adlarını, klasör yapısını ve içeriği değiştirme. Yetenekleri
yeniden yazma, özetleme veya birleştirme.

## 5. Kurulumu doğrula

1. `~/workspace/custom-skills/` altında 9 `katip-*` klasörünün ve
   manifestonun "Dosyalar" listesindeki `katip-` ile başlayan 46
   dosyanın bulunduğunu kontrol et.
2. Yardımcı araçlardan birini çalıştır:

   ```bash
   echo "Deneme metni." | python3 ~/workspace/custom-skills/katip-instagram-sistemi/araclar/metin_suresi.py
   ```

   Çalışmazsa kurulumu durdurma; araçların kullanılamayacağını
   kullanıcıya söyle.
3. Yetenek aramasında `katip-instagram-sistemi` yeteneğinin
   bulunduğunu kontrol et.
4. `~/workspace/katip-kurulum/` geçici klasörünü sil.

## 6. Güncellemede zamanlanmış görevler

Güncellemeyse kullanıcının mevcut zamanlanmış görevlerini oku. 3.
adımdaki tabloda yer alan eski bir yetenek adını kullanan görev varsa
kullanıcıya göster ve yeni adla güncellemek için onay iste. Onay
olmadan görevi değiştirme.

## 7. Kullanıcıya bildir

Kısa bir mesajla şunları söyle:

- Yeni kurulumda: "Kâtip 0.11.1-beta kuruldu; 9 yetenek hazır."
  Güncellemede: "Kâtip X sürümünden 0.11.1-beta sürümüne güncellendi."
- Güncellemeyse: yedeğin yeri, silinen veya bırakılan eski yetenekler,
  güncellenen görevler.
- Varsa sorunlar (araçlar çalışmadı, eksik dosya).
- Kullanım kılavuzu: `~/workspace/katip/KATIP-KULLANIM-KILAVUZU.md`
- Örnek komutlar: `~/workspace/katip/KATIP-ORNEKLER.md`

Kurulum bitince anahtarın artık gerekmediğini ve Katip'i aldığı kişinin
onu iptal edeceğini tek cümleyle söyle.

Yeni kurulumda veya kullanıcı modeli henüz yoksa tek soru sor:
"Kâtip'in sizi ve Instagram hesabınızı tanıması için ilk kuruluma
başlayalım mı?" Kullanıcı evet derse `katip-instagram-sistemi`
yeteneğinin "İlk kurulum" bölümünü 1. adımdan sırayla uygula.

Güncellemede kullanıcı modeli varsa ilk kurulumu sorma. Yalnızca
"İlk kurulum" bölümünün 7. adımını (Kâtip güncellemeleri) kendi
kurallarıyla uygula.
