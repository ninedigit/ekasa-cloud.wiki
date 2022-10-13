# Vlastné texty na doklade

Doklad obsahuje dodatočné vlastnosti pre vloženie dodatočných textov na doklad.

| Názov | Popis | Poznámka |
|----|----|----|
| `headerText` | Text tlačený hneď za identifikačnými údajmi | V prípade použitia tokenov nie je aplikovaný `pageBreak` token |
| `footerText` | Text tlačený na konci dokladu, za QR kódom | |

Obe vlastnosti podporujú použitie tzv. `token`-ov pre formátovanie, tlač QR kódov a čiarových kódov. Viac nájdete v článku [Formátovanie textu](./Token-syntax.md).

Príklad:

| `receiptType` | `cashRegisterCode` | `externalId` | `headerText` | `footerText` | `customer` | `issueDate` | `paragonNumber` | `invoiceNumber` | `amount` | `roundingAmount` |
| ------------- | ------------------ | ------------ | ------------ | ------------ | ---------- | ----------- | --------------- | --------------- | -------- | ---------------- |
| `invoice` | 88812345678900001 | | `Nine Digit, s.r.o.\r\nweb: www.ninedigit.sk` | `Otvorené non-stop.` | | | | FA-0001 | 189.90 |
