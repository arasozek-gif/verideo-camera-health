<div align="center">

# VERIDEO Kamera Sağlık İzleme

**Güvenlik kameralarınızın gerçekten çalıştığını her gün otomatik olarak doğrular.**

[English](README.en.md) · Sürüm 1.12.0 · Windows

</div>

---

## Genel bakış

Bir güvenlik kamerası kayıt sisteminde "bağlı" görünürken görüntüsü çevrilmiş, bulanıklaşmış ya da önü kapanmış olabilir. Saati kaymış, kayıt cihazı onu kaydetmeyi bırakmış olabilir. Bu sorunlar çoğu zaman ancak bir olaydan sonra, kayda bakıldığında fark edilir.

VERIDEO, kameraları gün boyu kendiliğinden kontrol eder. Sorunları olay yaşanmadan önce bulur ve tek ekranda, sade bir dille gösterir.

> **Sahada:** Eylül 2026'dan bu yana büyük bir üretim tesisinde, farklı markalardan yüzlerce kamerada her gün kullanılmaktadır.

### Tanıtım videosu

[![VERIDEO tanıtım filmi](docs/tanitim-onizleme.gif)](https://github.com/arasozek-gif/verideo-camera-health/releases/download/tanitim/verideo-tanitim.mp4)

▶ [Tanıtım filmini izle (2 dk 58 sn)](https://github.com/arasozek-gif/verideo-camera-health/releases/download/tanitim/verideo-tanitim.mp4) · [Kısa kesit (1 dk 7 sn)](https://github.com/arasozek-gif/verideo-camera-health/releases/download/tanitim/verideo-tanitim-60sn.mp4)

![Panel](docs/panel.png)

<sub>Ekran görüntüleri örnek verilerle hazırlanmıştır.</sub>

---

## Öne çıkanlar

- **Altı ayrı kontrol:** ağ, canlı yayın, görüntü sağlığı, saat, kayıt ve kayıt cihazları.
- **Görüntüyü gerçekten inceler:** kamerayı kendi sağlıklı görüntüsüyle karşılaştırır. Açık bir port tek başına "çalışıyor" sayılmaz.
- **Markadan bağımsız:** ONVIF, RTSP, Axis VAPIX ve i-PRO arayüzleriyle çalışır.
- **Kameralara yalnızca okumak için bağlanır.** Tek istisna, kullanıcının açtığı ve sınırları belli olan saat düzeltmesidir.
- **Dışarıya veri göndermez.** İnternet ya da bulut bağlantısı gerektirmez, kurum ağı içinde çalışır.

---

## Kontroller

| Kontrol | Ne doğrulanır |
|---|---|
| **Ağ** | Kamera yanıt veriyor mu (ping ve web/RTSP portu), her kesinti ne kadar sürdü. |
| **Canlı yayın** | Kameradan gerçekten bir görüntü karesi alınabiliyor mu. |
| **Görüntü sağlığı** | Görüş alanı değişikliği, netlik kaybı, tam ya da kısmi kapanma, donma, aşırı karanlık ya da aydınlık. Gece görüntüsü ayrı değerlendirilir. |
| **Saat** | Kamera saati sunucuyla karşılaştırılır, sınır aşılınca uyarı verilir. Axis, Hikvision, Dahua ve Uniview kameralarda saat kendiliğinden de düzeltilebilir (marka başına açılır, varsayılan kapalıdır). Saat dilimine ve ağ ayarlarına dokunulmaz. |
| **Kayıt** | Kayıt cihazı kamerayı gerçekten kaydediyor mu, hedefe göre kaç günlük arşiv tutuluyor. Nx Witness ve DW Spectrum sunucuları desteklenir. |
| **Kayıt cihazları ve sunucular** | Ping ve saat farkı. İsteğe bağlı Windows ajanıyla disk doluluğu, disk hataları ve kayıt hizmetinin durumu. |

---

## İzleme odası için TV modu

Duvar ekranı için tasarlanmış, yalnızca bilgi gösteren sayfa. Genel sağlık durumu, sorun türleri ve görüntü uyarıları 30 saniyede bir yenilenir.

![TV modu](docs/tv-modu.png)

---

## Görüntü uyarılarının değerlendirilmesi

Her görüntü uyarısı; sağlıklı referans, uyarı anı ve son kontrol görüntüleriyle birlikte gösterilir. Operatör "Doğru tespit" ya da "Yanlış alarm" olarak değerlendirir. Yanlış alarm olarak işaretlenen bulgu aynı kamerada tekrar uyarı üretmez.

![Görüntü sağlığı uyarısı](docs/goruntu-uyarisi.png)

---

## Diğer özellikler

- **Olay kayıtları ve raporlar:** olay geçmişi, Excel raporları, tesis ve grup ağacı.
- **Bakım ve bilinen sorun işareti:** işaretlenen kameranın uyarıları susar.
- **Kamera ekleme:** ağ taraması (ONVIF) ile toplu ekleme, CSV olarak dışa aktarma, canlı izleme.
- **Kullanıcı rolleri:** yönetici, operatör ve izleyici.
- **Yedekleme:** her gece veritabanı yedeği alınır, son 7 yedek saklanır.
- **Arayüz dili:** Türkçe ve İngilizce.

---

## Mimari

- Program bilgisayarda bir **Windows hizmeti** olarak çalışır ve bilgisayar açıldığında kendiliğinden başlar.
- Panel tarayıcıdan ya da **masaüstü uygulamasından** açılır. Diğer bilgisayarlara yalnızca masaüstü uygulaması kurulur.
- Kayıt sunucularına isteğe bağlı küçük bir **Windows ajanı** kurulabilir. Ajan yalnızca bilgi gönderir, komut almaz.
- Kurulum tek bir programla yapılır. Program ve veritabanı aynı paketin içindedir.

**Gereksinimler**

- 64 bit Windows 10 (1809 ya da daha yeni), Windows 11 ya da Windows Server 2019 ve daha yenisi.
- Masaüstü uygulaması için Microsoft Edge WebView2. Windows 10 ve 11'de genellikle kuruludur. Kurulu değilse panel tarayıcıdan kullanılabilir.

---

## Güvenlik

- **Kamera şifreleri** veritabanında şifrelenmiş (AES-GCM) olarak saklanır. Anahtar yalnızca o bilgisayarda bulunur.
- **Panel** kullanıcı girişi ister, giriş denemeleri sınırlıdır.
- **Yetkiler:** ayarlar, kullanıcılar, yedekler, lisans ve ağ erişimi yalnızca yöneticiye açıktır.
- **Ağ erişimi** varsayılan olarak kapalıdır, program yalnızca kendi bilgisayarından açılır. Açıldığında bağlantı https üzerinden yapılır ve güvenlik duvarında yalnızca yerel ağa izin verilir.
- **Öneri:** programı kameralara yalnızca izleme yetkisi olan bir kullanıcı hesabıyla bağlayın.

---

## Bilinen sınırlar

- **Kayıt kontrolü** şu an yalnızca Nx Witness ve DW Spectrum sunucularında yapılır. Diğer kayıt cihazlarında ping ve saat kontrol edilir.
- **Windows ajanı** henüz Windows Server 2008 R2 ve 2012'yi desteklemez.
- **Görüntü sağlığı:** yanlış alarm oranı sahaya ve kameraya göre değişir. Operatör değerlendirmeleri bu oranı zamanla düşürür.

---

## Deneme ve iletişim

⬇ **[Deneme sürümünü indir (VERIDEO 1.12.0, Windows, 272 MB)](https://github.com/arasozek-gif/verideo-camera-health/releases/download/v1.12.0/VERIDEO-Kurulum.exe)**

Kurulumdan sonra 30 gün boyunca bütün kameralarla ücretsiz çalışır. Kurulum programı henüz kod imzalama sertifikasıyla imzalı olmadığı için Windows SmartScreen ilk açılışta uyarı verebilir: "Ek bilgi" › "Yine de çalıştır".

VERIDEO kapalı kaynaklı bir üründür, kaynak kodu bu depoda yer almaz. Lisans, kurulum desteği ve kuruma özel geliştirme talepleri için iletişime geçebilirsiniz.

- E-posta: arasozek@gmail.com
- GitHub: [arasozek-gif](https://github.com/arasozek-gif)

Kullanım şartları: [LICENSE.md](LICENSE.md)

---

<sub>Axis, Hikvision, Dahua, Uniview, i-PRO, Nx Witness, DW Spectrum, Windows ve WebView2, sahiplerinin ticari markalarıdır. VERIDEO bu şirketlerden hiçbiriyle bağlantılı değildir ve onlar tarafından onaylanmamıştır.</sub>
