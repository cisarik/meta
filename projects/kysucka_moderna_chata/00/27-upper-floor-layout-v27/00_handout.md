# V27 · Zameranie a dispozícia prvého poschodia

Handout status: provisional  
Capability profile: Orchestrator  
Orchestrator session scope: logical-whole  
Development run identity: kysucka-moderna-chata-reference-visualization  
Logical whole identity: kysucka-moderna-chata-upper-floor-layout-v27  
Author: Master Chat Orchestrator  
Prepared: 2026-12-02, Europe/Bratislava  
Destination: `projects/kysucka_moderna_chata/00/27-upper-floor-layout-v27/00_handout.md`  
Restoration readiness: PASS for handoff and local revalidation  
Delivery: manual by Michal  
Predecessor: `kysucka-moderna-chata-interior-walk-entry-v26`, acceptance-PASS

## Výsledok, ktorý má V27 dodať

V jednej novej odvodenine z V26 preukáž priechodnú dispozíciu prvého poschodia pod existujúcou strechou. Od schodov musí byť jasné, kam človek vystúpi, kadiaľ pôjde, kam sa zmestí nábytok a aké priehľady ostávajú do obývačky aj do krajiny. Výsledkom je schválený dispozičný model s neutrálnymi objemami. Detailný nábytok, lokálne osvetlenie a povrchy sú ďalšie celky.

`01_MASTER_PLAN_POSCHODIE.md` určuje poradie, závislosti a cieľ finálnej vizualizácie. `02_ANALYZA_REFERENCII.md` vykladá osem Michalových obrazov. `references/` obsahuje ich originály pre porovnanie. `assets/textures/first_floor/web_get_v27/` obsahuje overené skúšobné mapy pre budúci vizuálny pilot. V27 používa referencie na návrh dispozičných vzťahov a drží model prevádzkovo ľahký.

## Presný vstup a rozsah ochrany

| Opora | Očakávanie pri lokálnom overení |
|---|---|
| V26 walk | `work/v26/kysucka_chata_interier_walk_vstup_v26.blend`, 288 965 470 B, SHA-256 `763262802920de658f7a4bc790d1cb0d3dc709a5c1eed1a0fab8e67e3e53f486`. Túto cestu použi na čítanie. |
| V26 closure | `projects/kysucka_moderna_chata/00/26-interior-walk-entry-v26/01_closure.md`. Master vychádza z kópie uzávierky dodanej Michalom. Súvisiaci `01_report_02.md`, 4 345 B, SHA-256 `0b977e807d778dd8c3b1d2fc13830b77dd264ea5266e4f2aaa7b52f9cf4bebf9`. |
| Oceľová a drevená galéria | `V10_GALLERY_slab`, `V10_STAIR_treads` a s nimi skutočná vyhodnotená geometria zábradlia, podesty, priehľadu a krokiev. Historické kóty uvádza Master plán. |
| Vstupný pohľad | `V17 \| 3D scéna` / `Layout`, perspektívne oko (7,875, 0,450, 2,051) m smerom +Y. `Záber 07 \| Obývačka a krb` je existujúca scénová kamera a patrí k markeru na snímke 181. Všetkých osem markerov je porovnávací stav. |
| Rozsah V26 | 1 076 objektov, 20 kolekcií, 26 kamier, nula externých knižníc. 392 bevelov a 135 weighted normals vypnutých v náhľade, 403 Geometry Nodes zapnutých. Päť materiálových priradení prijatej prízemnej kúpeľne a obidve schodiská patria do kontroly. |
| Lokálne ukotvenie | Projektový HEAD pri uzávierke `3857e55f7b70fd4b6a0f40174457375f39e9eb57`. Posledný doložený AP pin `d7023cf037f6d17885c3ede5c04812c61640da50`. Meta HEAD pri uzávierke pred jej archiváciou `0be136a45e412fa731490051e7065bf48350bb24`. Over aktuálny stav na stroji Michala. |

Prízemie, B1, V25 kúpeľňa, existujúce schody, otvor a zábradlie galérie, strecha, komín, rámy a fasáda sú priestorové hranice. Zohľadni existujúce vybavenie v hornej zóne, ktoré môže byť potrebné pri návrhu premiestniť. Jeho konkrétny rozsah dopredu zapíš a dohodni v pláne. Pôvodný V26 slúži ako priamy bod obnovy. V25 `294f9c2e…` je predchodca V26. Zásahy do Git, používateľských preferencií Blenderu, živého otvoreného projektu, povolení a inštalácií patria Michalovi.

## Otvorenie celku

Najprv odčítaj aktuálne `AGENTS.md`, pripnutý AP a platný lokálny postup Blenderu. Porovnaj stav V26 s tabuľkou a do `00_notes.md` ulož `Handout Revalidation Record` s reálnym umiestnením zdrojov. Ak uzávierka ešte čaká na Meta, použi presný text dodaný Michalom a úmerne klasifikuj, čo si potvrdila priamym čítaním. Stav verejných vetiev Master priamo neverifikovala. Rozhodnutie V27 sa opiera o lokálny prijatý súbor. Over aj prípadnú aktívnu mutáciu alebo neuloženú prácu. Podľa uzávierky bola aktívna mutácia `none`.

Prvá výmena je **fresh Planner `01/01` v natívnom Plan Mode**. Anglický prompt vychádza z lokálnych výsledkov obnovy a platného kontraktu. Všetky tri osi mutácie uveď presne podľa AP. Zameranie scény je read-only. Uloženie vlastného reportu sa riadi výslovným oprávnením, trasou `AGENTS.md` a možnosťami klienta. Terminálny Worker report začína `### Report for ORCHESTRATOR_CHAT`. Model volí Michal, pre zameranie a priestorový návrh je vhodné High.

## Otázky pre Plannera

1. Akú šírku a výšku má reálna plocha nad galériou po započítaní krokiev, hrany otvoru, komína, stĺpov, príchodu a zariadenia? Aké existujúce okná a smery výhľadu patria skutočne k poschodiu? Potrebujeme pôdorys s osami a mierkou, kritický priečny rez, pozdĺžny rez pohybovej osi a tabuľku najužších miest. Vyhodnoť plochu a výšku pri skutočnej polohe človeka. Pri porovnaní možno použiť prahy 2,00 m a 2,10 m ako vizualizačnú pomôcku.
2. Ktorá dispozícia ponechá spojitú pohybovú os a čitateľnú galériu? Ako funguje po pridaní priečok, dverných krídel, postele, úložiska a odsunutého kresla? Ako sa správa pri pohľade z prízemia a z príchodu na poschodie?
3. Na základe rozmerov navrhni jednu prioritnú kombináciu a nanajvýš jednu alternatívu. Prever galériu s hlavnou spálňou a kompaktnou pracovňou, hudobným a knižničným kútom. Vylož dôsledky kúpeľne alebo WC, druhej spálne, kuchyne a ďalšieho otvárania fasády. Oddeľ konkrétnu preukázanú plochu od obrazových dojmov. Ak má Michal rozhodovať medzi dvoma reálnymi variantmi, uveď ich jediný najdôležitejší rozdiel.
4. Akým obmedzeným postupom sa z prijatého plánu spraví nová odvodenina a zachová sa uložený vstup V26? Označ presné objekty a kolekcie, prípadné dočasné kontrolné kamery, spôsob porovnania zmeny, výstupný adresár, proces studeného otvorenia a skutočnú trasu skúšky. Zábradlie, priehľad ku krbu a pomery šikmín majú ostať čitateľné.

Po prijatí jedného programu a plánu môže Orchestrátorka vydať samostatný realizačný grant. Predbežná cieľová cesta je `work/v27/kysucka_chata_interier_walk_poschodie_dispozicia_v27.blend` a dôkazy patria do `work/v27/review/`. Vytvor jeden kandidátsky dispozičný model. Porovnanie variantov v plánovaní stačí v kótovaných schémach. Odchýlka, ktorá vyžaduje zmenu stavby alebo schodov, sa vráti Michalovi ako konkrétna rozhodovacia otázka.

## Dôkaz prijatia V27

| Kontrola | Dôkaz na odovzdanie |
|---|---|
| Uskutočniteľnosť návrhu | Pôdorys s vyznačenou trasou, hranami otvoru, dvernými obálkami a nábytkom. Úroveň podlahy, najmenšia zmeraná výška k najnižšej prekážke, šírka v kritických miestach, rezy a orientácia. Prijatá verzia programu v poznámkach. |
| Uložený vstup a trasa | Studené otvorenie kandidáta od rovnakého vstupu. Michal prejde vstup → schody → galéria → každá prijatá horná miestnosť → späť. Overí prvý a posledný krok na schodoch, otočenie na podeste, dvere a dosah k zariadeniu. Počas overenia chôdze sa kandidát neukladá. |
| Priestorový dojem | Nadhľad pôdorysu, očný pohľad z horného príchodu a opačný pohľad ku krbu z galérie. Priebežná geometria je ľahká a porovnateľná pri zhodnom nastavení. |
| Zachovanie existujúceho stavu | Hash V26 pred a po, diff podľa mien a vyhodnotených dát, kamera a osem markerov, zhodné viewport nastavenia chránených objektov, päť slotov prízemnej kúpeľne, schody do B1 a galérie, nulové nové externé knižnice. Z rovnakého spodného záberu môže byť povolená zmena viditeľná cez otvor galérie, vyznač jej oblasť. |
| Odozva | Pokiaľ ide overiť GUI, porovnaj V26 a V27 rovnakou krátkou trasou a zapíš akékoľvek viditeľné oneskorenie alebo zamrznutie. Doplň skutočné merania podľa lokálneho prostredia. |

Orchestrátorka overí skutočný výsledok, zapíše `01_closure.md` po Michalovom prijatí a odovzdá Master jednoznačnú cestu, bajty, SHA-256, referenciu na rozhodnutý program, povolené zmeny, evidenciu a bod obnovy. To je vstup na návrh V28.

## Životný cyklus

Handout je poradný odovzdávací podklad. Prijímajúca Orchestrátorka jeho verziu zmrazí pri otvorení a uvedie odkaz v `00_notes.md`. Michal spravuje ručné vloženie súborov a Meta archiváciu. Orchestrátorka spravuje dočasné merania a navrhne ich upratanie po uzávierke, keď zostanú použiteľné dôkazy a bod obnovy. Materiálové vzorky preberá ich neskorší spotrebiteľ až podľa prijatej dispozície a vlastného grantu.
