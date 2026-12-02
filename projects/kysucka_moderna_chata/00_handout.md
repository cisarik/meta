# V24 · Záber sprchy a prenesenie kúpeľne do interiéru na chôdzu

Handout status: provisional  
Capability profile: Orchestrator  
Orchestrator session scope: logical-whole  
Development run identity: kysucka-moderna-chata-reference-visualization  
Logical whole identity: kysucka-moderna-chata-bathroom-review-and-walk-integration-v24  
Author: read-only Master Chat Orchestrator  
Prepared: 2026-12-02, Europe/Bratislava  
Destination: `projects/kysucka_moderna_chata/00/24-bathroom-review-and-walk-integration-v24/00_handout.md`  
Lifecycle: advisory provisional handout, freeze on opening. Fresh Orchestrator consumes it. Michal owns Meta archival, retention and cleanup.

## Obnova pre Fresh Orchestrátorku

Obnov kontext z aktuálneho `AGENTS.md`, AP pinu a lokálnych scén. Do `00_notes.md` zapíš Handout Revalidation Record vrátane stavu otvoreného V22. Zosúlaď, kto vedie vizuálne prijatie V22, aby na kúpeľni pracoval jeden aktívny grant. Použi stručný anglický plánovací prompt pre fresh Plannera v natívnom Plan Mode a nadviaž samostatnými, presne ohraničenými grantmi. Výmeny V24 začínajú `01/01`. Pri klientovi bez priameho zápisu urč Orchestrátorku ako vlastníčku uloženia reportu. Worker report začína `### Report for ORCHESTRATOR_CHAT`. Michalovi odpovedaj po slovensky v ženskom rode. Model volí Michal, pre tento rozsah je vhodný Medium.

## Výsledok a hranice

Prvým výstupom je nový vzpriamený záber sprchy z presného kandidáta V22. Umožní rozhodnúť o obraze kúpeľne pred jej prenesením. Po Michalovom výslovnom vizuálnom prijatí prenes prijatý obsah kúpeľne do novej odvodeniny ľahkého interiéru V23, samostatne otvoriteľnej v okne. Druhý grant pokryje iba kúpeľňu, jej závislosti a overenie prechodu. Nová štartovacia kamera chodby, dispozičné zmeny schodov, ďalšie izby a exteriér patria do samostatných úloh. Vizuálnu dispozíciu V22 zapíše jeho príslušná Orchestrátorka.

## Potvrdené východiská

| Podklad | Identita podľa verejných záznamov |
|---|---|
| Prijatá scéna na chôdzu V23 | `work/v23/kysucka_chata_interier_walk.blend`, 288 938 920 B, SHA-256 `1643f8afedb770a0309a88fbc4067a8f37b382382c1ff0c6560dd88e9ddd8696`. Otvorená a prijatá Michalom, štart v obývačke, 1 016 objektov a 19 kolekcií. |
| Zdroj vybavenia V22 | `work/v22/kysucka_chata_interier_kupelna_v22.blend`, 437 505 909 B, SHA-256 `c5f1768bd8226b98d83c5a7bc7da926e4b14c44793798bd7e6ba2d5ded8eed93`. `implementation-PASS`, vizuálne prijatie otvorené. Pracovné dôkazy `work/v22/bathroom_v22_diff.json` a `work/v22/apply_bathroom_v22.py`. |
| Ťažký hlavný interiér | `blender/kysucka_chata_interier.blend`, SHA-256 `975e278c3bbd3a6b9e9ffe3d18194b2539c9f10fd25d79e386dfd44270cb62e0`. Archív hlavnej hmoty, s výpočtom v okne mal problémy. |
| Exteriérová autorita | `work/v20/kysucka_chata_exterier_pivnica_v20_chodnik.blend`, SHA-256 `2121f6f46185c9914dce6944c792f6d032c8fdc7a17eb2728debfdc869881366`. |
| Prostredie pri uzávierke V23 | Lokálny HEAD `3857e55f7b70fd4b6a0f40174457375f39e9eb57`, Blender 5.3.0 build `02f0899d78e3`. Preferencie Michal po zmene Walk Navigation: `a063c6594ae5e3f423ec6589951732bfb757ad97b7e41af174cbbc70cf2e7522`. Odčítaj aktuálnu hodnotu pre kontrolu zachovania; preferencie vlastní Michal. |

Overený Meta commit je `423c67f271a245a1db47da42767fc64d01e51259`. Master skontrolovala uzávierku V23, zhodu SHA-256 jeho reportu a všetkých šesť archivovaných PNG V22. Verejný archív V23 používa skutočnú cestu `00/23-interior-walkthrough/`. Názov logického celku sa tým nemení. Fyzické lokálne `.blend` súbory a manifesty revaliduje lokálna Orchestrátorka. [Uzávierka V23](https://github.com/cisarik/meta/blob/423c67f271a245a1db47da42767fc64d01e51259/projects/kysucka_moderna_chata/00/23-interior-walkthrough/01_closure.md) · [Realizačný report V22](https://github.com/cisarik/meta/blob/423c67f271a245a1db47da42767fc64d01e51259/projects/kysucka_moderna_chata/00/22-ground-floor-bathroom-v22/03_report_00.md)

## 1. Záber na vizuálne prijatie

- Otvor overený kandidát V22 v čerstvom izolovanom procesnom profile. Pôvodný `V22_CAM_SHOWER` bol 40 mm s rollom 57,8°. Priprav samostatnú vzpriamenú kameru aspoň 35 mm a ulož jej maticu, objektív a fit senzora. Hľadaj čitateľný pohľad zo suchého priestoru alebo od portálu. Skús formát na výšku, ak pomôže obsiahnuť výšku sprchy. Kľúčové je vidieť **spodnú hranu skla, jeho dosadnutie na podlahu, vstup do sprchy a odtok**. Ak sa hlavica do záberu pri vernej mierke nezmestí, nech ju doloží druhý vzpriamený výrez.
- V22 renderuj s existujúcim vzhľadom, svetlom a nezmenenými materiálovými priradeniami, aby sa dalo posúdiť osadenie, umývadlo, sprcha a matná vložka W01. Pre porovnanie použi rámec V22: snímka 181, Cycles CPU, 64 vzoriek, CPU OIDN Accurate/High a AgX/None; rozlíšenie prispôsob čitateľnosti. Marker snímky 181 pri prepnutí snímky preberá kameru. V pracovnom renderovacom procese po nastavení snímky over skutočnú aktívnu kameru; podľa potreby dočasne deaktivuj väzby markerov v pamäti. Výsledný PNG má mať potvrdenú kameru a viditeľné zvislice.
- Doruč nový obrázok a presný odkaz na pôvodný pôdorys alebo záber pri dverách. Eviduj hash pôvodného V22, kameru a hash PNG. Review variant môže byť reprodukovateľný z uloženého nastavenia kamery bez nového uloženia celej 437 MB scény. Na prenos treba Michalovo prijatie vizuálu. Ak pripomienka vyžaduje zmenu materiálu alebo geometrie, najprv ju zapracuj v zdrojovej vrstve podľa príslušného grantu a previaž prijatie s novou identitou.

## 2. Prenos prijatého vzhľadu do kópie na chôdzu

- Vytvor nový kandidát napríklad `work/v24/kysucka_chata_interier_walk_kupelna_v24.blend` z presného V23. Existujúci V23 je kontrolný predobraz a obnovovací bod. Zdroj V22 čítaj v izolovanom pozadí. Do kandidáta vlož lokálne dáta z `57_BATHROOM_V22` vrátane potrebných materiálov, textúr, objektov, ovládačov a svetiel podľa diffu. Prever skutočný zoznam závislostí a zaznamenaj dôvod každej prinesenej skupiny. Použi miestne dáta po Append a kontroluj nulový počet externých knižníc. Pri mapovaní existujúcich referencií použi mená a overené transformácie, aby nevznikli skryté dvojníky.
- **Prenes aj päť priradení mimo novej kolekcie.** Report V22 uvádza objektové materiálové priradenia na `V19_Shower_Stone`, `V19_Shower_Glass`, `V19_Shower_Glass_Foot`, `V19_Basin_porcelain` a `V19_Bath_Mirror`. Aplikuj schválené materiály lokálne na zodpovedajúce objekty V23 a over ich skutočné priradenie po otvorení. Zachovaj zameranú skrinku, matnú vložku W01, obálky WC, umývadla a sprchy aj existujúce puzdrá a portály. Spoločné mesh materiály stien a okna ostávajú chránené. Porovnaj vzhľad kúpeľne z rovnakej kamery. Pri W01 over matnú vložku aj lokálne denné a večerné svetlo. V23 má odlišné okolie za oknom, preto môže mať odlišné odrazy.
- **Posudzuj ľahký interiér v okne.** Porovnaj proti presnému V23 prítomnosť oboch schodísk, štartovaciu kameru, vstup do kúpeľne a aktuálny priechod do B1 a na galériu. Potvrď zachovanie vypnutého prepočtu 392 bevelov a 135 weighted normals v náhľade a pôvodných nastavení 403 existujúcich Geometry Nodes. Over, že nové dáta nepriniesli späť plot, les, lúku, vonkajšie schody ani ďalšie odstránené vrstvy. Plne samostatné otvorenie prever v novom procese. Plynulosť over krátkym prechodom v okne s Michalom, prípadne zmeraj porovnateľný čas s V23, ak sa objaví spomalenie. Uzávierka V23 doložila používateľské prijatie; historickú hodnotu FPS neuvádza.
- Odovzdaj dátovú identitu výsledku, zoznam zmien, dôkaz o samostatnom otvorení, stav oboch trás a porovnávacie obrázky. Pracovnú kópiu označ pre Michala ako ďalšiu verziu na chôdzu až po akceptácii. Zálohám a dokladom urč presné miesto. Dočasné kópie možno upratať po prijatí a potvrdení obnovy. Git ostáva Michalovi.

[Pôvodné obrázky V22](https://github.com/cisarik/meta/tree/423c67f271a245a1db47da42767fc64d01e51259/projects/kysucka_moderna_chata/00/22-ground-floor-bathroom-v22/renders) · [Blender Link & Append](https://docs.blender.org/manual/en/3.6/files/linked_libraries/link_append.html)

```text
Run entry: 24 | kysucka-moderna-chata-bathroom-review-and-walk-integration-v24 | provisional | depends on: kysucka-moderna-chata-interior-walkthrough-v23, accepted visual result of V22 | handout: projects/kysucka_moderna_chata/00/24-bathroom-review-and-walk-integration-v24/00_handout.md | evidence: proposed upright shower review, then bounded local transfer of the accepted V22 bathroom into a derivative of the accepted V23 walk scene
```
