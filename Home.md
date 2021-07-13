# eKasa Cloud

1. [Čo je eKasa Cloud?](#co-je-ekasa-cloud)
1. [Načo slúži eKasa Cloud?](#naco-sluz-ekasa-cloud)
1. [Aký problém eKasa Cloud rieši?](#aky-problem-ekasa-cloud-riesi)

## Čo je eKasa Cloud?

eKasa Cloud je cloudová služba, vyvíjaná spoločnosťou [Nine Digit, s.r.o.](https://ninedigit.sk), ktorá umožňuje aplikáciám tretích strán komunikovať s eKasa systémom finančnej správy.

## Načo slúži eKasa cloud?

eKasa Cloud spája aplikáciu tretej strany s eKasa zariadením za účelom vystavenia eKasa dokladu priamo z aplikácie tretej strany.

## Aký problém eKasa Cloud rieši?

Z pohľadu legislatívy je vystavenie eKasa dokladu pomerne komplikovanou záležitosťou. Najmä v porovnaní s českou obdobou eKasa, nazývanou EET.

- Medzi významné rozdiely systému eKasa oproti systému EET patrí najmä potreba použitia špecializovaného hardvérového zariadenia, označovaného ako chránené dátové úložisko (označkované aj ako “CHDÚ”), ktoré musí byť spolu s tlačiarňou fyzicky prítomné na predajnom mieste obchodníka.
- Softvér komunikujúci s eKasa systémom finančnej správy musí byť certifikovaný certifikačnou autoritou (finančné riaditeľstvo Slovenskej Republiky) ako celok pozostávajúci zo softvérovej časti (označovanej aj ako “PPEKK”), a hardvérovej časti, pozostávajúcej minimálne z CHDÚ zariadenia.

Práve tieto legislatívne podmienky sťažujú vystavenie eKasa dokladu z cloudovej aplikácie.

Všetky uvedené prekážky dokážete elegantne vyriešiť použitím systému eKasa Cloud.

## Ako to funguje?

![ekasa cloud scheme](images/ekasa-cloud-scheme.svg)

- Aplikácia tretej strany (*Vaša aplikácia*) vyvolá príkaz na vystavenie eKasa dokladu prostredníctvom knižnice dodanej výrobcom Nine Digit, s.r.o.
- Knižnica zašle príkaz na vystavenie dokladu do systému eKasa Cloud
- eKasa Cloud sa spojí s eKasa zariadením, ktoré je prítomné na predajnom mieste podnikateľa
- eKasa zariadenie vytvorí pokladničný doklad a zašle naspäť všetky dôležité informácie o výsledku transakcie
- eKasa Cloud vráti aplikácii tretej strany (*Vaša aplikácia*) informácie o výsledku transakcie

Týmto sa z pohľadu Vašej aplikácie **celý proces vyhotovenia eKasa dokladu zjednoduší na jediné volanie funkcie kničnice**.

O všetko ostatné - od registrácie dokladu na finančnej správe až po samotnú tlač dokladu - sa postará system eKasa cloud.
