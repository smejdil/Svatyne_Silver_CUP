# Svatyně Silver CUP – jednoduchý pasport budovy

Tento pilotní projekt GeoDronaři CZ ověřuje, jak lze z fotogrammetrického modelu vytvořit jednoduchý pasport budovy pomocí Blenderu a FreeCADu přes MCP. Vstupem je model Pohostinství U Šulců v Záboří, cíle cyklopivního závodu Silver CUP. Fotogrammetrická síť vznikla z překrývajících se snímků stavby a posloužila také jako podklad pro 3D tištěnou miniaturu. [Popis vzniku modelu na GeoDronaři CZ](https://geodronari.cz/2026/08/17/svatyne-silver-cup-v-miniature/)

Přes Blender MCP byla ověřena zdrojová síť a z řezů a ortografických pohledů byly získány podklady pro rekonstrukci. Přes FreeCAD MCP z nich vznikl parametrický model obvodových stěn, střechy, 23 oken a dvou dveří. Pasport se soustředí na vnější obálku budovy. Rozměry vycházejí z měřítka výtisku a skutečné měřítko stavby zůstává neurčené.

## Výstupy

- [FreeCAD (.FCStd)](house-reconstructed.FCStd) – upravitelný parametrický model.
- [IFC](house-reconstructed.ifc) a [STEP](house-reconstructed.step) – export modelu pro výměnu dat.
- [DXF](house-floorplan.dxf) – půdorysný řez se stěnami a otvory.
- [JSON](house-analysis.json) – měření a podklady k rekonstrukci.

Zdrojové soubory Blenderu a STL zůstávají mimo veřejný repozitář.

## Ortografické pohledy z Blenderu

### Čelní pohled

![Čelní pohled na budovu](Images/house-front.png)

### Zadní pohled

![Zadní pohled na budovu](Images/house-back.png)

### Levý pohled

![Levý pohled na budovu](Images/house-left.png)

### Pravý pohled

![Pravý pohled na budovu](Images/house-right.png)

### Horní pohled

![Horní pohled na budovu](Images/house-top.png)

## Pohledy z FreeCADu

### Izometrický pohled

![Izometrický pohled na rekonstrukci ve FreeCADu](Images/freecad-isometric.png)

### Čelní pohled

![Čelní pohled na rekonstrukci ve FreeCADu](Images/freecad-front.png)

### Zadní pohled

![Zadní pohled na rekonstrukci ve FreeCADu](Images/freecad-back.png)

### Levý pohled

![Levý pohled na rekonstrukci ve FreeCADu](Images/freecad-left.png)

### Pravý pohled

![Pravý pohled na rekonstrukci ve FreeCADu](Images/freecad-right.png)

### Horní pohled

![Horní pohled na rekonstrukci ve FreeCADu](Images/freecad-top.png)

## Zdroj a převod jednotek

Zdrojový model `Silver_005_pro_tisk_mm.stl` je binární STL se 606 820 trojúhelníky. Přes Blender MCP byla ověřena přesná shoda všech trojúhelníků se základní sítí objektu v souboru `Zkušebni_Silver_pro_tisk_005.blend` ve světových souřadnicích. Vyhodnocený objekt s aktivním vyhlazením se shoduje v 596 797 trojúhelnících. Čtyři řezy byly nezávisle přepočteny přímo z STL a souhlasí s JSON v rámci zaokrouhlení.

STL SHA-256 `d5e3c13043d634d1e5e4116c443de35fea8bf57b79e86122ed532b695a9e0b9d`.

Kladná osa Z míří vzhůru a čelní pohled je ze strany −Y. Převod z lokálních souřadnic objektu Blenderu do STL je posun (−130,58824; −107,16821; −35) bez změny orientace. FreeCAD používá transformaci `(X, Y, Z + 35) × ScaleFactor` v mm. Výchozí faktor 1 znamená milimetry výtisku podle názvu a hlavičky STL. Skutečné měřítko budovy a zeměpisná orientace zůstávají neurčené. Volba `METRIC` v Blenderu s faktorem 1 je nastavení scény.

Obálka STL včetně terénu a podstavce měří 162,59862 × 140,95594 × 70,00000 jednotek zdroje. Spodní plocha podstavce je na Z = −35. Na Z = 0 ve FreeCADu leží pouze datum odvozené od této reference.

## Model a původ hodnot

| Část | Odvozeno z měření | Rekonstrukční parametry a omezení |
|---|---|---|
| Půdorys | Čtyři vodorovné řezy, lokální proklady líců | Obvod po zjednodušených úsecích podle řezu Z = −20,125, krátké odsazení zadních a bočních líců a samostatná ustoupená čelní stěna |
| Stěny | Vnější líce a výškový obrys střechy | Svislé vnější líce, tloušťka 3,00 mm a většina spodních kót na Z = −29,5 STL. Rohy tvoří samostatné objemy a místy se překrývají. |
| Střecha | Osm naměřených rovin a střešní obrys z ortofota | Hranice částí odvozené průniky ploch a odhadem krajů v půdorysu. Krytina má odhadovanou svislou tloušťku 1,10 mm. Komíny a detaily krytiny byly z rozsahu vynechány. |
| Otvory | 23 oken a dvoje dveře. Polohy a promítnuté vnější obrysy z ortofot. Nejistota 1–1,5 BU. | Rám, hloubka osazení a průchozí otvor odhadnuty. Hostitelské stěny dveří doplněny podle pohledu a půdorysu. |

Objekt `Parameters` obsahuje faktor měřítka a výchozí tloušťky. Stěny a střešní části lze upravovat pomocí podkladových skic a extruzí. Okna a dveře mají vlastní rozměry, skicu, umístění a vazbu na hostitelskou stěnu. Faktor měřítka přepočítá obálku, šířku, výšku a polohu otvorů. Detailové rozměry rámu a výplně jsou samostatná nastavení. Po změně měřítka je vhodné přepočítat i hostitelské stěny, aby se aktualizovaly všechny výřezy.

Síť STL má 3 050 nemanifoldních vrcholů. Podlaha, interiér a skladba obálky nejsou ze zdroje doložené. IFC a STEP přenášejí exportovaný stav, parametry a skici se upravují v FCStd.

## Kontrola řezů

Porovnání v souřadnicích STL. Rozsah X × Y rekonstrukce je z průsečnic vnějších ploch. P95 udává vzdálenost vzorků vnějšího obrysu STL k nejbližší průsečnici rekonstrukce. Výřezy, vystouplý terén a návaznosti stěn na střechu ovlivňují výsledky.

| Z STL | X × Y STL | X × Y rekonstrukce | P95 (BU) | Maximum (BU) |
|---:|---:|---:|---:|---:|
| -25,125 | 145,77 × 128,58 | 144,91 × 124,31 | 1,44 | 4,89 |
| -20,125 | 146,08 × 124,66 | 144,91 × 124,31 | 3,09 | 4,88 |
| -16,125 | 146,45 × 126,21 | 144,91 × 124,31 | 3,98 | 5,41 |
| -6,125 | 146,02 × 123,63 | 146,20 × 121,91 | 1,74 | 2,02 |

Příčné řezy střechou byly vzorkovány po 0,5 BU v ose X. Hodnoty udávají absolutní rozdíl horního povrchu v Z při stejné dvojici X, Y.

| Řez | Y | Interval X | P95 (BU) | Maximum (BU) | X maxima |
|---|---:|---:|---:|---:|---:|
| Pravý štít | -45,00 | 18,00 až 70,00 | 0,15 | 0,22 | 37,00 |
| Levý štít | -20,00 | -74,00 až -12,00 | 0,15 | 0,20 | -12,00 |

## Odchylky vnějších ploch

Vzorky ploch rekonstrukce jsou rozdělené podle plochy trojúhelníků s cílovou hustotou přibližně jeden bod na 0,55 BU². Směr rekonstrukce → STL měří nejkratší vzdálenost k ověřenému povrchu. Opačný směr vybírá body STL svislými paprsky u střech a lokálními paprsky kolmo na stěny. U stěn jsou vyloučeny vzorky pod Z = −23, kde se stěny stýkají s terénem. U střechy jsou vyřazeny oblasti tří evidovaných komínů. Vzorky a filtry pokrývají porovnávané líce a střešní plochy. Výsledky nepředstavují globální Hausdorffovu vzdálenost celé sítě.

Buňky uvádějí medián / P90 / P95 / maximum v BU a počet vzorků v závorkách.

| Prvek | Rekonstrukce → STL | STL → rekonstrukce |
|---|---:|---:|
| `front_low_wing` | 0,16 / 0,32 / 0,44 / 1,03 (1888) | 0,16 / 0,36 / 0,86 / 1,29 (1861) |
| `front_main` | 0,11 / 0,35 / 0,40 / 0,56 (4027) | 0,11 / 0,36 / 0,41 / 0,76 (4002) |
| `right_front` | 0,10 / 0,98 / 2,22 / 6,21 (3010) | 0,09 / 1,21 / 1,61 / 3,49 (2755) |
| `right_offset` | 0,41 / 1,51 / 1,76 / 2,48 (201) | 0,08 / 2,90 / 3,39 / 3,44 (72) |
| `right_rear` | 1,15 / 1,74 / 1,84 / 2,44 (2678) | 1,29 / 1,88 / 1,99 / 2,68 (2557) |
| `rear_east` | 0,51 / 3,00 / 3,30 / 3,83 (1709) | 0,33 / 2,32 / 2,93 / 3,49 (1096) |
| `rear_offset` | 0,34 / 2,04 / 2,70 / 3,70 (193) | 0,21 / 0,51 / 0,56 / 1,35 (115) |
| `rear_west` | 0,22 / 1,63 / 2,04 / 2,44 (1771) | 0,23 / 2,31 / 2,52 / 3,14 (1664) |
| `left_main` | 0,12 / 0,43 / 0,91 / 3,30 (5381) | 0,11 / 0,34 / 0,79 / 3,38 (4926) |
| `left_offset` | 3,12 / 3,38 / 3,40 / 3,45 (92) | 3,31 / 3,42 / 3,44 / 3,45 (78) |
| `left_low_wing` | 0,09 / 0,81 / 1,06 / 3,75 (564) | 0,09 / 2,27 / 2,57 / 3,07 (515) |
| `front_recessed_left_gable` | 0,26 / 1,01 / 2,72 / 8,28 (3384) | 0,22 / 0,42 / 0,45 / 3,39 (2692) |
| `right_gable_west_slope` | 0,07 / 0,22 / 0,27 / 0,80 (5686) | 0,07 / 0,22 / 0,27 / 0,62 (5685) |
| `low_front_west_slope` | 0,05 / 0,12 / 0,16 / 0,91 (2359) | 0,05 / 0,12 / 0,16 / 1,86 (2334) |
| `low_front_center_slope` | 0,05 / 0,15 / 0,26 / 2,42 (3264) | 0,05 / 0,15 / 0,27 / 2,56 (3264) |
| `right_gable_east_slope` | 0,06 / 0,21 / 0,25 / 0,68 (6039) | 0,06 / 0,21 / 0,26 / 0,94 (5998) |
| `long_inner_slope 1` | 0,57 / 1,26 / 1,48 / 1,49 (16) | 0,55 / 0,98 / 1,20 / 1,51 (13) |
| `long_inner_slope 2` | 0,06 / 0,14 / 0,14 / 0,15 (15) | 0,05 / 0,12 / 0,12 / 0,13 (15) |
| `long_inner_slope 3` | 0,48 / 1,62 / 1,88 / 2,70 (752) | 0,48 / 1,44 / 1,67 / 2,36 (752) |
| `long_inner_slope 4` | 2,97 / 5,83 / 6,56 / 7,43 (310) | 3,34 / 8,06 / 8,99 / 10,46 (303) |
| `long_inner_slope 5` | 1,22 / 1,39 / 1,41 / 1,47 (667) | 1,30 / 1,51 / 1,63 / 26,84 (663) |
| `long_inner_slope 6` | 0,25 / 0,49 / 0,57 / 0,82 (905) | 0,25 / 0,52 / 0,65 / 0,93 (905) |
| `long_inner_slope 7` | 0,07 / 0,25 / 0,32 / 0,46 (1661) | 0,07 / 0,25 / 0,32 / 0,49 (1661) |
| `long_inner_slope 8` | 1,83 / 4,01 / 4,43 / 5,45 (1003) | 2,19 / 4,80 / 5,55 / 14,19 (998) |
| `left_gable_west_slope` | 0,05 / 0,18 / 0,28 / 1,28 (3113) | 0,05 / 0,19 / 0,29 / 1,44 (3113) |
| `left_gable_east_slope` | 0,05 / 0,16 / 0,20 / 0,56 (3109) | 0,05 / 0,16 / 0,21 / 2,02 (3105) |
| `long_rear_slope` | 0,16 / 0,46 / 0,55 / 1,19 (13906) | 0,16 / 0,48 / 0,58 / 18,55 (13868) |

Největší lokální odchylky ve směru rekonstrukce → STL

- `front_recessed_left_gable` má 8,28 BU poblíž zdrojových souřadnic (-10,92; -27,12; -12,25).
- `long_inner_slope 4` má 7,43 BU poblíž zdrojových souřadnic (70,49; -0,40; 9,15).
- `right_front` má 6,21 BU poblíž zdrojových souřadnic (68,80; 0,30; 8,91).
- `long_inner_slope 8` má 5,45 BU poblíž zdrojových souřadnic (70,46; 4,01; 12,54).
- `rear_east` má 3,83 BU poblíž zdrojových souřadnic (17,48; 54,18; -8,41).

Rozptyl je vyšší zejména u návazností, kde byly hranice a detaily rekonstruovány z omezeného počtu prokladů. Číselné odchylky jsou dokumentací shody, pro model nebyla zadána akceptační tolerance.

## Kontrola souborů

- **FCStd** obsahuje 12 stěn, 15 střešních částí a 25 výplní otvorů. Po opětovném otevření bylo ověřeno 52 platných BIM objektů. Před uložením byl zkontrolován i skutečný výřez každého z 25 otvorů. Zkouška změny měřítka na 1,1 proběhla před návratem k faktoru 1.
- **IFC** bylo znovu načteno pomocí IfcOpenShell. Schéma IFC4. Měřítko délkové jednotky vůči metru je 1. Počty tříd a vazeb IfcWall 12, IfcRoof 15, IfcWindow 23, IfcDoor 2, IfcRelVoidsElement 25, IfcRelFillsElement 25, IfcOpeningElement 25. Obálky všech 52 prvků souhlasí po převodu jednotek s FCStd do 5.7e-14 mm.
- **STEP** bylo znovu načteno v Open CASCADE. Obsahuje 77 těles. Největší rozdíl rozměrů souřadnicové obálky před a po exportu je 1.85e-11 mm.
- **DXF** uvádí mm a skutečný průřez stěn na Z = 14,875 mm ve FreeCADu. Symboly oken a dveří jsou v samostatných vrstvách podle průniku řezem. Při zpětném načtení FreeCAD rozpoznal 137 čar a jednotku mm. Počty čar STENY 112, OKNA_MIMO_REZ 8, OKNA_REZ 15, DVERE_REZ 2.
- **Otvorové obrysy** byly porovnány s ručními odečty z ortofota. Největší rozdíl v projektovaném intervalu je 0,00413 BU.

## Rozměry a osazení výplní

Rozměry jsou promítnuté vnější míry z JSON v BU. Hloubky osazení a průchozí rozměry jsou modelové odhady. Rozdíl uvádí maximum absolutních chyb čtyř krajních souřadnic modelového otvoru ve stejném ortografickém pohledu.

| Identifikátor | Hostitelská stěna | Naměřená šířka × výška | Nejistota (BU) | Rozdíl (BU) |
|---|---|---:|---:|---:|
| `gable_upper_1` | `front_main` | 3,43 × 6,43 | 1,0 | 0,00304 |
| `gable_upper_2` | `front_main` | 3,14 × 6,43 | 1,0 | 0,00304 |
| `left_gable_1` | `front_recessed_left_gable` | 6,71 × 9,29 | 1,0 | 0,00102 |
| `left_gable_2` | `front_recessed_left_gable` | 7,00 × 9,71 | 1,0 | 0,00103 |
| `left_small_lower` | `left_main` | 4,86 × 3,71 | 1,0 | 0,00192 |
| `left_upper_1` | `left_main` | 7,00 × 9,29 | 1,0 | 0,00191 |
| `left_upper_2` | `left_main` | 7,71 × 9,29 | 1,0 | 0,00191 |
| `left_upper_3` | `left_main` | 7,71 × 9,29 | 1,0 | 0,00191 |
| `low_wing_1` | `front_low_wing` | 6,57 × 5,29 | 1,0 | 0,00232 |
| `low_wing_2` | `front_low_wing` | 6,71 × 5,29 | 1,0 | 0,00233 |
| `low_wing_front_door` | `front_low_wing` | 7,00 × 16,29 | 1,5 | 0,00232 |
| `main_lower_1` | `front_main` | 6,86 × 12,43 | 1,0 | 0,00305 |
| `main_lower_2` | `front_main` | 7,14 × 12,29 | 1,0 | 0,00304 |
| `main_lower_3` | `front_main` | 7,14 × 12,14 | 1,0 | 0,00304 |
| `rear_1` | `rear_east` | 6,86 × 9,00 | 1,0 | 0,00412 |
| `rear_2` | `rear_east` | 7,14 × 8,86 | 1,0 | 0,00413 |
| `rear_3` | `rear_east` | 7,14 × 9,00 | 1,0 | 0,00412 |
| `rear_4` | `rear_west` | 8,29 × 9,86 | 1,0 | 0,00173 |
| `rear_door` | `rear_west` | 8,71 × 16,29 | 1,5 | 0,00173 |
| `right_1` | `right_front` | 6,71 × 12,71 | 1,0 | 0,00388 |
| `right_2` | `right_front` | 7,00 × 12,43 | 1,0 | 0,00389 |
| `right_3` | `right_front` | 7,14 × 12,71 | 1,0 | 0,00389 |
| `right_4` | `right_front` | 7,00 × 12,86 | 1,0 | 0,00389 |
| `right_rear_1` | `right_rear` | 7,43 × 9,29 | 1,0 | 0,00272 |
| `right_rear_2` | `right_rear` | 7,57 × 9,14 | 1,0 | 0,00272 |
