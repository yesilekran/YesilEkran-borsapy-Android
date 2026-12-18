TradingView alternatifi: Borsa İstanbul için canlı veri, gelişmiş grafikler ve indikatör tarayıcı. BIST hisselerini takip edin, indikatörlerinizi çalıştırın, tek tıkla tüm piyasayı tarayın.

# YeşilEkran-borsapy — Android APK (bilgisayar gerektirmez)

Veri çekme kaynağı: borsapy (https://github.com/saidsurucu/borsapy)

Veri bağlantısı için bu github projesinden yararlanılmıştır, proje tarafıma ait değildir: https://github.com/saidsurucu/borsapy

Sorumluluk Reddi / Disclaimer

borsapy yalnızca kişisel kullanım ve eğitim amaçlıdır; ticari yazılım ürünleri, ticari hizmetler veya herhangi bir ticari amaçla kullanılamaz (ticari kullanım için Borsa İstanbul'dan lisans alınmalıdır). YeşilEkran-borsapy'nin borsapy ile kullanımı da aynı koşullara tabidir. Erişilen veriler Borsa İstanbul, TradingView ve ilgili veri sağlayıcılarına aittir; resmi bir API değildir.

borsapy is for personal and educational use only; it cannot be used for commercial software products, services or any commercial purposes. The data belongs to Borsa Istanbul, TradingView and the relevant data vendors.

<img width="2400" height="3240" alt="Android" src="https://github.com/user-attachments/assets/7dbd2215-b17b-4eae-b68c-64c760edb4ed" />

Uygulamanın tamamı APK'nın içinde çalışır: arayüz, Pine Script ortamı ve borsapy veri köprüsü.
Veri kaynağı [borsapy](https://github.com/saidsurucu/borsapy) (TradingView) olduğu için **giriş gerekmez**.
Python kodu (`pinechart_server.py`, `borsapy_bridge.py`) [Chaquopy](https://chaquo.com/chaquopy/) ile telefonda çalışır.
BIST verisi varsayılan olarak ~15 dk gecikmelidir (bkz. Windows README, "Gerçek zamanlı veri").
Bağımlılıklar `android/app/requirements-android.txt` içindedir (borsapy `--no-deps` ile kurulur).

## APK'yı derleme
1. Bu klasörün **içeriğini** GitHub'da yeni bir depoya yükleyin (`.github`, `android`, `scripts`, `source` kökte olmalı).
2. Depoda **Actions → APK Derle → Run workflow** (veya `main` dalına push).
3. Bitince (≈10 dk) çalışmanın sayfasında **Artifacts → YesilEkran-borsapy-apk** içinden `YesilEkran-borsapy.apk`'yı indirin ve telefona kurun.
4. Etiket (`v1.0` gibi) atarsanız APK ayrıca **Releases** sayfasına eklenir.

Derleme hata verirse Actions sayfasındaki günlüğü (log) paylaşın.

## Uygulamayı güncelleme
`source/` klasöründeki dosyalar sizin kaynak dosyalarınızdır (`YesilEkran-borsapy.html`, `pinechart_server.py`,
`borsapy_bridge.py`, `borsapy_symbols.json`). Bunları değiştirip push etmeniz yeterlidir; `scripts/prepare.py`
derleme sırasında Android projesine yerleştirir.

## Aynı imzayla güncelleme (önemli)
Anahtar deposu tanımlamazsanız APK **debug** olarak derlenir ve imza her derlemede değişir; yeni APK eskisinin
üstüne kurulamaz. Kalıcı imza için bir kez:

```
keytool -genkeypair -v -keystore release.jks -alias yesilekran -keyalg RSA -keysize 2048 -validity 10000
base64 -w0 release.jks
```
Depo → Settings → Secrets and variables → Actions: `KEYSTORE_BASE64`, `KEY_ALIAS`, `KEYSTORE_PASSWORD`, `KEY_PASSWORD`.
`release.jks` dosyasını saklayın, depoya yüklemeyin.

## Notlar
- Dışa aktarılan dosyalar (.pine, tarama .txt, grafik PNG) Android paylaşım menüsünü açar.
- Geri tuşu uygulamayı kapatmaz, arka plana alır. Uygulama arka planda uzun süre kalırsa Android canlı akışı
  durdurabilir; uygulamaya dönünce bağlantı yeniden kurulur.
- `borsapy_symbols.json` ağ yokken/ilk açılışta sembol listesi yedeği olarak paketlenir.
- Derleme `armeabi-v7a` (32 bit) için pandas/lxml bulamazsa `android/app/build.gradle` içindeki `abiFilters`'tan `"armeabi-v7a"` çıkarın.

## Arka plan alarmları ve mobil veri

Uygulama arka plana geçince TradingView'e açık tüm abonelikler (izleme listesi, grafik, son semboller) bırakılır; alarm yoksa arka planda veri çekilmez.
Arka plan alarmı için **kalıcı servis, sabit bildirim ve "kısıtlanmamış pil" izni yoktur**. Uygulama arka plana geçince Android'in `AlarmManager`'ı
belirli aralıklarla uygulamayı kısa süre uyandırır: TradingView'e (borsapy) bağlanır, yalnızca alarm sembollerinin fiyatını okur, bağlantıyı kapatır ve
alarm koşulu oluşmuşsa bildirim gönderir. Kontroller arasında hiçbir şey çalışmaz. Alarm durumu `alarm_state.json` dosyasında saklanır;
cihaz yeniden başlayınca ya da uygulama güncellenince plan otomatik kurulur.
Ayarlar (dişli): **Arka plan alarmı** (aç/kapat) ve **Arka plan kontrol sıklığı** (1 dk / 5 dk varsayılan / 15 dk).
**Pil koruması:** şarjda değilken pil %15 veya altındaysa ya da Pil Tasarrufu açıksa aralık otomatik en az 15 dk olur.
**Sınır:** Android, pil optimizasyonundan muaf olmayan uygulamalarda ekran uzun süre kapalı/cihaz hareketsizken (Doze) ve nadir kullanılan
uygulamalarda alarmları geciktirebilir (dakikalar, bazen daha fazla). Fiyat alarmları bu yüzden "en kısa sürede" çalışır, saniyesinde değil.
