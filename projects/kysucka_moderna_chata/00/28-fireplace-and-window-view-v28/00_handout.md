# V28 · Výhľad cez presklenie a realistický oheň v krbe

Handout status: provisional  
Capability profile: Orchestrator  
Orchestrator session scope: logical-whole  
Development run identity: kysucka-moderna-chata-reference-visualization  
Logical whole identity: kysucka-moderna-chata-fireplace-and-window-view-v28  
Author: Master Chat Orchestrator  
Prepared: 2026-12-03, Europe/Bratislava  
Destination: `projects/kysucka_moderna_chata/00/28-fireplace-and-window-view-v28/00_handout.md`  
Delivery: manual by Michal  
Restoration readiness: PASS for handoff and local revalidation

## Zadanie

Michal pri prehliadke hlási, že von cez sklo nič nevidí. Najprv obnov čitateľný výhľad z obývačky cez presklenie v režime, v ktorom problém nastáva, a potvrď ho aj v dennom renderi. Potom sprav z existujúceho krbu výrazný detail interiéru. Výsledok má byť viditeľný z bežnej výšky očí v miestnosti aj zblízka.

## Zdroj a obnova

| Položka | Identita |
|---|---|
| Prijatý V27 a priama obnova V28 | `work/v27/kysucka_chata_interier_walk_poschodie_zaver_v27.blend`, 290 274 619 B, SHA-256 `c5b529edd066d11fca3796348e763e5089549b60adf2616cdc629d4da1592935`. |
| Uzávierka V27 | `projects/kysucka_moderna_chata/00/27-upper-floor-layout-v27/01_closure.md`. Master vychádza z kópie uzávierky v chate. `01_report_12.md` má podľa nej hash `b1f4d3e4096dd0bfecdb52dbc1dffad857c7f257cf7026f09a19151cbd0d2741`. |
| Exteriérová stopa | V23 dokumentuje odstránenie 44 exteriérových kolekcií z chôdze. Doložený exteriérový predchodca je `work/v20/kysucka_chata_exterier_pivnica_v20_chodnik.blend`, SHA-256 začína `2121f6f4…`. Pred použitím potvrď aktuálny exteriérový zdroj, jeho hash a zarovnanie s V27. |
| Chránený štart | `V17 \| 3D scéna` / `Layout`, schválený vstup V26. Zachovaj uložený pohľad, existujúcu scénovú kameru `Záber 07 \| Obývačka a krb` a jej marker na 181 aj ostatné markery. |
| Metadata | Projektový HEAD v uzávierke V27 `3857e55f7b70fd4b6a0f40174457375f39e9eb57`. Posledný doložený AP pin `d7023cf037f6d17885c3ede5c04812c61640da50`. Aktuálny stav over lokálne. |

## Prvé čítanie a diagnóza

Revaliduj handout podľa aktuálneho `AGENTS.md`, AP, uzávierky a presného lokálneho súboru. Výsledky zaznamenaj do `00_notes.md`. Master má uzávierku a historické stopy. Reprodukcia hlásenia sa vykoná na prijatej V27. Prvá výmena je fresh Planner `01/01` v natívnom Plan Mode s oprávnením podľa troch osí mutácie, anglickým promptom a reportom `### Report for ORCHESTRATOR_CHAT`. Pre diagnostiku odporúčam High, model volí Michal.

1. Reprodukuj výhľad z obývačky a podľa potreby z galérie. Zapíš presnú scénu, kameru alebo pózu očí, druh náhľadu a renderovací engine. Odčítaj nastavenia uloženého viewportu a zisti, či sa závada prejaví v skutočnom Walk Navigation aj v dennom Cycles renderi. Režimy Solid, Material Preview a Rendered testuj a označ samostatne. [Blender 5.3 · Viewport Shading](https://docs.blender.org/manual/en/5.3/editors/3dview/display/shading.html)
2. Na jednorazovej odvodenej skúške porovnaj pohľad s tabuľou a s dočasne vypnutou tabuľou. Za oknom použi konkrétny existujúci objekt alebo dočasný kontrastný cieľ. Zachovaj oči, kameru, svetlo aj expozíciu. Výsledok má rozlíšiť, či výhľad blokuje tabuľa alebo ďalšia geometria, či ho skrýva režim náhľadu a či je pred pohľadom vôbec načítaný terén. Porovnaj najmä skutočné priradenie shaderu, ray visibility a priehľadnosť použitého skla, hranice rámu, prekryté tabule alebo záslepky a stav viditeľnosti exteriérových dát. Uvedená drsnosť 0,07 je stopa z uzávierky, jej význam určí skúška.
3. Navrhni opravu podľa výsledku. Pri probléme režimu navrhni priehľadný náhľad alebo miestne viewportové nastavenie pre dotknuté tabule, ktoré zachová ich render. Pri potvrdenej materiálovej chybe oprav len doložené fasádne priradenia a skontroluj používateľov zdieľaných materiálov. Pri chýbajúcej krajine navrhni ľahký výrez alebo odvodený terén z exteriéru so správnym horizontom a mierkou. Over priehľad cez sklo na dvoch stanoviskách, aby sa dalo posúdiť, či sa výhľad pri chôdzi správa priestorovo. Kompletný exteriérový súbor slúži ako samostatný zdroj. Zachovaj odozvu chôdze.

## Krb

Zachovaj existujúcu kamennú hmotu, čiernu rohovú vložku, rám, sklo a polohu krbu. Navrhni oheň vnútri ohniska nad polenami. Chcem nepravidelné plamene s čitateľnými jazykmi, drobné žeravé uhlíky a popraskané zuhoľnatené drevo. Jasné jadro nech prechádza do sýtejšej oranžovej pri okrajoch, aby bolo vidieť tvar. Výrazný moment má vzniknúť z jemnej reakcie okolia. Teplý odlesk na hrane skla, mäkká žiara na kamennom ostení a svetlo, ktoré smerom do miestnosti prirodzene slabne. Oheň má byť čitateľný aj z miesta, kde sa krb bežne vníma. Ak návrh zahŕňa pohyb plameňov, drž ho lokálne a najprv dolož cenu v náhľade. Rozsah V28 nevyžaduje animovaný render.

Najprv odovzdaj overenú opravu výhľadu. Potom z tej istej odvodeniny pokračuj lokálnym zásahom do ohniska. Pre každú zmenu vymedz dotknuté dáta a vlastné párové dôkazy. Predbežná cesta výsledku je `work/v28/kysucka_chata_interier_walk_krb_vyhlad_v28.blend`. Pracuj s kópiami a chráň uložený štart, priechod do B1 a poschodia, prijatú kúpeľňu, exteriérový zdroj a preferencie. Rozsah kolekcií, dotknuté materiály, vykonávacie prostredie a cesty dôkazov patria do miestneho realizačného grantu. Git je v réžii Michala.

## Akceptácia

| Skúška | Čo odovzdať |
|---|---|
| Deň cez sklo | Zhodná dvojica renderov z obývačky a overenie z druhého stanoviska. Vo výhľade sú čitateľné tvary krajiny aj rámy, sklo si drží primeraný odraz. V režime používanej chôdze Michal samostatne potvrdí výhľad po studenom otvorení. |
| Večer a detail krbu | Zhodný široký večerný pár a detail ohniska. Čitateľné plamene aj polená, teplá lokálna odozva na kameni a skle, po bokoch zostáva kresba materiálu. Ostatné svetlá a World v oboch porovnaniach ostávajú zhodné. Prípadný nový zdroj priamo v ohnisku patrí k porovnávanej zmene a jeho parametre sa uvedú. |
| Zachovanie a odozva | Studené otvorenie presného kandidáta pri vstupe. Krátka trasa vstup → krb a okno → galéria plus kontrola prístupu do B1. V režime chôdze skontroluj čitateľnosť ohniska a porovnaj odozvu s V27 v rovnakom prostredí. Potvrď schválené materiály kúpeľne, scénovú kameru a markery. |

Vizuálne páry majú pred vľavo a po vpravo, bez prepisovania jednotlivých obrázkov. Zachovaj oči, rotácie, ohnisko, rozlíšenie, orez, expozíciu, World, svetlá mimo ohniska, renderovací backend a vzorkovanie. Profil V27 bol Cycles CPU, 32 vzoriek, osem vlákien, OIDN a 640 px na šírku. Over použiteľnosť profilu a použi rovnaký profil v oboch behoch. Renderuj bez uloženia. Hash V27 skontroluj pred aj po a rovnako kontroluj hash uloženej odvodeniny. Ulož každý krok do vlastného adresára. Michal prijme výhľad a oheň na presnom kandidáte. Uzávierka uvedie príčinu závady, overené režimy a cestu obnovy.

## Životný cyklus

Handout je poradný podklad pre fresh Orchestrátorku, ktorá ho pri otvorení zmrazí a odkáže z `00_notes.md`. Michal balík vkladá a archivuje manuálne. Historické obrázky sú referenciou krajiny, odkazuje na ne sprievodný README. Diagnostické kópie slúžia len na dôkaz a ich upratanie schváli Michal po uzávierke a po overení obnovy.

```text
Run entry: 28 | kysucka-moderna-chata-fireplace-and-window-view-v28 | provisional | depends on: kysucka-moderna-chata-upper-floor-layout-v27 | handout: projects/kysucka_moderna_chata/00/28-fireplace-and-window-view-v28/00_handout.md | evidence: owner reported no exterior visibility through glazing and requested a striking realistic fireplace; diagnose on accepted V27 and preserve matched comparisons
```
