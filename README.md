# Fieldwatch

[![RSI-1 imzalar─▒ desteklenir](https://raw.githubusercontent.com/OffGridPete/radio-signature-interchange/main/badges/RSI.svg)](https://github.com/OffGridPete/radio-signature-interchange)

Fieldwatch'u, telefonumun alg─▒layabildi─şi Wi-Fi eri┼şim noktalar─▒n─▒ ve Bluetooth LE cihazlar─▒n─▒ g├Ârmek i├ğin ki┼şisel bir ara├ğ olarak geli┼ştirdim; b├Âylece ├ğevremde nelerin ├ğal─▒┼şt─▒─ş─▒n─▒ daha iyi anlayabildim. Tamamen pasiftir ve yaln─▒zca dinler. Dongle yok, hesap yok, arka u├ğ sunucu yok. Sahada ├ğevrimd─▒┼ş─▒ ├ğal─▒┼ş─▒r.

Hedeflerim ┼şunlard─▒: modern ve kullan─▒m─▒ kolay bir aray├╝z; esnek, ├Âzelle┼ştirilebilir g├Âr├╝n├╝mler; yaln─▒zca ├Ânemli olan─▒ g├Ârmemi sa─şlayan bir filtreleme motoru; m├╝mk├╝n oldu─şunca ├ğok radyo kayna─ş─▒n─▒ tan─▒yabilmem ve an─▒nda yenilerini ekleyebilmem i├ğin geni┼şletilebilir bir imza k├╝t├╝phanesi; ve g├Âzlemlenenlerin raporlar─▒n─▒ ├╝retebilme.

Bir s├╝redir kullan─▒p ├╝zerinde geli┼ştiriyorum ve yeterince faydal─▒ oldu─şu i├ğin payla┼şmak istedim.

Bu bir hobi projesi ÔÇö bo┼ş zamanlar─▒mda e─şlencesine yapt─▒─ş─▒m bir ┼şey. Fieldwatch arka ucu yok. Reklam yok. Her ┼şey telefonda kal─▒r. Kaynak ve yan y├╝kleme dosyalar─▒ bu depodad─▒r (`dist/` i├ğinde APK, talimat kart─▒ ve k─▒lavuz).

Bir hata, sa├ğma bir ┼şey fark ederseniz ya da bir ├Âzellik fikriniz varsa ÔÇö uygulamada ya da belgelerde ÔÇö l├╝tfen [bu depoda bir issue a├ğ─▒n](https://github.com/ptmy53/Fieldwatch/issues). Daha iyisini b├Âyle yap─▒yoruz. Umar─▒m sizin i├ğin de benim kadar faydal─▒ olur. Nas─▒l gitti─şini duymak isterim.

**Sadece kurmak m─▒ istiyorsunuz?** [Fieldwatch.apk](https://github.com/ptmy53/Fieldwatch/raw/main/dist/Fieldwatch.apk) dosyas─▒n─▒ indirin. Talimat kart─▒ ve k─▒lavuz: [instruction.txt](https://github.com/ptmy53/Fieldwatch/raw/main/dist/instruction.txt), [Fieldwatch_User_Manual.pdf](https://github.com/ptmy53/Fieldwatch/raw/main/dist/Fieldwatch_User_Manual.pdf). [Yenilikler](CHANGELOG.md), her derleme i├ğin de─şi┼şiklik g├╝nl├╝─ş├╝d├╝r. APK ad─▒n─▒ `Fieldwatch.apk` olarak b─▒rak─▒n. GitHub dosyan─▒n ├Ânizleme i├ğin ├ğok b├╝y├╝k oldu─şunu s├Âyleyebilir ÔÇö bu onlar─▒n g├Âr├╝nt├╝leyicisidir; ─░ndir'i kullan─▒n.

Fieldwatch'ta ├ğok fazla ├Âzellik var. Kapsaml─▒ bir kullan─▒c─▒ k─▒lavuzu yazd─▒m; uygulamadan en iyi ┼şekilde yararlanmak i├ğin [indirmenizi](https://github.com/ptmy53/Fieldwatch/raw/main/dist/Fieldwatch_User_Manual.pdf) ├Âneririm.

**G├╝ncel kal─▒n.** Fieldwatch Play Store'da de─şil. Kurulduktan sonra, telefon ├ğevrimi├ğiyken uygulamay─▒ a├ğmak GitHub'da daha yeni bir derleme olup olmad─▒─ş─▒n─▒ kontrol eder. Varsa Fieldwatch s├╝r├╝m notlar─▒n─▒ g├Âsterir. ┼Şimdi g├╝ncelle onu indirir. Android yine de kurulumu onaylaman─▒z─▒ ister. Sonra, o derlemeyi daha yenisi yay─▒nlanana kadar bir kenara koyar. Kendiniz bakmak isterseniz Ayarlar'da G├╝ncelleme denetle vard─▒r. [Obtainium](https://github.com/ImranR98/Obtainium) h├ól├ó https://github.com/ptmy53/Fieldwatch adresini izleyebilir.

**Resmi derlemeler.** Tek resmi Fieldwatch derlemeleri bu depodaki s├╝r├╝mlerdir. Di─şer derlemeler ve ├ğeviriler Off Grid Pete LLC taraf─▒ndan yap─▒lmaz veya incelenmez.

## Telefonda

<table>
  <tr>
    <td align="center" valign="top" width="33%">
      <img src="docs/readme/signatures.png" width="200" alt="S─▒n─▒fa g├Âre grupland─▒r─▒lm─▒┼ş imza k├╝t├╝phanesi">
      <br><strong>─░mzalar</strong>
      <br>250'den fazla imza, s─▒n─▒flara ayr─▒lm─▒┼ş. Uyar─▒ almak i├ğin birini i┼şaretleyin ya da kendinizinkini ekleyin.
    </td>
    <td align="center" valign="top" width="33%">
      <img src="docs/readme/floods.png" width="200" alt="E┼şle┼ştirme ta┼şk─▒n─▒ uyar─▒s─▒">
      <br><strong>Bluetooth ta┼şk─▒nlar─▒</strong>
      <br>Ayn─▒ ses y├╝ksekli─şinde yeni e┼şle┼ştirme adreslerinden olu┼şan bir patlama. Duyuru arac─▒ adland─▒rmaz.
    </td>
    <td align="center" valign="top" width="33%">
      <img src="docs/readme/gnss-warning.png" width="200" alt="Olas─▒ GPS paraziti uyar─▒s─▒">
      <br><strong>GPS</strong>
      <br>Bu telefonun GPS'i parazit anlam─▒na gelebilecek ┼şekilde de─şi┼şti─şinde uyar─▒. Bunun nereden geldi─şini s├Âylemez.
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="docs/readme/trusted.png" width="200" alt="G├╝venilir a─şlar uyar─▒ anahtarlar─▒">
      <br><strong>G├╝venilir a─şlar</strong>
      <br>─░┼şaretledi─şiniz bir Wi-Fi ad─▒ daha zay─▒f, yeni bir ├╝reticiden ya da al─▒┼ş─▒lm─▒┼ş yerlerinden uzakta geri d├Ânerse uyarabilir.
    </td>
    <td align="center" valign="top">
      <img src="docs/readme/cameras.png" width="200" alt="Bilinen kamera listeleri">
      <br><strong>Bilinen kameralar</strong>
      <br>Plaka okuyucular ve di─şer sens├Ârlerin kay─▒tl─▒ listeleri. Bu i┼şaretler, telefonun duydu─şu radyolarla birlikte haritada durur.
    </td>
    <td align="center" valign="top">
      <img src="docs/readme/map.png" width="200" alt="Haritada radyolarla canl─▒ yol">
      <br><strong>Canl─▒ harita</strong>
      <br>Telefonun duyduklar─▒, y├╝r├╝d├╝─ş├╝n├╝z yol ├╝zerinde.
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="docs/readme/hunt.png" width="200" alt="Ses y├╝ksekli─şi ve ─▒s─▒ bulutuyla Hunt ekran─▒">
      <br><strong>Hunt</strong>
      <br>Bir Bluetooth radyoyu ses y├╝ksekli─şine g├Âre y├╝r├╝yerek bulun. Daha s─▒cak renk, bu telefonun onu daha g├╝├ğl├╝ duydu─şu yerdir.
    </td>
    <td align="center" valign="top">
      <img src="docs/readme/filters.png" width="200" alt="Filtre ├Ân ayarlar─▒">
      <br><strong>Filtreler</strong>
      <br>Listeyi Wi-Fi veya Bluetooth'a, g├╝├ğl├╝ sinyale, sizinle hareket edene ya da yeni olana daralt─▒n.
    </td>
    <td align="center" valign="top">
      <img src="docs/readme/reports.png" width="200" alt="Bir oturum i├ğin raporlar">
      <br><strong>Raporlar</strong>
      <br>Bir oturum; brifing, yol, d─▒┼şa aktar─▒m ve ba┼şka bir oturumla kar┼ş─▒la┼şt─▒rma tutar.
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="docs/readme/cell-warning.png" width="200" alt="Bu telefonun bu konumda daha ├Ânce kullanmad─▒─ş─▒ bir h├╝creye ba─şland─▒─ş─▒ uyar─▒s─▒">
      <br><strong>H├╝cre ba─şlant─▒s─▒</strong>
      <br>Bu telefon bu konumda daha ├Ânce kullanmad─▒─ş─▒ bir h├╝creye ba─şland─▒─ş─▒nda uyar─▒. Bir neden s├Âylemez. G├Ârseldeki say─▒lar ├Ârnektir.
    </td>
    <td align="center" valign="top">
      <img src="docs/readme/drone-swarm.png" width="200" alt="Drone s├╝r├╝s├╝ alg─▒land─▒ uyar─▒s─▒">
      <br><strong>Drone s├╝r├╝s├╝ alg─▒lama</strong>
      <br>Remote ID, belirledi─şiniz zaman penceresinde yeni dronlar alg─▒lad─▒─ş─▒nda uyar─▒r. Drone ├ğevre alg─▒lama, Remote ID kullanan bir drone se├ğti─şiniz mesafenin i├ğindeyken uyar─▒r: 100 m, 250 m, 500 m veya 1 km.
    </td>
    <td align="center" valign="top">
      <img src="docs/readme/tracker.png" width="200" alt="Sizinle ayr─▒lm─▒┼ş etiket uyar─▒s─▒">
      <br><strong>Takip├ği izleme</strong>
      <br>Bir etiket sahibinden uzakta oldu─şunu s├Âyledi─şinde, telefonunuz onu 30 dakika boyunca 20 dakikadan uzun bo┼şluk olmadan duydu─şunda ve en az 100 m arayla ├╝├ğ yerde duydu─şunda uyar─▒r.
    </td>
  </tr>
</table>

Tek telefon. Wi-Fi, Bluetooth LE, bu telefonun GPS'i ve bu telefonun h├╝cre ba─şlant─▒s─▒. Harita ve oturum cihazda kal─▒r.

## Teknik makaleler

Bunlar Fieldwatch'un daha uzun yaz─▒lar─▒d─▒r: her birinin ne ├Âl├ğt├╝─ş├╝ ve bir uyar─▒n─▒n ne anlama gelmesine izin verildi─şi. ─░mza dosyas─▒n─▒n kendi deposu vard─▒r. Kullan─▒c─▒ k─▒lavuzu nas─▒l yap─▒l─▒r rehberi olarak kal─▒r. Her makale kendi ba┼ş─▒na okunabilir.

- [Radio signature interchange](https://github.com/OffGridPete/radio-signature-interchange). Fieldwatch, uygulamalar─▒n bilinen radyo k├╝t├╝phanelerini payla┼şabilmesi i├ğin bu ├Âneriyi kullan─▒r.
- [Wi-Fi ve Bluetooth'u bilinen radyolar i├ğin taramak](docs/papers/Fieldwatch_Scanning_and_Signatures.pdf). Radyolarla dolu bir yer ve h├ól├ó okunabilir kalmas─▒ gereken bir liste.
- [Ta┼şk─▒n izleme](docs/papers/Fieldwatch_Flood_Monitoring.pdf). Radyo listesi, bir ki┼şinin okuyabilece─şi liste olmaktan ├ğ─▒kt─▒─ş─▒nda.
- [Elinizdeki telefonda GNSS izleme](docs/papers/Fieldwatch_GNSS_Monitoring.pdf). Konum k├Ât├╝le┼şti─şinde ve bir telefonun bunun hakk─▒nda ne s├Âylemesine izin verildi─şi.
- [G├╝venilir a─şlar](docs/papers/Fieldwatch_Trusted_Networks.pdf). Wi-Fi listesindeki tan─▒d─▒k bir ad ve kimse ba─şlanmadan ├Ânce bir taraman─▒n ne s├Âyleyebilece─şi.
- [H├╝cre ba─şlant─▒s─▒ izleme](docs/papers/Fieldwatch_Cell_Connection_Monitoring.pdf). Telefondaki ├ğubuklar ve arkalar─▒ndaki h├╝crenin kayd─▒ yok.

## G├╝venlik ve sorumluluk reddi

Bu bir hobi projesidir, MIT Lisans─▒ alt─▒nda oldu─şu gibi sunulur. Yapmadan ├Ânce bilmeniz gereken birka├ğ ┼şey:

- Kullan─▒m riski size aittir. Fieldwatch'u kullanmak sizin sorumlulu─şunuzdad─▒r. Yasalar─▒n izin verdi─şi azami ├Âl├ğ├╝de Off Grid Pete LLC, kullan─▒m─▒ndan do─şan dolayl─▒, ar─▒zi, ├Âzel, sonu├ğsal veya cezai zararlardan sorumlu de─şildir.
- Takip├ğilerin, kameralar─▒n, etiketlerin, eri┼şim noktalar─▒n─▒n veya ba┼şka herhangi bir cihaz─▒n bulunaca─ş─▒, adland─▒r─▒laca─ş─▒ veya bildirilece─şi garantisi yoktur. Kapal─▒, yaln─▒zca h├╝cresel, uykuda, rastgelele┼ştirilmi┼ş, sessiz olan ya da bu cihaz─▒n i┼şletim sisteminin a├ğ─▒─şa ├ğ─▒kard─▒─ş─▒ alan─▒n d─▒┼ş─▒ndaki radyolar g├Âr├╝nmez. Her telefonun kendi radyolar─▒, bellenimi, tarama kotalar─▒ ve OEM pil politikalar─▒ vard─▒r. Yaz─▒l─▒m bu s─▒n─▒rlar─▒ a┼şamaz.
- Desen e┼şle┼şmeleri, GPS birlikte hareket ("Sizinle hareket ediyor" / "olas─▒ takip"), Debrief dili ve AI Export ├ğ─▒kt─▒s─▒ hipotezdir ÔÇö kimlik, hukuki bulgu veya eksiksiz bir RF yakalamas─▒ de─şildir. Bu uygulamay─▒ ve bu belgeyi nas─▒l kulland─▒─ş─▒n─▒zdan ve yerel yasaya uyman─▒zdan yaln─▒zca siz sorumlusunuz. Yaz─▒l─▒m─▒ veya bu k─▒lavuzu kullanarak bu ┼şartlar─▒ ve MIT Lisans─▒'n─▒ kabul etmi┼ş olursunuz.
- Etiketleme a├ğ─▒ksa konum verisi, duyulma an─▒ndaki bu telefondur ÔÇö di─şer radyo de─şil. Fieldwatch sunucusu yoktur. Damgalar siz payla┼şana kadar cihazda kal─▒r. G├╝nl├╝kler, Gizlilik modu ekran─▒ ve oturum raporlar─▒n─▒ maskeleyse bile tam koordinatlar─▒ tutar. Debrief, G├╝nl├╝─ş├╝ payla┼ş, AI Export (oturum veya tek radyo) ve radyo detay─▒ Metin olarak payla┼ş bu yolu telefondan ├ğ─▒karabilir. ├çevrimi├ği yer adlar─▒, Fieldwatch bulutu de─şil, sistem co─şrafi kodlay─▒c─▒s─▒n─▒ (├ğo─şunlukla OEM / Google a─ş─▒) kullan─▒r. Bu dosyalar─▒ nas─▒l saklad─▒─ş─▒n─▒z, payla┼şt─▒─ş─▒n─▒z veya yay─▒mlad─▒─ş─▒n─▒z sizin sorumlulu─şunuzdad─▒r.

## Telefona kurun

Telefonda kurulum dosyalar─▒ deponun k├Âk├╝nde de─şil [`dist/`](https://github.com/ptmy53/Fieldwatch/tree/main/dist) i├ğindedir:

- [Fieldwatch.apk](https://github.com/ptmy53/Fieldwatch/raw/main/dist/Fieldwatch.apk)
- [instruction.txt](https://github.com/ptmy53/Fieldwatch/raw/main/dist/instruction.txt)
- [Fieldwatch_User_Manual.pdf](https://github.com/ptmy53/Fieldwatch/raw/main/dist/Fieldwatch_User_Manual.pdf)

APK ad─▒n─▒ de─şi┼ştirmeyin. `Fieldwatch.apk` dosyas─▒n─▒ Dosyalar'dan (veya Dosyalar─▒m) a├ğ─▒n. Android isterse o uygulamadan kuruluma izin verin.

| Dosya | Ne oldu─şu |
|---|---|
| `dist/Fieldwatch.apk` | Yan y├╝kleme APK's─▒ |
| `dist/fieldwatch-signatures.json` | 1.1.11 GitHub g├╝ncellemesi i├ğin stok katalog (katalog 77) |
| `dist/fieldwatch-signatures-v2.json` | 1.1.12 - 1.1.44 GitHub g├╝ncellemesi i├ğin stok katalog |
| `dist/fieldwatch-signatures.rsi` | 1.2.0 GitHub g├╝ncellemesi i├ğin stok katalog |
| `dist/fieldwatch-sensors.geojson.gz` | Di─şer sens├Ârler listesi. OpenStreetMap katk─▒da bulunanlar, ODbL 1.0. Bkz. `dist/fieldwatch-sensors.txt` |
| `dist/instruction.txt` | ─░zinler, ilk a├ğ─▒l─▒┼ş |
| `dist/Fieldwatch_User_Manual.pdf` | Kullan─▒c─▒ k─▒lavuzu |
| [`CHANGELOG.md`](CHANGELOG.md) | Her derlemedeki yenilikler |
| `LICENSE` | MIT Lisans─▒ |
| `NOTICE` | ├£├ğ├╝nc├╝ taraf at─▒flar─▒ |

Android 10+. APK'y─▒ a├ğmak i├ğin kulland─▒─ş─▒n─▒z uygulamadan kuruluma izin verin. Play Protect, Play'den gelmedi─şi i├ğin uyarabilir ÔÇö beklenen durumdur. Tam ad─▒mlar `instruction.txt` i├ğindedir. Android, Fieldwatch tarama yaparken bir bildirim g├Âsterir; b├Âylece ekran kapal─▒yken tarama s├╝rd├╝r├╝lebilir. Uyar─▒ bildirimlerini reddedip uygulamay─▒ yine de kullanabilirsiniz.

```bash
adb install -r dist/Fieldwatch.apk
```

### 1.0.4 veya ├Âncesinden y├╝kseltme ÔÇö Fieldwatch art─▒k ger├ğek bir yay─▒nc─▒ sertifikas─▒na sahip (tek seferlik yeniden kurulum)

Bu s├╝r├╝m, APK'n─▒n nas─▒l imzaland─▒─ş─▒ konusunda biraz daha profesyonel. Android, telefonun "bu g├╝ncelleme zaten sahip oldu─şum uygulamayla ayn─▒ yay─▒nc─▒dan m─▒?" diyebilmesi i├ğin her uygulamaya bir sertifika ekler. 1.0.4'e kadar Fieldwatch, derleme ara├ğlar─▒n─▒n sundu─şu genel Android geli┼ştirici sertifikas─▒n─▒ kullan─▒yordu. ├£zerinde ├ğal─▒┼ş─▒rken bu normaldir; ancak yan y├╝klenen bir APK'y─▒ tarayan ki┼şiler (ve baz─▒ taray─▒c─▒lar) bunu i┼şaretler: herkese a├ğ─▒k bir derleme hata ay─▒klama art─▒─ş─▒ gibi g├Âr├╝nmemelidir. 1.0.5 bunun yerine Off Grid Pete LLC sertifikas─▒yla imzalanm─▒┼şt─▒r. Ayn─▒ hobi uygulamas─▒; dosyada art─▒k taray─▒c─▒lar─▒n kontrol edebilece─şi bir yay─▒nc─▒ ad─▒ var. Parmak izini kar┼ş─▒la┼şt─▒rmak isterseniz `instruction.txt` i├ğindedir.

Tek seferlik sorun ┼şudur: Telefon yeni sertifikay─▒ farkl─▒ bir yay─▒nc─▒ olarak g├Âr├╝r, bu y├╝zden 1.0.5'i 1.0.4 veya ├Âncesinin ├╝zerine kurmaz. Eski Fieldwatch'u kald─▒r─▒r, sonra bu APK'y─▒ kurars─▒n─▒z. Bundan sonra sonraki s├╝r├╝mler ayn─▒ sertifikay─▒ kullan─▒r, yani normal g├╝ncellemeler yine ├ğal─▒┼ş─▒r. 1.2.5 i├ğin kald─▒rman─▒z gerekmeyecek.

Kald─▒rma, telefondaki verileri siler. ─░mza eklediyseniz, Ayarlar─▒ de─şi┼ştirdiyseniz, radyolar─▒ adland─▒rd─▒ysan─▒z veya filtre ├Ân ayarlar─▒ kaydettiyseniz ├Ânce ┼şunu yap─▒n: Ayarlar ÔåÆ **─░mzalar─▒ d─▒┼şa aktar** ve **Ayarlar─▒ d─▒┼şa aktar**. Bu iki dosyay─▒ sonradan ula┼şabilece─şiniz bir yere kaydedin/payla┼ş─▒n. Bunlar g├╝nl├╝k de─şildir ve GPS de─şildir. Sonra kald─▒r─▒n (Fieldwatch simgesine uzun bas─▒n ya da `adb uninstall app.fieldwatch`), 1.0.5'i kurun, a├ğ─▒n, sorumluluk reddinden ge├ğin ve **─░mzalar─▒ i├ğe aktar** ile **Ayarlar─▒ i├ğe aktar** kullan─▒n. Hi├ğ ├Âzelle┼ştirmediyseniz d─▒┼şa aktarmay─▒ atlay─▒p sadece kald─▒r─▒p kurabilirsiniz.

## Fieldwatch ne de─şildir

- Wi-Fi istemcileri, yaln─▒zca probe istasyonlar─▒ veya 802.11 monitor modu de─şil
- Bluetooth Classic sorgulamas─▒ de─şil (HC-05 / HC-06 g├Âr├╝nmez)
- H├╝cresel de─şil
- Y├Ân bulma de─şil

---

1.2.14'e kadar ad─▒ Spectre idi. Daha sonra bu ad─▒n ba┼şka bir uygulama taraf─▒ndan kullan─▒ld─▒─ş─▒n─▒ ├Â─şrendim, bu y├╝zden ikisinin kar─▒┼şmamas─▒ i├ğin ad─▒n─▒ Fieldwatch olarak de─şi┼ştirdim. Ayn─▒ saha arac─▒, yeni uygulama kimli─şi (`app.fieldwatch`), MIT Lisans─▒. Fieldwatch'u kurmak telefondaki Spectre'u de─şi┼ştirmez; ayr─▒ bir uygulamad─▒r.

## Telif hakk─▒ ve lisans

Telif hakk─▒ (c) 2026 Off Grid Pete LLC.

FieldwatchÔäó Off Grid Pete LLC'nin ticari markas─▒d─▒r. Tescil beklemededir.

Fieldwatch kaynak kodu [MIT Lisans─▒](LICENSE) alt─▒nda lisanslanm─▒┼şt─▒r. AndroidX, Kotlin ve ilgili k├╝t├╝phaneler Apache-2.0 olarak kal─▒r. `radiodb.bin` i├ğindeki IEEE ve Bluetooth SIG atanm─▒┼ş numara tablolar─▒ bu kurulu┼şlar─▒n ko┼şullar─▒na tabidir. Bkz. [NOTICE](NOTICE).
