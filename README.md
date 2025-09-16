# Patika Mobil Bağış Uygulaması

Patika Mobil Bağış Uygulaması, modern ve şık bir arayüze sahip, Expo/React Native ile geliştirilmiş bir mobil uygulamadır. Kullanıcıların bağış işlemlerini kolayca takip edebilmesi ve yönetebilmesi için tasarlanmıştır.

## Kullanılan Teknolojiler

- **React Native**: Mobil uygulama geliştirme çatısı
- **Expo**: Hızlı geliştirme ve test için platform
- **JavaScript (ES6+)**
- **React Navigation**: Ekranlar arası geçiş için (varsa)
- **Custom Theme**: Renk, font ve stil yönetimi için özel tema dosyası (`constants/theme.js`)
- **Modern UI Components**: Özelleştirilmiş buton, input ve kart bileşenleri (isteğe bağlı eklenebilir)

## Proje Yapısı

```
BagisApp/
├── App.js
├── index.js
├── constants/
│   └── theme.js
├── ProfileScreen.js
├── LoginScreen.js
├── SubscriptionScreen.js
├── StatisticsScreen.js
├── GalleryScreen.js
└── ...
```

## Ekranlar ve Fonksiyonlar

- **LoginScreen**: Kullanıcı giriş ekranı. Modern tema ve stil kullanıyor.
- **ProfileScreen**: Kullanıcı profil bilgileri. Şık ve sade bir arayüz.
- **SubscriptionScreen**: Abonelik ve bağış işlemleri yönetimi.
- **StatisticsScreen**: Bağış istatistikleri ve analizler.
- **GalleryScreen**: Görsel içeriklerin listelendiği ekran.

## Tema Sistemi

Tüm ekranlarda `COLORS` ve `FONTS` sabitleriyle tutarlı bir tema kullanılıyor. Bu sayede uygulama genelinde modern ve bütünleşik bir görünüm elde ediliyor.

## Kurulum ve Çalıştırma

1. Gerekli paketleri yükleyin:
	```
	npm install
	```
2. Proje klasörüne girin:
	```
	cd BagisApp
	```
3. Expo ile başlatın:
	```
	npx expo start
	```
4. QR kodu Expo Go ile tarayarak uygulamayı telefonda test edebilirsiniz.

## Notlar

- Proje Expo SDK 54 ile uyumludur.
- Modern UI bileşenleri ve tema sistemi ile kolayca özelleştirilebilir.
- Kodlar sade, okunabilir ve modülerdir.

---

## Uygulama Görselleri

<div align="center">
  <img src="images/1.jpg" alt="Ekran Görüntüsü 1" width="250" style="margin:10px; border-radius:12px; box-shadow:0 2px 8px #ccc;" />
  <img src="images/2.jpg" alt="Ekran Görüntüsü 2" width="250" style="margin:10px; border-radius:12px; box-shadow:0 2px 8px #ccc;" />
  <img src="images/3.jpg" alt="Ekran Görüntüsü 3" width="250" style="margin:10px; border-radius:12px; box-shadow:0 2px 8px #ccc;" />
  <img src="images/4.jpg" alt="Ekran Görüntüsü 4" width="250" style="margin:10px; border-radius:12px; box-shadow:0 2px 8px #ccc;" />
</div>
