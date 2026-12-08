# Niger — OpenStreetMap places and cities

The named places and the cities of **Niger** (NE), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 29,330 places in 3 part(s) of this repository
- 21,062 cities, towns, villages and hamlets in 2 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **52 cities**, **138 towns** and 20,872 smaller settlements, 21,062 rows in all:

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
| N’Guigmi | city | 14.2533 | 13.1136 |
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

The other 130 towns are in the same files, in name order within their part.

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
