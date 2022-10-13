# Poukazy

1. [Jednoúčelový poukaz](#jednoúčelový-poukaz)
    1. [Príklad predaja a uplatnenia jednoúčelového poukazu](#príklad-predaja-a-uplatnenia-jednoúčelového-poukazu)
1. [Viacúčelový poukaz](#viacúčelový-poukaz)
    1. [Príklad predaja viacúčelového poukazu](#príklad-predaja-viacúčelového-poukazu)
    1. [Uplatnenie viacúčelového poukazu vo forme položky](#uplatnenie-viacúčelového-poukazu-vo-forme-položky)
        1. [Príklad uplatnenia viacúčelového poukazu vo forme položky](#Príklad-uplatnenia-viacúčelového-poukazu-vo-forme-položky) 
    1. [Uplatnenie viacúčelového poukazu vo forme platidla](#uplatnenie-viacúčelového-poukazu-vo-forme-platidla)
        1. [Príklad uplatnenia viacúčelového poukazu vo forme platidla](#príklad-uplatnenia-viacúčelového-poukazu-vo-forme-platidla)

----

Pri predaji a uplatňovaní poukážok je potrebné rozlišovať medzi *jednoúčelovými* a *viacúčelovými* poukážkami.

- **Jednoúčelový poukaz**: poukaz, pri ktorom je vopred známe miesto dodania tovaru alebo služby, na ktorý bude poukaz uplatnený, ako aj hladina DPH daného tovaru alebo služby.
- **Viacúčelový poukaz**: poukaz iný, ako jednoúčelový. Teda poukaz, pri ktorom nie je vopred jasný typ, prípadne miesto dodania tovaru alebo služby, a teda hladina DPH nie je vopred známa.

V závislosti od typu poukazu sa uplatňovanie poukazu v eKase líši, viac v odstavcoch nižšie.

## Jednoúčelový poukaz

Pre uplatnenie vopred zakúpeného jednoúčelového poukazu je potrebné do dokladu vložiť položku typu `Voucher` (jednoúčelový poukaz).

Ak je celková hodnota tohto poukazu vyššia, ako suma ostatných položiek dokladu v rovnakej sadzbe DPH, výsledná suma dokladu je 0 €, nakoľko z hodnoty poukazu nie je možné vrátiť finančný rozdiel. (platí od verzie 5.4)

Ak sa okrem jednoúčelového poukazu na doklade nenachádza iná kladná položka v rovnakej sadzbe DPH, aplikácia vráti chybové hlásenie: "*Uplatnenie jednoúčelového poukazu nie je možné, nakoľko v rovnakej sadzbe DPH nebola nájdená žiadna položka s kladnou cenou, na ktorú sa poukaz uplatňuje.*" (platí od verzie 5.6.3).

**Príklad 1**: Podnikateľ prijal jednoúčelový poukaz na výmenu vo výške 20 € na nákup produktov. Kupujúci si za daný poukaz kúpil produkty v hodnote 18 €. V tomto prípade je hodnota zakúpeného tovaru nižšia ako hodnota poukazu a nakoľko z hodnoty poukazu nie je možné vrátiť finančný rozdiel, výsledná suma dokladu je 0 €.

**Príklad 2**: Podnikateľ prijal jednoúčelový poukaz na výmenu vo vyške 100 € na nákup produktov v sadzbe DPH 20%. Kupujúci nakúpil dva produkty, prvý v cene 60 € a sadzbe DPH 20% a druhý v cene 40 € a sadzbe DPH 10%. Výsledná suma dokladu je 40 €, nakoľko jednoúčelový poukaz za uplatňuje len na rovnakú sadzbu DPH.

### Príklad predaja a uplatnenia jednoúčelového poukazu

#### Predaj jednoúčelového poukazu

Poukaz sa predáva v rovnakej sadzbe DPH, v ktorej bude uplatňovaný

Položky:

| `type` | `price` | `unitPrice` | `name` | `quantity` | `vatRate` | `specialRegulation` | `seller` | `description` | `referenceReceiptId` | `voucherNumber` |
| ------ | ------- | ----------- | ------ | ---------- | --------- | ------------------- | -------- | ------------- | -------------------- | --------------- |
| `positive` | 20.00 | 20.00 | Predaj jednoúčelového poukazu | 1 | 20 | | | | |  | 

Platby:

| `amount` | `name` |
| -------- | ------ |
| Hotovosť | 20.00 |

#### Uplatnenie jednoúčelového poukazu

Položky:

| `type` | `price` | `unitPrice` | `name` | `quantity` | `vatRate` | `specialRegulation` | `seller` | `description` | `referenceReceiptId` | `voucherNumber` |
| ------ | ------- | ----------- | ------ | ---------- | --------- | ------------------- | -------- | ------------- | -------------------- | --------------- |
| `positive` | 18.00 | 18.00 | Produkt | 1 | 20 | | | | |  | 
| `voucher` | -20.00 | -20.00 | Uplatnenie 20 EUR poukazu | 1 | 20 | | | | | 123456 | 

Platby:

| `amount` | `name` |
| -------- | ------ |
| Hotovosť | 0.00 |

- poukaz je uplatňovaný v rovnakej sadzbe DPH, v ktorej bol predaný
- výsledná suma dokladu je 0 eur

## Viacúčelový poukaz

> **Upozornenie:**
>
> Uvedené riešenie predaja a uplatnenia viacúčelového poukazu je iba ilustračné a nepokrýva všetky prípady uvedené v [metodickom pokyne finančnej správy](https://www.financnasprava.sk/_img/pfsedit/Dokumenty_PFS/Zverejnovanie_dok/Dane/Metodicke_pokyny/Nepriame_dane/2019/2019.09.27_16_DPH_2019_MP.pdf). V prípade nejasností sa obráťte na podporu finančnej správy. 

Pri predaji viacúčelového poukazu sa v doklade môže evidovať kladná položka (typ `positive`) v nulovej sadzbe DPH.

> Tip:
>
> V zmysle § 9a ods. 5 zákona o DPH na rozdiel od prevodu jednoúčelového poukazu, ktorý sa považuje za
dodanie tovaru alebo dodanie služby, na ktoré sa poukaz vzťahuje, prevod viacúčelového poukazu sa nepovažuje
za dodanie tovaru alebo služby a nie je predmetom dane.
> 
> Zdroj: [Metodický pokyn k uplatňovaniu dane z pridanej hodnoty v prípade dodania tovaru
a služby pri použití poukazu podľa § 9a zákona č. 222/2004 Z. z. o dani z pridanej
hodnoty v znení neskorších predpisov](https://www.financnasprava.sk/_img/pfsedit/Dokumenty_PFS/Zverejnovanie_dok/Dane/Metodicke_pokyny/Nepriame_dane/2019/2019.09.27_16_DPH_2019_MP.pdf)

### Príklad predaja viacúčelového poukazu:

Položky:

| `type` | `price` | `unitPrice` | `name` | `quantity` | `vatRate` | `specialRegulation` | `seller` | `description` | `referenceReceiptId` | `voucherNumber` |
| ------ | ------- | ----------- | ------ | ---------- | --------- | ------------------- | -------- | ------------- | -------------------- | --------------- |
| `positive` | 100.00 | 100.00 | Predaj viacúčelového poukazu | 1 | 0 | | | | |  | 

Platby:

| `amount` | `name` |
| -------- | ------ |
| Hotovosť | 100.00 |

Pri uplatnení (spotrebe) viacúčelového poukazu sa v doklade v súvislosti s uplatnením viacúčelového poukazu môžu aplikovať dva spôsoby:

### Uplatnenie viacúčelového poukazu vo forme položky

Prvým spôsobom je vloženie položky dokladu typu `advance` v nulovej sadzbe DPH a s negatívnou sumou, ktorá tak znižuje výslednú sumu za doklad.

#### Príklad uplatnenia viacúčelového poukazu vo forme položky

Položky:

| `type` | `price` | `unitPrice` | `name` | `quantity` | `vatRate` | `specialRegulation` | `seller` | `description` | `referenceReceiptId` | `voucherNumber` |
| ------ | ------- | ----------- | ------ | ---------- | --------- | ------------------- | -------- | ------------- | -------------------- | --------------- |
| `positive` | 800.00 | 800.00 | Televízor | 1 | 20 | | | | |  | 
| `advance` | -100.00 | -100.00 | Uplatnenie viacúčelového poukazu | 1 | 0 | | | | |  | 

Platby:

| `amount` | `name` |
| -------- | ------ |
| Hotovosť | 700.00 |

### Uplatnenie viacúčelového poukazu vo forme platidla

V tomto prípade sa v doklade nenachádza žiadna položka popisujúca uplatnenie viacúčelového poukazu. Naopak, spotrebovaný poukaz sa eviduje ako platidlo. Celková suma za doklad ostáva teda neovplyvnená, klientovi však k úhrade zostáva čiastka znížená o sumu poukazu, nakoľko poukaz je premietnutý do platidiel.

#### Príklad uplatnenia viacúčelového poukazu vo forme platidla

Položky:

| `type` | `price` | `unitPrice` | `name` | `quantity` | `vatRate` | `specialRegulation` | `seller` | `description` | `referenceReceiptId` | `voucherNumber` |
| ------ | ------- | ----------- | ------ | ---------- | --------- | ------------------- | -------- | ------------- | -------------------- | --------------- |
| `positive` | 800.00 | 800.00 | Televízor | 1 | 20 | | | | |  | 

Platby:

| `amount` | `name` |
| -------- | ------ |
| Uplatnenie viacúčelového poukazu | 100.00 |
| Hotovosť | 700.00 |
