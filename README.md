# Hypo kalkulačka — DSTI, DTI, LTV

Orientačný prepočet troch limitov NBS, ktorými banka posudzuje žiadosť o hypotéku. Ukáže, **ktorý z nich zastaví žiadosť ako prvý** a aký úver z neho vychádza.

**[→ Otvoriť kalkulačku](https://petervasil1234.github.io/hypo-calculator/)**

## Čo počíta

| Test | Vzorec | Predvolený limit |
|---|---|---|
| **DSTI** | splátky / (čistý príjem − životné minimum domácnosti) | 60 % |
| **DTI** | celkový dlh / čistý ročný príjem | 8× |
| **LTV** | úvery na nehnuteľnosti / hodnota nehnuteľnosti | 80 % |

Musia prejsť všetky tri. Kalkulačka pri každom ukáže strop, koľko z neho je už obsadené a koľko zostáva — a dopočíta maximálny úver, ktorý prejde všetkými.

## Čo v nej je

- **Záväzky po jednotlivých položkách** — hypotéka, spotrebný úver, leasing, kreditná karta, povolené prečerpanie, výživné. Každý typ má len relevantné polia a vstupuje do testov správne: limit karty ide do DSTI ako fiktívna splátka a do DTI v plnej výške, výživné len do DSTI.
- **Stresový test na existujúcej hypotéke** — zo zostatku, splátky a zvyšnej splatnosti sa numericky odvodí sadzba, ktorá sa reálne platí, pripočítajú sa 2 p. b. a splátka sa prepočíta. NBS to vyžaduje aj pre už bežiace úvery na bývanie.
- **Maximálny celkový dlh a maximálne splátky** priamo pod príjmami — kapacita domácnosti ešte pred akýmkoľvek konkrétnym úverom.
- **Vplyv splatnosti** — tá istá suma úveru pri 8 / 15 / 20 / 30 rokoch. Dobre na nej vidno, že predĺžením splatnosti sa DSTI vylepšiť dá, ale DTI nie.
- **Uloženie do JSON** — stránka si nič nepamätá, údaje sa dajú uložiť do súboru a neskôr načítať. Súbor je čitateľný text, dá sa upraviť aj ručne.

## Čo nevie

Nie je to ponuka banky. Každá banka má nad limitmi NBS ešte vlastný scoring, vlastného odhadcu a vlastné pravidlá na typ nehnuteľnosti — rovnaké čísla dopadnú v troch bankách rôzne.

Ďalej treba mať na pamäti:

- **Životné minimum** sa mení každý rok k 1. júlu. Predvolené hodnoty sú v poliach editovateľné — po zmene si ich prepíšte.
- **Limit DSTI je pri žiadateľoch nad 40 rokov nižší** než 60 % a klesá so splatnosťou presahujúcou dôchodkový vek. Limit sa dá prepísať ručne.
- **DTI 8× má výnimku** — žiadatelia 18–35 rokov s príjmom do 1,3-násobku priemernej mzdy sa vedia dostať na 9×, ale len malá časť novej produkcie.
- **Hodnota nehnuteľnosti** musí byť tá od odhadcu banky, nie cena z inzerátu.

## Technicky

Jediný súbor `index.html` — žiadne závislosti, žiadny build, žiadne externé zdroje. CSS a JS sú inline, ikona je data URI. Funguje aj otvorením súboru z disku.

Podporuje svetlú aj tmavú tému podľa nastavenia systému a je responzívne od 320 px.

### Lokálne

```sh
open index.html
```

### Nasadenie

GitHub Pages z branchu `main`, adresár `/` (root). Push do `main` nasadí novú verziu.
