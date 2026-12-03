# Last Fuse

Tarayıcıda oynanan birinci şahıs korku-hayatta kalma oyunu. Bir **dumpzgo** yapımı.
A first-person horror survival game that runs in the browser. A **dumpzgo** game.

**Oyna / Play:** https://lastfuse.dumpzgo.com

Sessiz Sokak'ta aynı elektrik hattına bağlı dört ev var. Her evde kilitli bir kişi bekliyor, her evde Fatih dolaşıyor. Fatih rastgele gelmez: sesi takip eder. Sigortayı tak, kodu bul, süre bitmeden çık.

Four houses on one power line. Someone is locked inside each, and Fatih walks all of them. He does not come at random: he follows sound. Fit the fuse, find the code, get out before it blows.

## Özellikler / Features

- Dört ev, dört kurtarılacak kişi (Ilgın, İclal, Zehra, İrem Eda), her birinin ayrı yeteneği
- Gürültüye tepki veren canavar; saklanma, kaçma, sersemletme
- Süreli sigorta görevi; başarısızlık Fatih'i güçlendirir
- İyi, orta ve en kötü son
- İzleme modu ve galeri: oynamadan kilit anları izle
- Türkçe ve İngilizce
- Klavye-fare ve dokunmatik denetim
- Tüm sesler tarayıcıda üretilir; ses dosyası yok

## Kontroller / Controls

| Tuş / Key | |
|---|---|
| W A S D | Yürü / Move |
| Shift | Koş (gürültü yapar) / Sprint (noisy) |
| C | Çömel / Crouch |
| E | Etkileşim / Interact |
| F | Fener / Flashlight |
| Q | Oyalama / Distract |
| H | Sargı kullan / Use first aid |
| J / Tab | Günlük / Journal |
| Fare / Mouse | Bak, sol tık veya Boşluk ile ateş / Look, left click or Space to fire |

**Telefon / Phone:** Telefonu yan tut. Sol yarıda sürükleyerek yürü (halkanın dışına itersen koşarsın), sağ yarıda sürükleyerek bak, düğmeler sağ altta.
Hold the phone sideways. Drag on the left half to walk (push past the ring to sprint), drag on the right half to look, buttons at the bottom right.

## Tasarım dokümanları / Design documents

Oyunun nasıl tasarlandığını merak edenler için (İngilizce):
For anyone curious about how the game was designed (in English):

- [PRD: ürün gereksinimleri / product requirements](docs/PRD.md) — hedefler, platform, gereksinim tablosu, riskler, yol haritası
- [GDD: oyun tasarım dokümanı / game design document](docs/GDD.md) — canavar ve gürültü değerleri, ev planları, hikâye çerçevesi, dört evlik kampanya, dokunmatik denetimler

## Geliştirme / Development

Oyun tek dosyadır: `index.html`. Derleme adımı yok. three.js r128 cdnjs'ten, yazı tipleri Google Fonts'tan yüklenir.

The whole game is one file, `index.html`, with no build step. three.js r128 loads from cdnjs and the fonts from Google Fonts.

```bash
python3 -m http.server 8000
```

Tasarım: Zeliha Ilgın Güven
