# Tüp Dolum Makinası

**Türkişi Engineering · Yapay zekâ (AI) ile tasarlanmış, 10 istasyonlu tüp dolum ve kapatma makinası**

<picture><source media="(prefers-reduced-motion: reduce)" srcset="gorseller/genel.jpg"><img src="gorseller/genel.webp" width="100%" alt="Makina çalışıyor: tabla adım adım dönüyor, tüpler kasetten iniyor, doluyor, kapatılıyor ve tünele kayıyor"></picture>

Boş krem tüpünü kasetten alır, doldurur, ağzını sıcak havayla kapatır, ucunu keser. Hatalı tüpü kendisi ayırır. Montajdaki 1.566 parçanın SolidWorks 2024 dosyaları bu depoda. **Tasarım çalışmasıdır, imalata hazır değildir**: prototip yapılmadı, hız ve sıcaklık değerleri hesaptır ([sınırlar](#bilinen-sınırlar)).

[3B modeli tarayıcıda çevir](3b/tup-dolum-makinasi.stl) · [60 saniyelik film](gorseller/film.mp4) · [Dosyalar](#dosyalar) · [Denetim](#bağımsız-denetim-ne-buldu) · [English](#english-summary)

## Nasıl yapıldı?

Makinanın ne dolduracağını Ahmet Talha Olmuştur seçti; planı ve malzemeleri onayladı, çıkıştaki tünele karar verdi. Araştırmayı, hesabı ve çizimi Claude yaptı. Bir lider oturum işi böldü; bir araştırmacı, üç çizim üyesi ve parçaları çizmeyen ayrı denetçiler çalıştı. Parçalar SolidWorks'ün programlama arayüzü (COM API) üzerinden betiklerle çizildi. İlk istekten çizimin kapanmasına kadar yaklaşık 27 saat geçti.

Görseller aynı modelden Blender'da üretildi. Renkler temsilidir. İçerisi görünsün diye bazı parçalar gizli ya da saydamdır; tüpler yalnız görsellerde var.

## Bir tüpün yolculuğu

<picture><source media="(prefers-reduced-motion: reduce)" srcset="gorseller/tup-yolu.jpg"><img src="gorseller/tup-yolu.webp" width="100%" alt="Makina gizli, yalnız tüpler görünüyor: tüp kasetten iniyor, dikiliyor, tablayı dolaşıyor, ucu yassılıyor ve devrilip çıkıyor"></picture>

Makina gizlenince geriye yalnız tüpler kalıyor. Tabla her adımda 36° döner ve durur; o duruşta on istasyon aynı anda çalışır.

**1. Yükleme.** Ayırıcı kasetten tek tüp bırakır. Beşik onu 90° diker, itici yuvaya basar.

<picture><source media="(prefers-reduced-motion: reduce)" srcset="gorseller/yukleme.jpg"><img src="gorseller/yukleme.webp" width="100%" alt="Kasetten inen tüp beşikle dikiliyor, itici onu yuvaya basıyor"></picture>

**2–3. Bastırma ve yönlendirme.** Tüp yuvaya oturtulur, içi havayla temizlenir. Sonra kendi çevresinde döner ve algılayıcı baskı işaretini bulunca durur; dikiş hep baskının aynı yerine gelir.

**4. Dolum.** Nozul yerinde durur, tüp yuvasıyla birlikte ona kalkar. Servo motorlu piston ürünü basar.

<picture><source media="(prefers-reduced-motion: reduce)" srcset="gorseller/dolum.jpg"><img src="gorseller/dolum.webp" width="100%" alt="Tüp yuvasıyla birlikte sabit nozula kalkıyor, dolunca iniyor"></picture>

**5–6. Isıtma.** İki meme yan yana iki tüpün içine iner ve ağzın iç yüzünü ısıtır.

<picture><source media="(prefers-reduced-motion: reduce)" srcset="gorseller/isitma.jpg"><img src="gorseller/isitma.webp" width="100%" alt="İki sıcak hava memesi yan yana iki tüpün içine iniyor ve geri kalkıyor"></picture>

**7–9. Kapatma ve kesme.** İlk çene ağzı sıkıp kaynatır ve kodu basar. İkincisi dikiş soğurken bir kez daha bastırır. Üçüncü modül fazla ucu keser.

<picture><source media="(prefers-reduced-motion: reduce)" srcset="gorseller/kapatma.jpg"><img src="gorseller/kapatma.webp" width="100%" alt="Çeneler tüpün ağzını sıkıyor, üçüncü modül ucunu kesiyor"></picture>

**10. Çıkış.** Pim tüpü alttan iter, süpürücü oluğa devirir. Turuncu kapak kapalıysa tüp tünelden çıkar; kalkıksa alttaki kuyuya düşer. Hava kesilince yay kapağı kuyuya açık tutar. Böylece denetlenmemiş tüp sağlamların arasına karışmaz.

<picture><source media="(prefers-reduced-motion: reduce)" srcset="gorseller/cikis-yakin.jpg"><img src="gorseller/cikis-yakin.webp" width="100%" alt="Turuncu kapak kapalıyken tüp tünelden çıkıyor, kapak kalkınca alttaki kuyuya düşüyor"></picture>

<details>
<summary><b>Tablanın altı</b>: kaldırma mili ve indeksleyici</summary>
<br>

<picture><source media="(prefers-reduced-motion: reduce)" srcset="gorseller/tabla-alti.jpg"><img src="gorseller/tabla-alti.webp" width="100%" alt="Tablanın altında kaldırma mili tüpü nozula çıkarıyor, indeksleyici tablayı döndürüyor"></picture>

</details>

<details>
<summary><b>Numaralı istasyonlar</b>: on istasyon tek karede</summary>
<br>

<img src="gorseller/calisma.gif" width="70%" alt="On istasyon numaralı; birinci tüp tünelden çıkıyor, ikincisi kuyuya düşüyor">

</details>

### Bir çevrimde ne oluyor?

Tabla 0,32 saniyede döner. En uzun iş dolum olduğu için makinanın hızını o belirler.

[![Bir çevrimde 14 hareketin zamanlaması](gorseller/zamanlama.png)](gorseller/zamanlama.svg)

<sub>Animasyonlar modelin kendi hareketinden üretildi ve hesaplanan hızdan yaklaşık 1,35 kat yavaş oynar.</sub>

## Özellikler

| Özellik | Değer |
|---|---|
| Tüp | Plastik ve lamine; Ø30, 35, 40 ve 50 mm |
| Ürün | Alkolsüz krem ve jel, 50–150 ml |
| Hız (hesap, ölçülmedi) | 50 ml'de 40, 100 ml'de 34, 150 ml'de 29 tüp/dakika |
| Tabla | Ø720 mm, 10 istasyon, kamlı indeksleyici |
| Dozaj | Ø50 mm piston, 90 mm strok, servo motor |
| Hazne | 35 litre |
| Isıtma | Sıcak hava, 2 × 2 kW |
| Dış ölçü | 1439 × 2163,5 × 2051,5 mm (modelde) |
| Ağırlık | 1.081 kg (modelde) |
| Başlıca malzemeler | Ürüne değen metal parçalar AISI 316L; tabla ve taşıyıcılar eloksallı EN AW-6082; saclar AISI 304; kolon ve çene gövdeleri S355 |

**Tüpün boyu değişince** tek el çarkı bütün üst takımı kaldırıp indirir. **Çapı değişince** yuva burçları, ısıtma memeleri, beşik oluğu, itici başı ve gerekirse nozul değişir. Dört çapın parçaları da bu depoda.

<table>
  <tr>
    <td width="50%"><a href="gorseller/kabinli.jpg"><img src="gorseller/kabinli.jpg" alt="Kabinli makina"></a></td>
    <td width="50%"><a href="gorseller/genel-kabinsiz.jpg"><img src="gorseller/genel-kabinsiz.jpg" alt="Kabinsiz makina: şase, tabla, hazne, kaset ve çıkış tüneli"></a></td>
  </tr>
  <tr>
    <td align="center"><sub>Kabinli</sub></td>
    <td align="center"><sub>Kabinsiz</sub></td>
  </tr>
</table>

## Gruplar

Resme tıklayınca grubun klasörü açılır; içinde parça adları, malzemeleri ve adetleri yazar.

<table>
  <tr>
    <td align="center" valign="top" width="50%"><a href="cizimler/1002-01-%C5%9Ease%20Grubu"><img src="gorseller/grup-01.jpg" width="400" alt="Şase"></a><br><b>Şase</b><br><sub>Kaynaklı gövde, göbek plakası ve su tavası</sub></td>
    <td align="center" valign="top" width="50%"><a href="cizimler/1002-02-Dolum%20Grubu"><img src="gorseller/grup-02.jpg" width="400" alt="Dolum"></a><br><b>Dolum</b><br><sub>Hazne, piston, yön vanası, nozul ve tüpü kaldıran servo</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%"><a href="cizimler/1002-03-Tabla%20Grubu"><img src="gorseller/grup-03.jpg" width="400" alt="Döner tabla"></a><br><b>Döner tabla</b><br><sub>Kamlı indeksleyici, Ø720 tabla ve 10 tüp yuvası</sub></td>
    <td align="center" valign="top" width="50%"><a href="cizimler/1002-04-%C3%9Cst%20Plaka%20Grubu"><img src="gorseller/grup-04.jpg" width="400" alt="Üst plaka"></a><br><b>Üst plaka</b><br><sub>Tek el çarkıyla kalkıp inen ortak taşıyıcı</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%"><a href="cizimler/1002-05-Is%C4%B1tma%20Grubu"><img src="gorseller/grup-05.jpg" width="400" alt="Isıtma"></a><br><b>Isıtma</b><br><sub>İki sıcak hava memesi, su soğutmalı halkalar</sub></td>
    <td align="center" valign="top" width="50%"><a href="cizimler/1002-06-%C3%87ene%20Grubu"><img src="gorseller/grup-06.jpg" width="400" alt="Çeneler"></a><br><b>Çeneler</b><br><sub>Kapatma, soğutma ve kesme için üç modül</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%"><a href="cizimler/1002-07-Y%C3%BCkleme%20Grubu"><img src="gorseller/grup-07.jpg" width="400" alt="Yükleme ve çıkış"></a><br><b>Yükleme ve çıkış</b><br><sub>Kaset, beşik, itici, yönlendirme, süpürücü ve oluk</sub></td>
    <td align="center" valign="top" width="50%"><a href="cizimler/1002-08-Kabin%20ve%20Pano%20Grubu"><img src="gorseller/grup-08.jpg" width="400" alt="Kabin ve çıkış tüneli"></a><br><b>Kabin ve çıkış tüneli</b><br><sub>Altı saydam kapı, pano, çıkış tüneli ve hatalı tüp kuyusu</sub></td>
  </tr>
</table>

## Patlatılmış görünüş

<picture><source media="(prefers-reduced-motion: reduce)" srcset="gorseller/patlatma.jpg"><img src="gorseller/patlatma.webp" width="100%" alt="Makina sekiz grubuna ayrılıyor, yeniden birleşiyor ve kabin üstüne iniyor"></picture>

[Grup adlarıyla, tek karede](gorseller/patlatilmis.jpg)

## Bağımsız denetim ne buldu?

Montajda ilişki hatası yok; vida dişi ve sıkı geçme dışında çakışma da yok. Modeli çizenlerden ayrı çalışan denetçiler yine de **11 kritik hata** buldu. Hepsi düzeltildi:

| Yer | Hata | Düzeltme |
|---|---|---|
| Dolum, yön vanası | Gömleğin nozul ağzı ters yanda: ürün nozula hiç akmaz | Ağız öbür yana alındı, akış iki konumda ışınla ölçüldü |
| Üst plaka, ray arabaları | M4 cıvatalar deliğin dibine vuruyor, plaka sıkılmaz | Baş yuvası 20 yerine 18,5 mm derin |
| Şase, su tavası | Tava, göbek plakasının takozlarına çarpıyor | Tavaya yakalı açıklıklar |
| Şase, ön takım plakası | M12 cıvatalar deliğin dibine vuruyor | Daha kısa cıvata, daha derin diş |
| Isıtma, meme ve halka | M4 vidalar aralığa sığmıyor, takılamıyor | Saplama ve somun |
| Yükleme, üfleme memesi | Yukarıdayken bile tüpün ağzına değiyor | Meme 8 mm kısaldı |
| Yükleme, Ø50 beşik oluğu | Tüp oluğa giremiyor: aralık 44,8 mm | Aralık 54,4 mm |
| Çıkış, ret klapesi | Hatalı tüp ayrılmıyor | Klape kalktı, tünelin tabanına ret kapağı geldi |
| Çıkış, ret kutusu | Sağlam tüp ret kutusuna düşüyor | Tek tünel ve altında kapalı kuyu |
| Çıkış, koruma kutusu | 203 mm'lik tüp içine değil üstüne düşüyor | Kutu kalktı, güvenliği tünel sağlıyor |
| Çıkış, oluk ağzı | Ø30 tüp 33 mm'lik boşluğa düşüp sıkışıyor | Oluğun ucu 13 mm uzatıldı |

Bu hataların çoğunu çakışma taraması göstermez: tarama parçaların çarpıştığını görür, işin yapılıp yapılmadığını görmez.

**Son satırdaki düzeltme bağımsız olarak yeniden denetlenmedi**, boşluklarını çizen üye ölçtü. Animasyonlar ve film bu düzeltmeden hemen önceki modeldendir.

## Dosyalar

| Klasör | İmalat parçası (çeşit) | Montaj |
|---|---:|---:|
| [Ana montaj](cizimler) | – | 1 |
| [1002-01-Şase Grubu](cizimler/1002-01-%C5%9Ease%20Grubu) | 11 | 1 |
| [1002-02-Dolum Grubu](cizimler/1002-02-Dolum%20Grubu) | 41 | 1 |
| [1002-03-Tabla Grubu](cizimler/1002-03-Tabla%20Grubu) | 21 | 2 |
| [1002-04-Üst Plaka Grubu](cizimler/1002-04-%C3%9Cst%20Plaka%20Grubu) | 17 | 1 |
| [1002-05-Isıtma Grubu](cizimler/1002-05-Is%C4%B1tma%20Grubu) | 22 | 1 |
| [1002-06-Çene Grubu](cizimler/1002-06-%C3%87ene%20Grubu) | 15 | 3 |
| [1002-07-Yükleme Grubu](cizimler/1002-07-Y%C3%BCkleme%20Grubu) | 80 | 1 |
| [1002-08-Kabin ve Pano Grubu](cizimler/1002-08-Kabin%20ve%20Pano%20Grubu) | 33 | 1 |
| **Toplam** | **240** | **12** |

- **240 çeşidin 27 tanesi** başka tüp ölçülerinin parçasıdır, biri de örnek boş tüptür; bunlar montajda takılı değildir.
- [1002-Sarf Malzemeler](cizimler/1002-Sarf%20Malzemeler): cıvata, rulman, silindir, motor gibi hazır parçalar. Bir kısmı üreticilerin paylaştığı modeller, bir kısmı sade temsil. Üretici modellerinin hakları üreticilerindedir.
- Malzeme listesi: [Excel](malzeme-listesi/malzeme-listesi.xlsx), ya da tarayıcıda [imalat parçaları](malzeme-listesi/imalat-parcalari.csv) ve [hazır parçalar](malzeme-listesi/hazir-parcalar.csv).
- [3B önizleme](3b/tup-dolum-makinasi.stl): GitHub'da fareyle çevrilir. Kabin ve küçük parçalar çıkarıldı, yüzeyler sadeleştirildi; ölçü almak için değildir.

## Nasıl açılır?

1. Depoyu indirin (yaklaşık 140 MB). Klasör düzenini ve dosya adlarını değiştirmeyin, montajlar parçaları bu düzenle bulur.
2. SolidWorks 2024 ya da daha yeni bir sürümle `cizimler/1002-Makina Montajı.SLDASM` dosyasını açın.

Dosya adları koddur: `1002-03-001`, 1002 numaralı makinanın 03 grubundaki 001 numaralı parçadır. Adların karşılığı grup sayfalarında ve malzeme listesindedir.

## Bilinen sınırlar

- **Gerçek tüple ve ürünle hiçbir şey denenmedi.** Kapatmanın sonucu, dolumda sıçrama ve tüpün çıkıştaki yolu deneme ister.
- **Çıkışın hız aralığı dar.** Süpürücü hesapta saniyede 325–375 mm arasında kalmalı; hatalı tüpün yolu yalnız 300 mm'de hesaplandı.
- **Risk değerlendirmesi yapılmadı.** Tünelin ucundan tehlikeli bölgeye en kısa yol modelde 863 mm; bunun yeterli olup olmadığına risk değerlendirmesi karar verir.
- **Modelde yok:** hortum, kablo, su ve hava hattı, pano içi, algılayıcıların çoğu, kapı kilitleri ve contaları.
- **Teknik resim, kontrol yazılımı ve maliyet hesabı yok.**

## Diğer depolarımız

- [rotary-sivi-dolum-makinasi](https://github.com/TurkisiEngineering/rotary-sivi-dolum-makinasi): döner tablalı şişe dolum ve kapak kapatma makinası, SolidWorks dosyalarıyla
- [turkisi-cad-agent](https://github.com/TurkisiEngineering/turkisi-cad-agent): mekanik CAD için yapay zekâ ajanı
- [turkisi-cad-hub](https://github.com/TurkisiEngineering/turkisi-cad-hub): topluluk, yayınlar ve kurs. Sorularınızı [Discussions](https://github.com/TurkisiEngineering/turkisi-cad-hub/discussions) bölümüne yazabilirsiniz.

## English summary

A 10-station rotary machine that fills and heat-seals plastic and laminate tubes (Ø30–50 mm, 50–150 ml). It was designed with Claude AI driving SolidWorks 2024 through its COM API. Ahmet Talha Olmuştur set the requirements and made the main decisions; Claude did the research, calculations and modelling in about 27 hours. The repository contains the full native assembly (1,566 components), a bill of materials and a [3D preview you can rotate in the browser](3b/tup-dolum-makinasi.stl). Independent review agents found 11 critical design errors, most of which an interference check does not show. All were corrected; the last fix has not been independently re-checked. **This is a design study, not ready for manufacturing**: no prototype was built, and the speeds (29–40 tubes per minute) are calculated, not measured.
