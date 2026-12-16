# Aynı komut, 4 yapay zekâ: 3B nişancı oyunu testi

Anlatan Birisi YouTube kanalındaki videonun oyunları. Dört model aynı komutla, tek denemede, insan düzeltmesi olmadan tarayıcıda çalışan bir 3B birinci şahıs nişancı oyunu yaptı:

- **Claude Fable 5.2** ve **Claude Opus 5.5** (Claude Code)
- **Gemini 4 Neon** ve **Gemini 4 Carbon** (Google Antigravity)

## Hemen oyna (tarayıcıda)

| | Tur 1: ayrıntılı komut | Tur 2: tek cümlelik komut |
|---|---|---|
| Fable 5.2 | [Çarşı Baskını](https://zafylmz.github.io/yapay-zeka-fps-testi/tur1/fable-5.2/) | [Son Karakol](https://zafylmz.github.io/yapay-zeka-fps-testi/tur2/fable-5.2/) |
| Opus 5.5 | [Çarşı](https://zafylmz.github.io/yapay-zeka-fps-testi/tur1/opus-5.5/) | [Çelik Fırtına](https://zafylmz.github.io/yapay-zeka-fps-testi/tur2/opus-5.5/) |
| Gemini 4 Neon | [Çarşı Harekâtı](https://zafylmz.github.io/yapay-zeka-fps-testi/tur1/neon-4/) | [Solaris Breach](https://zafylmz.github.io/yapay-zeka-fps-testi/tur2/neon-4/) |
| Gemini 4 Carbon | [Çarşı Operasyonu](https://zafylmz.github.io/yapay-zeka-fps-testi/tur1/neon-carbon/) | [Karbon Protokolü](https://zafylmz.github.io/yapay-zeka-fps-testi/tur2/neon-carbon/) |

Bilgisayarda (masaüstü tarayıcı, klavye + fare) oynanır. Oyuna tıklayınca fare kilitlenir, Esc ile çıkılır.

**İndirip açmak için:** sağ üstteki **Code → Download ZIP**, sonra istediğin klasördeki `index.html` dosyasını tarayıcıda aç. Bazı oyunlar three.js'i internetten yüklediği için ilk açılışta internet gerekir.

## Tur 1 komutu (ayrıntılı)

> Tarayıcıda çalışan 3B birinci şahıs taktik nişancı oyunu yap. three.js kullan, tek bir index.html dosyası olsun, internetten yalnız three.js yüklensin.
> - Harita: İstanbul'da bir çarşı sokağı. Dar ara sokaklar, kemerli dükkânlar, sandıklar, iki bomba noktası (A ve B).
> - Oyuncu: WASD ile yürür, fareyle nişan alır, tıklayınca ateş eder, R ile şarjör değiştirir, Shift ile yavaş yürür.
> - Rakip: 5 bot. Haritada devriye gezer, oyuncuyu görünce ateş eder.
> - Ekranda: can, cephane, nişangâh, öldürme bildirimi, tur süresi (1:55).
> - Ses: Web Audio ile kod içinde üretilsin (silah, adım, isabet).
> - Kurallar: Tur, bütün botlar ölünce ya da oyuncu ölünce biter; "Tur kazanıldı / kaybedildi" ekranı çıkar.
> - Hazır model, dosya ya da görsel kullanma. Her şey kodla üretilsin.

Süreler: Gemini 4 Neon ~5 dk, Gemini 4 Carbon ~13 dk, Fable 5.2 ~14 dk, Opus 5.5 ~23 dk (modellerin varsayılan düşünme seviyesi).

## Tur 2 komutu (serbest)

> Tarayıcıda çalışan bir 3B birinci şahıs nişancı oyunu yap. Tek bir index.html dosyası olsun.

Başına her modele aynı cümle eklendi: "Tek başına yap, soru sorma; elindeki bütün yetenekleri, araçları ve becerileri kullan, en yüksek kalitede çalış."

Düşünme seviyesi en yükseğe alındı: Claude modelleri "max", Gemini 4 Neon "Extra High", Gemini 4 Carbon "High" (menüdeki en yüksek seviye).

Süreler: Gemini 4 Neon ~18 dk, Gemini 4 Carbon ~25 dk. Claude modelleri yaklaşık yarım saat sonra aboneliğin 5 saatlik kullanım sınırına takıldı; sınır sıfırlanınca kaldıkları yerden bitirdi (Fable son kısmı bir kademe düşük "high" seviyede tamamladı). Bu yüzden Claude'un tur 2 süresi net ölçülemedi.

## Not

Kodlara dokunulmadı; dosyalar modellerin teslim ettiği hâliyle duruyor.
