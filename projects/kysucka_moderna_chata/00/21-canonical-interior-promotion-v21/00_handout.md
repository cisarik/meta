# V21 · Prevzatie interiéru s pivnicou do hlavnej scény

Handout status: provisional  
Capability profile: Orchestrator  
Orchestrator session scope: logical-whole  
Development run identity: kysucka-moderna-chata-reference-visualization  
Logical whole identity: kysucka-moderna-chata-canonical-interior-promotion-v21  
Author: read-only Master Chat Orchestrator  
Prepared: 2026-12-01, Europe/Bratislava  
Destination: `projects/kysucka_moderna_chata/00/21-canonical-interior-promotion-v21/00_handout.md`  
Lifecycle: advisory provisional handout, freeze on opening. Fresh Orchestrator consumes it. Michal owns Meta archival, retention and cleanup.

## Obnova pre Fresh Orchestrátorku

Obnov kontext z aktuálneho projektového `AGENTS.md`, AP pinu a skutočných lokálnych súborov. Zaznamenaj Handout Revalidation Record v `00_notes.md`. Doruč jeden anglický prompt pre fresh Plannera v natívnom Plan Mode. Po prijatí plánu vydaj samostatný realizačný grant s pozitívnym allowlistom. Začni výmenou `01/01`. Pri klientovi bez zápisu v Plan Mode urč Orchestrátorku ako vlastníčku uloženia reportu. Worker report začína `### Report for ORCHESTRATOR_CHAT`. Michalovi odpovedaj po slovensky v ženskom rode. Pre bežnú, úzko ohraničenú cestu stačí Medium.

## Výsledok a rozsah V21

Prevezmi prijatý interiérový kandidát V20 do `blender/kysucka_chata_interier.blend` ako hlavný lokálny súbor pre ďalšiu prácu. Over samostatné otvorenie v cieľovej ceste, zachovanie oboch vstupov do B1 a zhodu spoločného vstupu, sokla a chodníka s prijatým exteriérom V20. Obnova predchádzajúceho hlavného súboru musí byť doložená cestou a kontrolným súčtom. Geometrické a materiálové úpravy patria do následných grantov. V21 berie `FT-V20-04`. Evidované body `FT-V20-01` až `03`, kúpeľňa, izby a `R-V18-01` ostávajú položkami pre ďalšie rozhodnutie Michala.

## Východisko a dôkazy

| Úloha | Cesta a SHA-256 podľa uzávierok |
|---|---|
| Prijatý interiér V20 | `work/v20/kysucka_chata_interier_pivnica_v20_chodnik.blend` · `975e278c3bbd3a6b9e9ffe3d18194b2539c9f10fd25d79e386dfd44270cb62e0` · 437 469 874 B |
| Cieľ a predchádzajúca hlavná scéna | `blender/kysucka_chata_interier.blend` · `c607cb21fbdb289b49f05596004b403e7dd5f96a64e900ce42ed8485f6a30449` |
| Prijatý exteriér V20 pre kontrolu zhody | `work/v20/kysucka_chata_exterier_pivnica_v20_chodnik.blend` · `2121f6f46185c9914dce6944c792f6d032c8fdc7a17eb2728debfdc869881366` · 446 322 779 B |
| Stav projektu pri uzávierke | Lokálny `f600c7a8e69a23a029559872652302ac299c2aea`, AP pin `d7023cf037f6d17885c3ede5c04812c61640da50`. Aktuálny checkout revaliduj. Verejný produktový Git pri poslednom overení ukazoval `8218cb3a27a247cc73de940462d21f3bebc27f8a`. |

Meta `main` pri overení ukazoval `35fe126cfd893aed90dd87822aca1540736df83e`. V20 je uzavretý `acceptance-PASS`. Všetkých päť PNG súhlasí so SHA-256 v uzávierke. Severný a východný záber vizuálne potvrdzujú účinok obvodového kamenného radu. Spojovací záber ukazuje odbočku a vedenie chodníka okolo jablone. Trsy pri niektorých doskách sú viditeľné najmä z juhu a v spojovacom pohľade. V20 report vysvetľuje existujúci výškový prechod ako pokles z betónovej časti na bridlicové dosky pri podeste. Bridlica je podľa reportu zarovnaná s podestou. Údaj 0,170 m označuje rezervu medzi kontrolným telesom a madlom. Čistá šírka schodiska je 1,040 m. [Uzávierka V20](https://github.com/cisarik/meta/blob/35fe126cfd893aed90dd87822aca1540736df83e/projects/kysucka_moderna_chata/00/20-basement-dual-access-and-interior-integration-v20/01_closure.md) · [Päť záberov](https://github.com/cisarik/meta/tree/35fe126cfd893aed90dd87822aca1540736df83e/projects/kysucka_moderna_chata/00/20-basement-dual-access-and-interior-integration-v20/renders/2026-11-25_svetove-strany) · [Meranie chodníka](https://github.com/cisarik/meta/blob/35fe126cfd893aed90dd87822aca1540736df83e/projects/kysucka_moderna_chata/00/20-basement-dual-access-and-interior-integration-v20/05_report_00.md)

Master overila verejný archív a obrázky. Obidva kandidáty z ignorovaného `work/` treba overiť na Michalovom stroji. Posledný verejný dôkaz pre `_chodnik` výslovne zaznamenáva opätovné otvorenie exteriéru. Nová kontrola sa sústredí na konečný interiér a zmenu jeho adresára, nie na staršiu verziu `_zaklad`. Východný záber je archívna snímka z dočasnej kamery.

## Realizačný postup

1. **Over pôvod.** Prepočítaj hashe kandidátov a cieľa pred zásahom. Rozdiel voči uzávierke zosúlaď s neskoršími rozhodnutiami a stavom súboru. Skontroluj, či živý Blender drží cieľ alebo jeho rozpracovanú verziu. Použi oddelený lokálny Blender proces s verziou potvrdenou na stroji. V20 používal izolovaný Blender 5.3.0. Ochranu vlastníkovho GUI a jeho nastavení preukáž v reporte.
2. **Priprav bezpečný presun.** Vytvor obnoviteľnú zálohu hlavného interiéru pod `work/v21/` a over jej SHA-256. Preferuj kópiu presných prijatých bajtov. Kandidáta pred povýšením otvor z dočasnej súrodeneckej cesty v adresári `blender/`. Over zabalené obrázky, relatívne odkazy, externé knižnice a všetky ďalšie závislosti skutočne používané scénou. Ak presun potrebuje zmenu cesty alebo zabalenie prostriedku, urob ju v kandidátskej kópii, dolož diff a nový hash a viaž akceptáciu na ten súbor. Pre kandidáta a jeho konečné otvorenie použi čerstvé procesy. [Dokumentácia Blenderu k zabaleným dátam](https://docs.blender.org/manual/en/3.6/files/blend/packed_data.html)
3. **Over, čo Michal bude otvárať.** Potvrď úvodnú kameru a snímku interiéru, čitateľnosť obývačky, zostup zvnútra, pohľad v B1 a ústie vonkajšieho vstupu. Ak potrebuješ render, použi cielené kontrolné pohľady vo zhodnom profile. Zaznamenaj prítomnosť `56_BASEMENT_V19` a zhodu spoločných prvkov `V20_B1_ENTRANCE`, `V20_FOUNDATION` a `V20_ENTRANCE_PATH` s prijatým exteriérom. Očakávaj 245 objektov vstupu, 53 kameňov a 31 dosiek chodníka. Porovnaj aj transformácie a stav dverí. Pri obsahovo zhodnej kópii môžeš previazať existujúce kolízne dôkazy s presným vstupným hashom a urobiť cielenú skúšku oboch vstupov. Pri zmene geometrie alebo transformácií treba prepočítať príslušné 3D kontroly. [Kontrola vstupu](https://github.com/cisarik/meta/blob/35fe126cfd893aed90dd87822aca1540736df83e/projects/kysucka_moderna_chata/00/20-basement-dual-access-and-interior-integration-v20/03_report_03.md)
4. **Povýš a čítaj výsledok z cieľovej cesty.** Pre bajtovo zhodný súbor nadviaž na akceptáciu V20 a úspešné kontroly V21. V rámci aktuálneho grantu nahraď cieľ lokálne cez dočasný súbor na tom istom súborovom systéme. Prepočítaj konečný hash, urob studené otvorenie z presnej hlavnej cesty a potvrď identitu zálohy i oboch prijatých checkpointov. Pri zlyhaní postkontroly použi overenú zálohu podľa grantu a potvrď obnovený hash. Zápis do Git a publikácia sú Michalovo samostatné rozhodnutie.
5. **Odovzdaj dôkaz.** Report uvedie zdroj, zálohu, výslednú cestu a SHA-256, výsledok studeného otvorenia a konkrétne porovnania. Doklady spotrebuje Orchestrátorka pri uzávierke. Dočasné výstupy možno upratať po akceptácii a potvrdení obnovy. Obnoviteľnú zálohu a prijaté checkpointy ponechaj podľa rozhodnutia Michala.

## Mapa celkov

Verejný `00_RUN_MAP.md` pri overení končil záznamom 07. Presný riadok pre V20 je v jeho uzávierke. Nasledujúci riadok je podklad pre revalidáciu a prípadnú koordinovanú aktualizáciu mapy.

```text
Run entry: 21 | kysucka-moderna-chata-canonical-interior-promotion-v21 | provisional | depends on: kysucka-moderna-chata-basement-dual-access-and-interior-integration-v20 | handout: projects/kysucka_moderna_chata/00/21-canonical-interior-promotion-v21/00_handout.md | evidence: bounded local promotion of V20 interior 975e278c… with two basement accesses, verified rollback and shared geometry parity with exterior 2121f6f4…
```
