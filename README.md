<p align="center">
  <img src="yeni_logo.png" alt="TabletPen Studio Logo" width="110" />
</p>

<h1 align="center">TabletPen Studio</h1>

<p align="center">
  Android tabletinizi Windows PC için düşük gecikmeli, gerçek basınç ve eğim hassasiyetli (<strong>Windows Ink</strong>) bir çizim tabletine ve ikinci çalışma yüzeyine dönüştürün.
</p>

<p align="center">
  <a href="https://play.google.com/store/apps/details?id=com.conqueroot.tabletpen">
    <img src="https://img.shields.io/badge/Google%20Play-TabletPen%20(Conqueroot)-414141?style=for-the-badge&logo=google-play&logoColor=white" alt="Google Play Store - TabletPen" />
  </a>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20(.NET%208)-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows .NET 8" />
  <img src="https://img.shields.io/badge/Android-API%2024%E2%80%9336%20(Kotlin)-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android Kotlin" />
</p>

---

## Google Play Store

Android uygulaması Google Play Store'da **Conqueroot** yayıncısı altında **TabletPen** adıyla yayınlanmıştır:

- **Paket Adı:** `com.conqueroot.tabletpen`
- **Play Store:** [Google Play'de Görüntüle — TabletPen (Conqueroot)](https://play.google.com/store/apps/details?id=com.conqueroot.tabletpen)

---

## Öne Çıkan Özellikler

- **Gerçek Windows Ink Desteği:** Basınç (`0.0f - 1.0f`) ve kalem eğimi (`TiltX` / `TiltY`) verilerini doğrudan Windows Ink Synthetic Pointer API üzerinden enjekte eder. Lenovo Pen Pro, Samsung S Pen, Xiaomi Smart Pen, USI ve diğer aktif/pasif kalemlerle uyumludur.
- **Düşük Gecikmeli Ekran Yansıtma:** PC ekranını `30 - 144 Hz` aralığında tablete aktararak doğrudan ekran üzerinde çizim ve sunum yapma imkânı sunar.
- **4 Farklı Kalem Hissiyatı:** Dolma Kalem (kaligrafik uç), Tükenmez Kalem, Kurşun Kalem (kâğıt dokulu) ve Fırça modları.
- **Akıllı Şekil Düzeltme & Karalama Silgisi:** Çizilen geometrik şekilleri ve yıldızı (`⭐`) otomatik düzeltir; hızlı karalama hareketiyle çizimleri anında siler.
- **Temel ve Gelişmiş Araç Çubuğu:**
  - *Temel Mod:* Kalem, Fosforlu Kalem, Silgi, El/Fare Modu, Geri Al / İleri Al, Temizle ve hızlı renkler.
  - *Gelişmiş Mod:* Lazer İşaretçi, Akıllı Şekil, Ekran Görüntüsü, Kırpma, Odak/Büyüteç, Tahta Arka Planı ve Özel Renk Paleti.
- **Çoklu Monitör ve Avuç İçi Reddi:** Bağlı monitörler arasında geçiş yapma veya tüm ekranları kapsama, akıllı avuç içi reddi.
- **6 Dil Desteği:** Türkçe, İngilizce, Almanca, Arapça (RTL), Fransızca ve İspanyolca.
- **Windows Kurulum Sihirbazı:** Kurulum klasörü seçimi, kısayollar, otomatik Windows Güvenlik Duvarı kuralları (`47231` UDP / `47232` TCP) ve Program Ekle/Kaldır desteği.

---

## Klasör Yapısı

| Klasör / Dosya | Açıklama |
|---|---|
| [`pc-server/`](pc-server/) | Windows PC masaüstü uygulaması ve sunucusu (C# .NET 8 WPF + Windows Ink API + Çoklu Monitör + Otomatik Ağ Keşfi) |
| [`android-app/`](android-app/) | Android istemci uygulaması (Kotlin, `com.conqueroot.tabletpen`, `minSdk 24`, `targetSdk 36`) |
| [`installer/`](installer/) | Windows kurulum sihirbazı kaynak kodu (`SetupApp`) |
| [`dist/`](dist/) | Hazır derlenmiş kurulum ve dağıtım dosyaları (`TabletPenStudio_Setup.exe`, `TabletPen_Android.apk`, `TabletPen_Android_Release.aab`) |

---

## Hızlı Başlangıç

### 1. Windows PC Kurulumu
- **Kurulum Sihirbazı ile:** `dist/TabletPenStudio_Setup.exe` dosyasını çalıştırıp kurulum klasörünü seçin. Kurulum sırasında gerekli güvenlik duvarı portları (`47231` UDP, `47232` TCP) otomatik açılır.
- **Kaynak Koddan Derleme:**
  ```powershell
  dotnet build pc-server/TabletPenServer.csproj -c Release
  ```

### 2. Android Kurulumu
- **Google Play Store:** [TabletPen (Conqueroot)](https://play.google.com/store/apps/details?id=com.conqueroot.tabletpen) üzerinden indirin.
- **Kaynak Koddan Derleme:**
  ```powershell
  cd android-app
  .\gradlew.bat assembleDebug
  ```

### 3. Bağlantı
- **Wi-Fi:** PC ve tableti aynı yerel ağa bağlayın. Tablet otomatik keşif (`TP_DISCOVER`) ile PC'yi bulur.
- **USB (ADB ile Düşük Gecikme):**
  ```powershell
  adb reverse tcp:47231 tcp:47231
  adb reverse tcp:47232 tcp:47232
  ```

---

## İletişim Protokolü (UDP - v2)

### 1. Tablet → PC (24 Byte Little-Endian Binary — Port `47231`)

| Offset | Boyut | Tip | Alan | Açıklama |
|---|---|---|---|---|
| 0 | 2 | `ushort` | `Magic` | Sabit `0x5450` (`"TP"`) |
| 2 | 1 | `byte` | `Version` | Protokol versiyonu (`2`, geriye uyumlu `1`) |
| 3 | 1 | `byte` | `EventType` | `0=Hover`, `1=Down`, `2=Move`, `3=Up`, `4=Heartbeat`, `5=SelectMonitor`, `6=MouseMove`, `7=MouseDown`, `8=MouseUp`, `9=PenExit`, `10=Shortcut` |
| 4 | 1 | `byte` | `ToolType` | `0=Stylus`, `1=Eraser`, `2=Finger` |
| 5 | 1 | `byte` | `Buttons` | Yan tuş bitmask'ı; `SelectMonitor`'da ekran indeksi (`255=Tümü`); `MouseDown/Up`'da `1=Sol`, `2=Sağ`; `Shortcut`'ta kısayol ID |
| 6 | 4 | `float` | `X` | Kalemde normalize X (`0.0f` - `1.0f`), Fare modunda delta X (piksel) |
| 10 | 4 | `float` | `Y` | Kalemde normalize Y (`0.0f` - `1.0f`), Fare modunda delta Y (piksel) |
| 14 | 4 | `float` | `Pressure` | Normalize basınç (`0.0f` - `1.0f`) |
| 18 | 2 | `short` | `TiltX` | X eğimi (`-90` ile `+90` derece) |
| 20 | 2 | `short` | `TiltY` | Y eğimi (`-90` ile `+90` derece) |
| 22 | 2 | `ushort` | `Reserved` | `0` |

### 2. Ağ Keşfi ve Çift Yönlü Durum (UTF-8 UDP)

- Tablet ağa `"TP_DISCOVER"` gönderir (veya bağlıyken `Heartbeat` yollar).
- PC sunucusu yanıt olarak şu paketi döner:
  `TP_ACK|<PC_ADI>|<AKTIF_EKRAN_INDEX>|<EKRAN_SAYISI>|<EKRAN_1>;<EKRAN_2>;...`
  (`255` = Tüm Ekranlar)

---

## İletişim ve Yayıncı

- **Yayıncı:** Conqueroot
- **Android Uygulaması:** [TabletPen — Google Play](https://play.google.com/store/apps/details?id=com.conqueroot.tabletpen)
