# Niger — OpenStreetMap places and cities

The named places and the cities of **Niger** (NE), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 29,407 places in 3 part(s) of this repository
- 21,090 cities, towns, villages and hamlets in 2 file(s) under `cities/`
- 229 transport stops and 0 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **52 cities**, **138 towns** and 20,900 smaller settlements, 21,090 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Abala | city | 14.9321 | 3.4298 |
| Abalak | city | 15.4637 | 6.2813 |
| Agadez | city | 16.9726 | 7.9907 |
| Aguié | city | 13.5038 | 7.7770 |
| Arlit | city | 18.7391 | 7.3933 |
| Ayérou | city | 14.7335 | 0.9194 |
| Balleyara | city | 13.7841 | 2.9515 |
| Banibangou | city | 15.0394 | 2.7017 |
| Bankilaré | city | 14.5829 | 0.7252 |
| Belbédji | city | 14.6815 | 7.9948 |
| Bilma | city | 18.6929 | 12.9187 |
| Birni N'Gaouré | city | 13.0814 | 2.9092 |
| Birni N'Konni | city | 13.7916 | 5.2478 |
| Bouza | city | 14.4235 | 6.0437 |
| Dakoro | city | 14.5095 | 6.7645 |
| Damagaram Takaya | city | 14.1384 | 9.4827 |
| Diffa | city | 13.3131 | 12.6137 |
| Dogondoutchi | city | 13.6411 | 4.0294 |
| Dosso | city | 13.0496 | 3.1945 |
| Dungass | city | 13.0635 | 9.3406 |
| Filingué | city | 14.3520 | 3.3241 |
| Gaya | city | 11.8848 | 3.4599 |
| Gothèye | city | 13.8571 | 1.5665 |
| Gouré | city | 13.9862 | 10.2643 |
| Guidan Roumdji | city | 13.6611 | 6.6965 |
| Illela | city | 14.4590 | 5.2455 |
| Keïta | city | 14.7564 | 5.7750 |
| Kollo | city | 13.3421 | 2.3165 |
| Laba | city | 14.6224 | 5.9400 |
| Loga | city | 13.6151 | 3.2313 |
| Madaoua | city | 14.0708 | 5.9553 |
| Madarounfa | city | 13.3032 | 7.1617 |
| Magaria | city | 13.0009 | 8.9087 |
| Maradi | city | 13.5012 | 7.1025 |
| Matamèye | city | 13.4221 | 8.4786 |
| Mayahi | city | 13.9533 | 7.6724 |
| Maïné-Soroa | city | 13.2152 | 12.0281 |
| Mirriah | city | 13.7145 | 9.1586 |
| Niamey | city | 13.5248 | 2.1098 |
| N’Guigmi | city | 14.2533 | 13.1135 |
| Ouallam | city | 14.3158 | 2.0848 |
| Say | city | 13.1025 | 2.3626 |
| Tahoua | city | 14.8899 | 5.2622 |
| Takiéta | city | 13.6811 | 8.5307 |
| Tanout | city | 14.9712 | 8.8784 |
| Tchin-Tabaraden | city | 15.8983 | 5.8036 |
| Tesker | city | 15.1159 | 10.6956 |
| Tessaoua | city | 13.7555 | 7.9905 |
| Tillabéri | city | 14.2090 | 1.4546 |
| Torodi | city | 13.1208 | 1.8001 |
| Téra | city | 14.0073 | 0.7570 |
| Zinder | city | 13.8063 | 8.9892 |
| Achénouma | town | 19.1275 | 12.9223 |
| Akokan | town | 18.7106 | 7.3382 |
| Amaloul Guidis | town | 15.1022 | 4.9658 |
| Andéramboukane | town | 15.4221 | 3.0225 |
| Aney | town | 19.3680 | 12.8998 |
| Aroungouza | town | 14.0289 | 8.9463 |
| Arrigui | town | 19.0789 | 12.9216 |
| Awaché | town | 13.9545 | 8.2295 |
| Azérori | town | 14.1353 | 5.9052 |
| Baboussay | town | 13.3946 | 2.6252 |
| Badaguichiri | town | 14.5204 | 5.3698 |
| Bagaroua | town | 14.6395 | 4.3475 |
| Bakin Birji | town | 14.2571 | 8.7952 |
| Balissa | town | 14.0381 | 4.3201 |
| Bangario Zou | town | 13.3552 | 2.9718 |
| Bangui | town | 13.6795 | 6.1940 |
| Baochi | town | 13.4965 | 9.6009 |
| Bazaga | town | 13.7962 | 5.0867 |
| Birni-Lafia | town | 11.9786 | 3.2206 |
| Bogo-Bogo | town | 12.1035 | 3.1059 |
| Bosso | town | 13.7001 | 13.3112 |
| Boubouté | town | 14.1296 | 9.8196 |
| Boula Brin | town | 14.4258 | 13.4171 |
| Boultoum | town | 14.6025 | 10.2951 |
| Boureïmi | town | 13.1597 | 3.7290 |
| Boutti | town | 13.9869 | 11.3350 |
| Chirfa | town | 20.9562 | 12.3393 |
| Dan Issa | town | 13.2038 | 7.2593 |
| Dan Kassari | town | 13.7214 | 4.3841 |
| Dan Koulou | town | 14.4627 | 7.2265 |
| Dan Maïro | town | 13.8886 | 7.3166 |
| Dantiandou | town | 13.4117 | 2.7578 |
| Dao Timmi | town | 20.5597 | 13.5395 |
| Dargol | town | 13.9173 | 1.2424 |
| Daré Salam | town | 14.5606 | 5.4918 |
| Dioundiou | town | 12.6194 | 3.5443 |
| Dirkou | town | 19.0025 | 12.8937 |
| Dogo | town | 13.4983 | 9.0155 |
| Doguéraoua | town | 13.9678 | 5.5918 |
| Douméga | town | 12.9722 | 3.9787 |
| Doungourou | town | 14.3076 | 0.7532 |
| Droum Malori | town | 13.5682 | 8.8912 |
| Fachi | town | 18.1076 | 11.5847 |
| Falmey | town | 12.5945 | 2.8527 |
| Fonéko | town | 14.2057 | 0.7423 |
| Galmi | town | 13.9656 | 5.6754 |
| Gamdou | town | 13.3593 | 9.9881 |
| Gangara | town | 14.6135 | 8.5039 |
| Garaou | town | 16.2817 | 5.7553 |
| Gayi | town | 13.4854 | 9.3563 |
| Gazabalé | town | 13.5990 | 10.0880 |
| Gazaoua | town | 13.5272 | 7.9126 |
| Goubey | town | 13.6989 | 4.1916 |
| Gouchi | town | 13.5100 | 9.5529 |
| Goula | town | 14.6580 | 7.2331 |
| Guidan Ango | town | 14.4421 | 7.8083 |
| Guidan Ider | town | 14.0131 | 5.3191 |
| Guidan Méyda | town | 14.3334 | 7.8586 |
| Guidan Wari | town | 14.1380 | 7.2315 |
| Guidiguir | town | 13.6720 | 9.8308 |
| Guidimouni | town | 13.6947 | 9.5129 |
| Guéchémé | town | 12.9101 | 3.8739 |
| Iferouâne | town | 19.0679 | 8.4203 |
| Ingall | town | 16.7862 | 6.9323 |
| Kabléwa | town | 13.9768 | 12.9786 |
| Kalfou Dabagui | town | 14.8583 | 5.5143 |
| Kangon Toulou | town | 13.4463 | 7.0881 |
| Kantché | town | 13.5395 | 8.4628 |
| Kaoura | town | 14.4524 | 5.6614 |
| Kaoutchi Kaba | town | 14.1049 | 8.4311 |
| Kargéri | town | 13.4420 | 10.4257 |
| Karimama | town | 12.0684 | 3.1844 |
| Karma | town | 13.6718 | 1.8120 |
| Kellé | town | 14.2819 | 10.1157 |
| Kobadié | town | 13.2175 | 1.8626 |
| Koleram | town | 13.7149 | 9.0885 |
| Komabangou | town | 14.0904 | 1.0632 |
| Kompa | town | 12.2060 | 3.0348 |
| Kornaka | town | 14.1004 | 6.9017 |
| Koré Maïroua | town | 13.3001 | 3.9086 |
| Kougouptché | town | 14.3697 | 6.0009 |
| Koukakamé | town | 14.7495 | 4.3671 |
| Koulou | town | 12.2204 | 3.0654 |
| Koundoumawa | town | 13.6700 | 8.3620 |
| Liboré | town | 13.4041 | 2.1921 |
| Lido | town | 12.8938 | 3.7254 |
| Madama | town | 21.9470 | 13.6469 |
| Magaria | town | 13.9919 | 8.2374 |
| Magaria Makéra Bakalé | town | 14.0253 | 5.7881 |
| Malamawa Kaka | town | 13.8233 | 7.4573 |
| Malawa | town | 13.0331 | 9.6130 |
| Malbaza | town | 13.9603 | 5.5071 |
| Mangaizé | town | 14.6832 | 1.9539 |
| Matankari | town | 13.1250 | 8.5911 |
| Matankari | town | 13.7666 | 4.0086 |
| Mirriah | town | 13.7114 | 9.1577 |
| Nakoni | town | 14.1098 | 5.9135 |
| Nassarawa | town | 14.0797 | 5.8146 |
| Nogo | town | 13.1522 | 9.5737 |
| Sabon Birni | town | 11.8851 | 3.5960 |
| Sabon Guida | town | 13.9339 | 5.9032 |
| Sabon Kafi | town | 14.6399 | 8.7454 |
| Sabon Machi | town | 13.8762 | 6.9797 |
| Safo | town | 13.4083 | 7.1215 |
| Safo Nasserawa | town | 13.4240 | 7.1002 |
| Samia | town | 14.7077 | 8.2357 |
| Sanam | town | 14.8338 | 3.9181 |
| Sansané Haoussa | town | 13.8458 | 1.6080 |
| Sassoumbouroum | town | 13.1173 | 8.4886 |
| Serkin Haoussa | town | 13.8427 | 7.5894 |
| Simiri | town | 14.1403 | 2.1334 |
| Soli | town | 14.7165 | 7.5195 |
| Séguédine | town | 20.1962 | 12.9666 |
| Tagiris | town | 14.5357 | 7.6228 |
| Takanamat | town | 15.1374 | 4.7773 |
| Takiéta | town | 13.6807 | 8.5315 |
| Tassara | town | 16.8089 | 5.6482 |
| Tchadoua | town | 13.5468 | 7.4492 |
| Tchakyé | town | 14.1528 | 7.6079 |
| Tchirozérine | town | 17.2661 | 7.8328 |
| Tchito | town | 13.8065 | 4.1929 |
| Tegueye | town | 14.6522 | 0.5354 |
| Tessaoua | town | 13.7553 | 7.9898 |
| Tibiri | town | 13.1112 | 4.0002 |
| Tibiri | town | 13.5641 | 7.0489 |
| Tillia | town | 16.1379 | 4.7922 |
| Tirmini | town | 13.7715 | 8.7971 |
| Toulou | town | 14.1709 | 5.1996 |
| Tsaounaoua | town | 13.4063 | 7.1234 |
| Tsernaoua | town | 13.8905 | 5.3453 |
| Wacha | town | 13.3653 | 9.2958 |
| Wakou | town | 15.1224 | 5.2462 |
| Wanzerbe | town | 14.7422 | 0.3626 |
| Yagagi | town | 14.3570 | 8.3942 |
| Yatakala | town | 14.7913 | 0.3766 |
| Yéni | town | 13.4288 | 2.9939 |
| Zama | town | 14.3279 | 2.8261 |
| Zangarata | town | 14.7961 | 5.6603 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
