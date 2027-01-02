# Qasa search – Stockholm (checked homes)

Search: https://qasa.com/se/en/find-home?searchAreas=Stockholm_County~~se&minRoomCount=2&minSquareMeters=40&maxSquareMeters=110&maxRoomCount=5&minMonthlyCost=5000&maxMonthlyCost=13000&sharedHome=privateHome&contractTypes=firstHand&rules=pets

**Last run: 2027-01-02.** Full coverage this time: queried Qasa's API directly → all **269** matching homes read (previous run only saw ~34). 40 of them have ≥3 rooms (bedroom + living + small office); the rest are 2-room and can't fit the 'cabinet room' requirement (see `all_269_homes.json`). All 269 have end date 'until further notice'. Commute times are rough public-transport estimates from distance (not route-planner verified). Rent is base rent; electricity/internet are extra unless listed.

Note: Vintrosagatan 12 / Harpsundsvägen 12 / Hagsätra Torg 44 / Forvägen 15 from the previous run are no longer in the search results (probably taken).

## Pick
| # | Home | Rent | Rooms / m² | Why | Watch out |
|---|---|---|---|---|---|
| 1 | **Slånbärsvägen 2, Kungsängen** https://qasa.com/se/en/home/1535269 | 10,624 (heat incl.) | 3 / 60 | Cheap, dishwasher + balcony, calm area, from 2027-03-01 | Commute ~65 min (pendeltåg + change) – right at the limit; check in a route planner. Small 3rd room |
| 2 | **Olshammarsgatan 61, Hagsätra** https://qasa.com/se/en/home/1532627 | 10,776 (heat, water, TV incl.) | 3 / 76 | Short commute (~30 min, green line), balcony, big, cheap, from 2027-02-01 | No dishwasher; Hagsätra/Rågsved area may be one you'd rather avoid |
| 3 | Storvretsvägen 107, Skogås https://qasa.com/se/en/home/1536946 | 12,833 | 3 / 66 | Dishwasher + balcony, ~45 min | Above the 12k comfort zone |
| 4 | Handkvarnsgränd 2, Järfälla https://qasa.com/se/en/home/1535878 | 11,941 | 3 / 50 | Dishwasher, ~55 min | Small, no balcony |

Avoid-list (areas often considered problematic / far): Hagsätra-Fittja-Botkyrka-Södertälje Hovsjö (Hyggesvägen, Prästgårdsvägen) – judged from area reputation, verify yourself. Too far (>70 min): Norrtälje, Rimbo, Ljusterö, Sigtuna.

## All ≥3-room homes, sorted by distance to work

| Link | Address | Area | Rent | Rooms | m² | Balcony | Dishwasher | Included | Available | Est. commute (min) |
|---|---|---|---|---|---|---|---|---|---|---|
| https://qasa.com/se/en/home/1532589 | Glanshammarsgatan 41 | Bandhagen | 12198 | 3 | 81 | - | - | heat,water,television | 2027-03-01 | ~30 |
| https://qasa.com/se/en/home/1526485 | Hagsätra Torg 10 | Bandhagen | 12569 | 3 | 78 | - | - | heat,water,television | 2027-03-01 | ~30 |
| https://qasa.com/se/en/home/1532602 | Hagsätra Torg 21 | Bandhagen | 12501 | 3 | 84 | yes | - | heat,water,television | 2027-03-01 | ~30 |
| https://qasa.com/se/en/home/1532627 | Olshammarsgatan 61 | Bandhagen | 10776 | 3 | 76 | yes | - | heat,water,television | 2027-02-01 | ~30 |
| https://qasa.com/se/en/home/1536877 | Sjöfrökens väg 11 | Botkyrka | 12619 | 3 | 69 | - | yes | heat | ? | ~50 |
| https://qasa.com/se/en/home/1536388 | Forvägen 3 | Stockholm | 13000 | 3 | 80 | - | yes | heat,water | 2027-01-15 | ~45 |
| https://qasa.com/se/en/home/1536387 | Forvägen 11 | Stockholm | 13000 | 3 | 80 | - | yes | heat,water | 2027-01-15 | ~45 |
| https://qasa.com/se/en/home/1536946 | Storvretsvägen 107 | Skogås | 12833 | 3 | 66 | yes | yes | heat | ? | ~45 |
| https://qasa.com/se/en/home/1536918 | Storvretsvägen 107 | Skogås | 12833 | 3 | 66 | yes | yes | heat | ? | ~45 |
| https://qasa.com/se/en/home/1361463 | Klockvägen 3 | tyresö | 12000 | 3 | 55 | - | yes | - | ? | ~50 |
| https://qasa.com/se/en/home/1505963 | Stationsmästargatan 12 | Järfälla | 12830 | 3 | 53 | - | - | heat | 2027-02-01 | ~55 |
| https://qasa.com/se/en/home/1529176 | Veddestabron 8A | Järfälla | 12394 | 3 | 47 | yes | yes | heat | 2027-03-01 | ~55 |
| https://qasa.com/se/en/home/1525286 | Landåstråket 5A | Järfälla | 12361 | 3 | 47 | yes | yes | heat | 2027-03-01 | ~55 |
| https://qasa.com/se/en/home/1528668 | Landågatan 5C | Järfälla | 12377 | 3 | 47 | yes | yes | heat | 2027-03-01 | ~55 |
| https://qasa.com/se/en/home/1535878 | Handkvarnsgränd 2 | Järfälla | 11941 | 3 | 50 | - | yes | heat,television,internet | 2027-04-01 | ~55 |
| https://qasa.com/se/en/home/1532273 | Elsa Beskows Torg 5 | Uttran | 12392 | 3 | 54 | yes | yes | heat,water,television | 2027-04-07 | ~55 |
| https://qasa.com/se/en/home/1514176 | Vallagränd 13 | Haninge Stockholm | 9882 | 3 | 50 | - | - | heat,water | 2027-01-04 | ~50 |
| https://qasa.com/se/en/home/1363028 | Fornhöjdsvägen 70 | Södertälje | 11664 | 4 | 75 | yes | yes | heat,water,television | ? | ~55 |
| https://qasa.com/se/en/home/1520376 | Smidesvägen 4A | Vallentuna | 9549 | 3 | 55 | yes | yes | heat | 2027-04-01 | ~70 (borderline) |
| https://qasa.com/se/en/home/1535269 | Slånbärsvägen 2 | Kungsängen | 10624 | 3 | 60 | yes | yes | heat | 2027-03-01 | ~65 (borderline) |
| https://qasa.com/se/en/home/1403211 | Hyggesvägen 14 | Södertälje | 11644 | 3 | 79 | yes | yes | heat,water,television | ? | ~55 |
| https://qasa.com/se/en/home/1528904 | Hyggesvägen 9 | Södertälje | 10117 | 5 | 103 | yes | - | heat,water,television | ? | ~55 |
| https://qasa.com/se/en/home/1528916 | Björnövägen 2 | Södertälje | 10100 | 3 | 49 | - | - | heat | 2027-03-01 | ~55 |
| https://qasa.com/se/en/home/1455660 | Hyggesvägen 3 | Södertälje | 11643 | 3 | 79 | yes | yes | heat,water,television | ? | ~55 |
| https://qasa.com/se/en/home/1403391 | Prästgårdsvägen 13 | Södertälje | 11793 | 3 | 77 | yes | yes | heat,water,television | ? | ~55 |
| https://qasa.com/se/en/home/1521792 | Prästgårdsvägen 11 | Södertälje | 8886 | 3 | 77 | yes | - | heat,water,television | ? | ~55 |
| https://qasa.com/se/en/home/1530098 | Sparres väg 13 | Bro | 10125 | 3 | 61 | yes | yes | heat | ? | ~70 (borderline) |
| https://qasa.com/se/en/home/1504819 | Steninge Slottsväg 149 A | Sigtuna | 10659 | 3 | 69 | - | yes | television | 2027-02-01 | ~75 (too far) |
| https://qasa.com/se/en/home/1492895 | Harald Linds Väg 28 | Ljusterö | 12577 | 3 | 84 | - | yes | heat,water,television,internet | 2027-01-18 | >90 (too far) |
| https://qasa.com/se/en/home/1501808 | Harald Linds Väg 32 | Ljusterö | 12577 | 3 | 84 | - | yes | heat,water,television,internet | 2027-01-18 | >90 (too far) |
| https://qasa.com/se/en/home/1533023 | Bryggargatan 6B | Nynäshamn | 12835 | 4 | 88 | - | yes | heat | 2027-04-01 | ~70 (borderline) |
| https://qasa.com/se/en/home/1491189 | Utsiktsvägen 8D | Nynäshamn | 12976 | 3 | 84 | - | - | heat | 2027-02-01 | ~70 (borderline) |
| https://qasa.com/se/en/home/1508198 | Backluravägen 29B | Nynäshamn | 10761 | 3 | 80 | yes | - | - | 2027-02-01 | ~70 (borderline) |
| https://qasa.com/se/en/home/1482751 | Telivägen 7 | Nynäshamn | 12932 | 3 | 80 | - | - | heat | 2027-02-01 | ~70 (borderline) |
| https://qasa.com/se/en/home/1508361 | Telivägen 13 | Nynäshamn | 11609 | 3 | 70 | yes | yes | heat | 2027-02-01 | ~70 (borderline) |
| https://qasa.com/se/en/home/1517938 | Backluravägen 31 C | Nynäshamn | 11213 | 3 | 80 | yes | yes | heat,water | 2027-02-01 | ~70 (borderline) |
| https://qasa.com/se/en/home/1506497 | Ekebyholmshöjden 13C | Rimbo | 10638 | 3 | 71 | yes | yes | heat,water | 2027-03-01 | >80 (too far) |
| https://qasa.com/se/en/home/1508151 | Planetvägen 66C | Norrtälje | 12423 | 3 | 53 | yes | yes | - | 2027-02-05 | >90 (too far) |
| https://qasa.com/se/en/home/1253824 | Kustvägen 11C | Norrtälje | 9588 | 3 | 78 | yes | yes | heat,water,television | ? | >90 (too far) |
| https://qasa.com/se/en/home/1412663 | Kustvägen 11A | Norrtälje | 10542 | 3 | 78 | yes | yes | heat,water,television | ? | >90 (too far) |
