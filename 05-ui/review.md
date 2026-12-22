Platform kit: Apple iOS kit (Figma Community)


##betűskála: 
32   27   24  16   10   (Logó, Cím, Fizetés, Alcíim, szöveg )




## Kontraszt
| Színpár                                           | Arány     | Eredmény                                       |

| sima Szöveg #000000 a #A60000 Hátér szinen        | 2.62:1   | Nem felel meg ezért javitott szin egyel lejebb  |


| sima Szöveg #000000 a #EB0000 Hátér szinen        | 4.53:1   | megfelel   (esztétikailag hibás)                |


| interaktiv felület #FFFFFF a #EB0000 Hátér szinen | 4.63:1   | megfelel mind két hátér szinen                  |


## Heurisztikus értékelés
1 Heurisztika: Állapot:


1. A nyitó oldal     = rendben
2. Az esemény oldala = rendben
3. A jegyek oldala   = rendben
4. A fizetés         = hibás minden ki van írva de az hogy komkrétan itt történik a vásárlás az nem.

Hiba szintje = 2

################################################

2 Heurisztika: Egyezés a valós világgal: 


1. A nyitó oldal     = rendben
2. Az esemény oldala = rendben
3. A jegyek oldala   = rendben
4. A fizetés         = rendben

Hiba szintje = 0

################################################

3 Heurisztika: Felhasználói kontroll és szabadság 


1. A nyitó oldal     = rendben
2. Az esemény oldala = rendben, van egy fő oldara mutató gomb
3. A jegyek oldala   = rendben, görgetésel visza tudunk menni, van egy fő oldara mutató gomb
4. A fizetés         = rendben, görgetésel visza tudunk menni, van egy fő oldara mutató gomb

Hiba szintje = 0

###############################################

5 Heurisztika: Hibamegelőzés:


1. A nyitó oldal     = rendben
2. Az esemény oldala = rendben, 
3. A jegyek oldala   = rendben, 
4. A fizetés         = Hiba, a fizetésnél kell egy megrösitő pop up.

Hiba szintje = 3

###############################################

9 Heurisztika: Hibák felismerése, megértése, helyrehozása:


1. A nyitó oldal     = rendben,
2. Az esemény oldala = rendben, 
3. A jegyek oldala   = rendben, jó mert közismert szimbolumokal müködik minden
4. A fizetés         = rendben

Hiba szintje = 0






## Heurisztikus értékelés
| Képernyő         | Heurisztika   | Amit láttam                       | Súly. | Javítás                        |
| 03 Itt vagyok    | 1 állapot    | nincs visszaút                     | 3     | "Visszavonás" 10 mp-ig         |
| 01 Közeli termek | 1 állapot     | nem látszik, friss-e az adat      | 3     | "4 perce megerősítve"          |
| 05 Üres állapot  | 2 valós világ | a "Nincs találat" semmit nem mond | 2     | "Nincs szabad terem. 20 perc?" |
