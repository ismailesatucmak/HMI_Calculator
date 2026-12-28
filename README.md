# AirHMI Hesap Makinesi

800x480 AirHMI dokunmatik ekran için hazırlanmış dört işlem hesap makinesi.

## Özellikler

- 0-9 rakam tuşlarıyla tam sayı girişi
- Toplama, çıkarma, çarpma ve bölme
- Ondalıklı sonuç gösterimi
- Sıfıra bölmede uyarı mesajı
- `C` tuşuyla sıfırlama ve bilgilendirme ekranı

## Dosyalar

| Dosya | İçerik |
|---|---|
| `hesapmakinesi.ahi` | Ekran tasarımını ve tuşların C kodunu içeren AirHMI projesi |

> `otomatikyemleme2` adlı dosya ve klasör bu projeye değil, [HMI_AutoIrrigation-Feeding](https://github.com/ismailesatucmak/HMI_AutoIrrigation-Feeding) projesine aittir.

## Kullanım

1. `hesapmakinesi.ahi` dosyasını AirHMI tasarım programıyla açın.
2. Projeyi ekrana yükleyin. Projede tanımlı bağlantı hızı 115200 baud'dur.

## Bilinen sınır

Uygulama iki sayı arasında tek işlem için tasarlanmıştır. Art arda işlem girildiğinde ara değerler toplanır; bu nedenle yeni bir hesaba başlamadan önce `C` tuşuna basılmalıdır.

**Geliştirici:** [İsmail Esat Uçmak](https://github.com/ismailesatucmak)
