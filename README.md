# Glowbar

Harici monitörlerin parlaklığını Windows görev çubuğundan ayarlar (DDC/CI).
Monitörün tuşlarıyla uğraşmadan, laptoptaki gibi.

![Glowbar paneli](docs/panel.png)

## İndir

**[Glowbar.exe'yi indir](https://github.com/innovorion-bit/glowbar-indir/releases/latest/download/Glowbar.exe)** (Windows 10/11, 64 bit)

Kurulum yok, .NET kurmanız gerekmez. Dosyayı kalıcı bir klasöre koyup çalıştırın.

- Uygulama imzasız olduğu için Windows SmartScreen uyarabilir: **Ek bilgi → Yine de çalıştır**.
- İlk açılışta **Windows ile başlat** açılır; sağ tık menüsünden kapatabilirsiniz.
- Monitörünüzde DDC/CI kapalıysa monitör menüsünden açın. Laptop ekranları DDC/CI desteklemez.
- Arayüz Türkçedir.

## Kullanım

- **Sol tık:** paneli açar.
- **Simge üzerinde fare tekerleği:** parlaklığı 5'er değiştirir.
- **Sağ tık:** Windows ile başlat, monitörleri yenile, çıkış.
- **`--show` parametresi:** paneli açarak başlatır (masaüstü kısayolu için).

Klasörü taşırsanız uygulamayı yeni yerinden bir kez çalıştırın; açılış kaydı kendini düzeltir.

**Kaldırmak için:** sağ tık menüsünden Windows ile başlatı kapatın, çıkın, `Glowbar.exe` dosyasını
ve `%APPDATA%\Glowbar` klasörünü silin.

