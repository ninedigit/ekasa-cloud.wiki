# Zľavy

1. [Zľava na položku dokladu](#zľava-na-položku-dokladu)
1. [Zľava na celý doklad](#zľava-na-celý-doklad)

----

Pre zníženie celkovej sumy dokladu je možné používať položky typu zľava. V nasledujúcich odsekoch sú uvedené príklady na aplikovanie zľavy na jednu položku účtu a aplikovanie zľavy na celý doklad.

Pri komponovaní položky zľavy je potrebné zabezpečiť, aby celková suma zliav (v absolútnej hodnote) nepresiahla sumu ostatných evidovaných položiek dokladu v rovnakej sadzbe DPH. Napríklad, ak doklad obsahuje jednu kladnú položku s hodnotou 10 eur, na doklad je možné aplikovať iba zľavu v rovnakej sadzbe DPH, v akej je evidovaná kladná položka dokladu a zároveň suma zľavy nesmie presiahnúť 10 eur.

Ak by doklad pozostával z troch položiek v rôznych sadzbách DPH, pričom každá má hodnotou 1 euro, na doklad je možné aplikovať iba zľavu vo výške 1 euro za každú sadzbu DPH. Ak toto pravidlo nebude dodržané, zo systému je vrátená chybová hláška so znením *Doklad je nevalídny: 'Suma zliav nesmie presiahnúť sumu ostatných evidovaných položiek dokladu v rovnakej sadzbe DPH.'*.

## Zľava na položku dokladu

Ak je na položku dokladu aplikovaná zľava, je potrebné ju v zozname položiek evidovať ako ďalšiu položku, ktorá:

- má typ položky `discount`
- má rovnakú sadzbu DPH, ako pôvodná položka

Príklad:

| `type` | `price` | `unitPrice` | `name` | `quantity` | `vatRate` | `specialRegulation` | `seller` | `description` | `referenceReceiptId` | `voucherNumber` |
| ------ | ------- | ----------- | ------ | ---------- | --------- | ------------------- | -------- | ------------- | -------------------- | --------------- |
| `positive` | 3.98 | 1.99 | Coca Cola | 2 | 20 | | | | |  | 
| `discount` | -1.00 | -1.00 | Vernostná zľava | 1 | 20 | | | | |  | 

## Zľava na celý doklad

Ak chceme aplikovať zľavu na celý doklad, je potrebné pre každú použitú sadzbu DPH vytvoriť jednu zľavovú položku. To znamená, že doklad bude obsahovať najmenej toľko položiek typu `discount`, koľko je v doklade použitých rôznych sadzieb DPH.

Príklad: Doklad s 3 položkami v rôznych sadzbách DPH, na ktorý chceme aplikovať 50% zľavu. Z pôvodných 16 EUR tak suma zliav tvorí 8 EUR.

| `type` | `price` | `unitPrice` | `name` | `quantity` | `vatRate` | `specialRegulation` | `seller` | `description` | `referenceReceiptId` | `voucherNumber` |
| ------ | ------- | ----------- | ------ | ---------- | --------- | ------------------- | -------- | ------------- | -------------------- | --------------- |
| `positive` | 10.00 | 1.00 | Položka v základnej sadzbe DPH | 10 | 20 | | | | |  | 
| `positive` | 5.00 | 1.00 | Položka v zníženej sadzbe DPH | 5 | 10 | | | | |  | 
| `positive` | 1.00 | 1.00 | Položka v nulovej sadzbe DPH | 1 | 0 | | | | |  | 
| `discount` | -5.00 | -5.00 | Zľava 50% na celý doklad | 1 | 20 | | | | |  | 
| `discount` | -2.50 | -2.50 | Zľava 50% na celý doklad | 1 | 10 | | | | |  | 
| `discount` | -0.50 | -0.50 | Zľava 50% na celý doklad | 1 | 0 | | | | |  | 
