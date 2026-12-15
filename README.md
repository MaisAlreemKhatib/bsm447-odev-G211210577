# Pist Puanı

Pist Puanı, 2025 Formula 1 pilotlar sıralamasını gösteren bir React Native ve Expo uygulamasıdır. Kullanıcı pilotları arayabilir, puan farklarını inceleyebilir ve seçtiği pilotları telefonuna kaydedebilir.

## Ödev bilgileri

| Alan | Bilgi |
| --- | --- |
| Ders | BSM447 Mobil Uygulama Geliştirme |
| Dönem | 2026–2027 Güz |
| Öğrenci | Meys Elrim İSAELHATİB |
| Öğrenci numarası | G211210577 |
| Konu ve varyant | K15-a · Formula 1 Puan Durumu · 2025 pilotlar |
| Ek kural 3 | Listenin üstünde “N kayıt” görünür. Sayı aramayla güncellenir. Eşleşme yoksa “Sonuç bulunamadı” yazılır. |
| Kalıcı veri yöntemi | AsyncStorage |

## Uygulama ekranları

- **Liste:** Her pilotun sırasını, adını, puanını ve liderle puan farkını gösterir. İlk üç pilot altın, gümüş ve bronz rozetle işaretlenir. Arama kutusu ad veya soyada göre büyük/küçük harfe duyarsız çalışır.
- **Detay:** Pilota dokunulduğunda galibiyet sayısı, uyruk, takım ve liderle puan farkı gösterilir. Pilot bu ekrandan kaydedilebilir veya kaydedilenlerden çıkarılabilir.
- **Kaydedilenler:** Telefona kaydedilen pilotları listeler. Kayıtlar uygulama kapatılıp yeniden açıldığında korunur.

Liste ve Kaydedilenler alt sekmelerdir. Detay ekranı bu sekmelerin üzerinde açılır. Seçilen pilot ve liderin puanı, Detay ekranına navigasyon parametreleriyle aktarılır.

## Veri kaynağı

Uygulama açıldığında `useEffect` içinde `fetch` ile [Jolpica F1 API’sinden 2025 pilot sıralaması](https://api.jolpi.ca/ergast/f1/2025/driverstandings/) alınır.

Pilotlar `MRData.StandingsTable.StandingsLists[0].DriverStandings` dizisinden okunur. `FlatList` her pilotu `Driver.driverId` ile tanır. Liderin puanı tam sıralamadan alındığı için arama sırasında da puan farkı doğru hesaplanır. İstek başarısız olursa “Tekrar dene” düğmesiyle veri yeniden istenir.

## Çalıştırma

Proje klasöründe aşağıdaki komutları sırayla çalıştırın:

```sh
npm ci
npx expo-doctor
npx expo start
```

Telefon ve bilgisayar aynı ağa bağlıyken terminaldeki QR kodunu Expo Go ile okutun.

## Android APK

[Pist Puanı APK’sını indir ve kur](https://expo.dev/accounts/mais_02/projects/bsm447-odev-G211210577/builds/74d1f2b7-526a-41f1-8a41-617e5f3d0acd)

## Ekran görüntüleri

| Liste | Detay | Kaydedilenler |
| --- | --- | --- |
| ![2025 pilot sıralaması](ekranlar/liste.png) | ![Pilot detayı](ekranlar/detay.png) | ![Kaydedilen pilotlar](ekranlar/kaydedilenler.png) |

## Ekran kaydı

[Üç ekranı gösteren kısa uygulama videosunu izle](https://drive.google.com/file/d/12jULmhXNwkt4pz_UtY4rakpwExvkDBSC/view?usp=sharing)