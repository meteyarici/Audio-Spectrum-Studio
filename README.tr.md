# Audio Spectrum Studio

Mete Yarıcı ve ChatGPT iş birliğiyle geliştirilen, yerel çalışan ses spektrumu ve müzik videosu üretim aracı. [English README](README.md)

## Projenin hikâyesi

The Light of Umay adlı şaman müziği videosu için DaVinci Resolve üzerinde müziğe tepki veren neon bir spektrum oluşturmak istedik. Resolve 21.2.0.6 sürümünde Reactor kurulumu Lua fonksiyonlarına erişemediği için başarısız oldu. Bunun üzerine ChatGPT ile bağımsız bir uygulama geliştirmeye başladık. Kullanıcı geri bildirimleriyle şeffaf video çıktısından arka planlara, atmosfer efektlerine, render kontrolüne ve altı saniyelik test çıktısına kadar ilerledik.

## Özellikler (v0.6.1)

FFT analizi, canlı Canvas önizleme, dört spektrum stili, görsel/video arka plan, yıldızlar, çemberler, kıvılcımlar, sis, duman, aurora ve perspektifli partiküller. Şeffaf ProRes 4444 MOV (sessiz katman) veya müzikli H.264 MP4; 720p/1080p/4K, 24/25/30/60 FPS, Start/Stop, ilerleme ve yaklaşık süre göstergesi. macOS için isteğe bağlı VideoToolbox.

## Kurulum

Node.js 22 önerilir, FFmpeg ve güncel tarayıcı gerekir. npm install gerekmez. macOS üzerinde Homebrew ile `brew install node ffmpeg` çalıştırılabilir. Windows ve Linux üzerinde Node.js ve FFmpeg kurup PATH'e ekleyin.

Projeyi indirin, terminalde proje dizinine girin:

```sh
node --version
ffmpeg -version
node server.mjs
```

http://127.0.0.1:8765 adresini açın. Sunucuyu Ctrl+C ile kapatabilirsiniz.

## Kullanım

Ses dosyasını seçin, efektleri ayarlayın. Arka planlı çıktı için Export sekmesinde MP4 seçin. Preview 6s ile test edin (kalan ses süresiyle sınırlıdır), Start ile tam çıktı alın, Stop ile durdurun. Şeffaf MOV çıktısını Resolve'de arka planın üstündeki video kanalına, müziği ses kanalına koyun.

## Sınırlamalar

Deneysel, yerel kullanım amaçlıdır. Three.js/WebGL henüz yok; efektler CPU üzerinde hesaplanır. MP4 ara MOV olmadan doğrudan FFmpeg ile üretilir. 4K render yavaş olabilir. VideoToolbox donanım desteğine bağlıdır. Alfa kanalı ve platformlar arası uçtan uca testler tamamlanmamıştır. Ara render dosyaları işlem sonunda temizlenir. Tamamlanan çıktılar ve yüklenen ses cache temizliğine kadar saklanır. Clear Render Cache öncesinde çıktıları indirin. Disk alanı tahmini yaklaşıktır. GPU motoru ve testler sonraki hedeflerdir.

## Katkı ve lisans

Hata bildirimleri ve katkılar memnuniyetle karşılanır. Proje yönlendirmesi: Mete Yarıcı. Kod ve dokümantasyon: ChatGPT ile birlikte geliştirildi. Açık kaynak lisansı yayın öncesinde proje sahibi tarafından seçilmelidir.

## Ekran görüntüleri

Görüntüler önceki v6 arayüzüne aittir; v6.1 disk/cache kontrolleri gösterilmemektedir.

![spectrum](docs/screenshots/spectrum.png)

![atmosphere](docs/screenshots/atmosphere.png)

![export](docs/screenshots/export.png)
