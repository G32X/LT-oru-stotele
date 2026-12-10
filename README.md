# Lietuvos orų stotelė – programinės įrangos atnaujinimai ir atviri duomenys

Šiame repo yra sukompiliuota „Lietuvos orų stotelė“ programa Waveshare ESP32-S3-Touch-LCD-7B ekraniukui (`firmware.bin`, `version.json`).
Ekraniukai ją atsisiunčia per Wi-Fi: **Nustatymai → Programinė įranga**.

## Galimybės

- **Orų žemėlapis:** temperatūra, vėjas, krituliai iki 24 valandų į priekį, kritulių radaras (2 val. istorija), upės ir ežerai.
- **Prognozė** pasirinktai vietovei (2324 LHMT vietovės): dabar, kas valandą 48 val. ir 7 dienoms.
- **Faktiniai orai:** paskutinis artimiausios LHMT automatinės meteorologijos stoties (AMS) matavimas. Paspaudus kortelę
  atsiveria visi dydžiai: temperatūra, jutiminė temperatūra, drėgmė, rasos taškas, vėjas ir gūsiai, slėgis, krituliai,
  debesuotumas, sniego danga.
- **Pavojingų reiškinių įspėjimai** (LHMT, per MeteoAlarm) pasirinktos vietovės apskričiai: ženklas žemėlapio kampe,
  paspaudus – aprašymas ir rekomendacijos.
- **Išorinis jutiklis** (pasirinktinai, ESP-NOW): temperatūra ir drėgmė, 24 val. ir 7 dienų grafikai, žemiausios ir aukščiausios reikšmės.
- Mėnulio fazė, dienos ilgumas, šviesi ir tamsi tema, užsklanda, automatiniai atnaujinimai per Wi-Fi.

## Įrašymas per USB (naujam ekraniukui)

Naują ekraniuką galima užprogramuoti tiesiai iš naršyklės: **<https://g32x.github.io/LT-oru-stotele/>**
(Chrome arba Edge kompiuteryje, ekraniukas prijungtas USB-C laidu). Galima tik atnaujinti programą
(nustatymai išlieka) arba įrašyti iš naujo (ištrinami visi nustatymai ir Wi-Fi tinklai).

## Ekrano kopijos

| | |
|---|---|
| ![Pradžios ekranas](screenshots/00-pradzia.png) | ![Orai](screenshots/01-orai.png) |
| Pradžios ekranas | Orų žemėlapis ir dabartiniai orai |
| ![Vėjas ir valandinė prognozė](screenshots/02-vejas-valandos.png) | ![Krituliai ir savaitė](screenshots/03-krituliai-savaite.png) |
| Vėjo žemėlapis ir valandinė prognozė | Kritulių žemėlapis ir savaitės prognozė |
| ![Faktiniai orai](screenshots/12-faktiniai-orai.png) | ![Pavojingi reiškiniai](screenshots/13-ispejimai.png) |
| Faktiniai orai: visi artimiausios AMS matavimai | Pavojingų reiškinių įspėjimai |
| ![Išorinis jutiklis, 24 valandos](screenshots/14-jutiklis-24h.png) | ![Išorinis jutiklis, 7 dienos](screenshots/15-jutiklis-7d.png) |
| Išorinis jutiklis: 24 valandų grafikai, aukščiausia ir žemiausia temperatūra, didžiausia ir mažiausia drėgmė (pavyzdiniai kambario duomenys) | Išorinis jutiklis: 7 dienų grafikai (pavyzdiniai kambario duomenys) |
| ![Radaras](screenshots/04-radaras.png) | ![Upės ir ežerai](screenshots/10-upes-ezerai.png) |
| Kritulių radaras: EUMETNET OPERA su LHMT radarais (2 val. istorija, lietus ir sniegas, atnaujinama kas 10 min.) | Upės ir ežerai: 97 LHMT vandens matavimo stotys, vandens lygis ir temperatūra, 7 dienų grafikai, nuspalvinti pagal reikšmę |
| ![Žemėlapio režimai](screenshots/11-rezimai.png) | ![Paieška](screenshots/05-paieska.png) |
| Žemėlapio režimų sąrašas | Vietovės paieška (2324 LHMT vietovės, taip pat upės ir ežerai) |
| ![Šviesi tema](screenshots/08-sviesi-orai.png) | ![Šviesi tema, radaras](screenshots/09-sviesi-radaras.png) |
| Šviesi tema | Šviesi tema: radaras ir savaitės prognozė |
| ![Nustatymai](screenshots/07-nustatymai.png) | ![Užsklanda](screenshots/06-uzsklanda.png) |
| Nustatymai: ryškumas, užsklanda, tema, išorinis jutiklis, atnaujinimai | Užsklanda |

## Orų duomenys (LHMT, CC BY-SA 4.0)

Prognozės, faktiniai stebėjimai, hidrologiniai matavimai (vandens lygis ir temperatūra) ir vietovių bei stočių sąrašai gaunami iš
**Lietuvos hidrometeorologijos tarnybos prie Aplinkos ministerijos (LHMT)**: <https://api.meteo.lt>.

Duomenys naudojami pagal licenciją **Creative Commons Priskyrimas–Analogiškas platinimas 4.0 tarptautinė (CC BY-SA 4.0)**:
<https://creativecommons.org/licenses/by-sa/4.0/legalcode.lt>.

Duomenys yra pakeisti:
- reikšmės suapvalintos;
- parenkama artimiausia prognozės valanda;
- duomenys sugrupuoti pagal dienas;
- duomenys pavaizduoti ikonomis, grafiku ir žemėlapyje;
- vandens lygio ir temperatūros pokytis apskaičiuotas per parą.

Ekraniuke rodomi išvestiniai orų duomenys taip pat platinami pagal CC BY-SA 4.0.

Duomenys teikiami „tokie, kokie yra“, be jokių garantijų. LHMT neatsako už duomenų tikslumą ir jų naudojimo pasekmes.
LHMT šio produkto neremia ir su juo nesusijusi.

### Programinėje įrangoje įdiegti LHMT duomenys

Programinėje įrangoje įdiegti du LHMT sąrašai, jie čia pateikti atvirai pagal **CC BY-SA 4.0**:

| Failas | Turinys | Šaltinis | Pakeitimai |
|---|---|---|---|
| [`places.csv`](places.csv) | 2324 Lietuvos vietovės: kodas, pavadinimas, savivaldybė, koordinatės | <https://api.meteo.lt/v1/places> | atrinktos Lietuvos vietovės, surikiuotos pagal pavadinimą, pridėtas paieškos raktas `search_key` (be diakritikų) |
| [`stations.csv`](stations.csv) | 52 LHMT meteorologijos stotys: kodas, pavadinimas, koordinatės | <https://api.meteo.lt/v1/stations> | konvertuota į CSV |

## Kiti duomenys

- **Pavojingų reiškinių įspėjimai:** LHMT įspėjimai, gaunami per MeteoAlarm (EUMETNET), <https://meteoalarm.org>,
  licencija **CC BY 4.0** (<https://creativecommons.org/licenses/by/4.0/>). Rodomi geltoni, oranžiniai ir raudoni
  įspėjimai pasirinktos vietovės apskričiai; tekstas nekeičiamas, pakeistas tik laiko formatas.
- **Kritulių radaras:** EUMETNET OPERA Europos radarų kompozitas (su LHMT Laukuvos ir Trakų Vokės radarais), <https://eumetnet.github.io/openradardata-documentation/>, licencija [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Pakeitimai: iškirpta Lietuvos ir kaimyninių šalių sritis, perskaičiuota į žemėlapio projekciją, reikšmės suskirstytos į 12 spalvų, pašalinti pavieniai taškai. Sniegas pažymėtas pagal LHMT prognozuojamą oro temperatūrą artimiausiame mieste.
- **Žemėlapis:** Made with Natural Earth (viešasis domenas), <https://www.naturalearthdata.com>.

## Saugumas

- **Pasirašyti atnaujinimai.** Nuo v1.2.12 `firmware.bin` pasirašomas ECDSA P-256 (SHA-256) parašu. Parašas yra paskutiniuose 512 baitų.
  Ekraniukas įdiegia tik tinkamai pasirašytą programą. Nepasirašytas ar pakeistas failas atmetamas, o įrenginys toliau veikia su esama versija.
  Viešasis raktas:
  ```
  -----BEGIN PUBLIC KEY-----
  MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEf7N4p+rtATAGNW51qN0cNvwPQXIS
  qceJkY1Cf++Pm17dEgKdvKEOiuvehF11xfsrbzjApfDFSeHsseuwry1Iqg==
  -----END PUBLIC KEY-----
  ```
- **Tik naujesnės versijos.** Nuo v1.3.13 ekraniukas prieš persikraudamas patikrina, ar atsisiųsta versija naujesnė už įdiegtą,
  ir senesnės versijos neįdiegia, net jei ji tinkamai pasirašyta.
- **Jokių tinklo paslaugų.** Ekraniukas neatidaro jokių tinklo prievadų: jame nėra interneto serverio, nuotolinio prisijungimo
  ar debesijos paskyrų. Bluetooth išjungtas. Ekraniukas priima tik susieto išorinio jutiklio ESP-NOW paketus
  (temperatūra, drėgmė, baterijos įtampa; griežtas formatas, jokių komandų). Jutiklį susieja tik naudotojas
  (**Nustatymai → Ieškoti jutiklių**).
- **Šifruotas ryšys.** Visi ryšiai (api.meteo.lt, MeteoAlarm, EUMETNET OPERA, GitHub) naudoja HTTPS, o serverių sertifikatai tikrinami pagal Mozilla šakninių sertifikatų sąrašą.
- **Gamykliniai nustatymai.** Mygtukas **Nustatymai → Gamykliniai nustatymai** ištrina Wi-Fi tinklą ir slaptažodį, vietovę bei kitus nustatymus.
- **Saugumo atnaujinimai** leidžiami bent iki 2031-12-31. Apie spragas praneškite privačiai, kaip aprašyta [`SECURITY.md`](SECURITY.md).
  Komponentų sąrašas (SBOM, CycloneDX): [`sbom.cdx.json`](sbom.cdx.json).

## Atviro kodo komponentai

Pranešimai ir licencijos aprašyti [`NOTICE.md`](NOTICE.md). Pilni licencijų tekstai yra kataloge [`licenses/`](licenses/).
