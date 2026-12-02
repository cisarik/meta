# V25 · Prenos schválenej kúpeľne do scény na chôdzu

Handout status: provisional  
Capability profile: Orchestrator  
Orchestrator session scope: logical-whole  
Development run identity: kysucka-moderna-chata-reference-visualization  
Logical whole identity: kysucka-moderna-chata-bathroom-walk-transfer-v25  
Author: read-only Master Chat Orchestrator  
Prepared: 2026-12-02, Europe/Bratislava  
Destination: `projects/kysucka_moderna_chata/00/25-bathroom-walk-transfer-v25/00_handout.md`  
Lifecycle: advisory provisional handout, freeze on opening. Fresh Orchestrator consumes it. Michal owns Meta archival, retention and cleanup.

## Obnova pre Fresh Orchestrátorku

Obnov kontext z aktuálneho `AGENTS.md`, AP pinu a lokálnych scén. Do `00_notes.md` zapíš Handout Revalidation Record. V25 preberá prípravu prenosu zo zmrazeného plánu V24 § Grant B. Potvrď platnosť jeho konkrétnych krokov na aktuálnych súboroch. Pri plánovacej výmene použi stručný anglický prompt pre fresh Plannera v natívnom Plan Mode, začni `01/01` a pri klientovi bez priameho zápisu urč Orchestrátorku ako vlastníčku uloženia reportu. Realizačný grant je samostatný, s presnými vstupmi, cestami a allowlistom. Worker report začína `### Report for ORCHESTRATOR_CHAT`. Michalovi odpovedaj po slovensky v ženskom rode. Model volí Michal, pre ohraničený prenos je vhodný Medium.

## Výsledok a akceptácia

Vytvor jeden nový súbor na chôdzu, ktorý spája prijatý V23 s prijatým vzhľadom kúpeľne z V22. Cieľová pracovná cesta je `work/v25/kysucka_chata_interier_walk_kupelna_v25.blend`. Uzávierka V24 zaznamenáva Michalovo „Vsetko prijimam“ pre presný PNG a presný zdroj V22. Tým je podmienka vizuálneho súhlasu pre prenos splnená vrátane známeho slabšieho kontrastu odtoku a zakrytej fyzickej hrany skla. Posúdenie V25 sa týka novej odvodeniny, zhody vzhľadu a chôdze. Písomná dispozícia V22 patrí jeho Orchestrátorke. V25 môže nadviazať na doložené rozhodnutie v uzávierke V24.

## Presné východiská

| Vstup | Cesta a SHA-256 podľa uzávierok |
|---|---|
| Prijatá kúpeľňa V22 | `work/v22/kysucka_chata_interier_kupelna_v22.blend`, 437 505 909 B, `c5f1768bd8226b98d83c5a7bc7da926e4b14c44793798bd7e6ba2d5ded8eed93` |
| Prijatá scéna na chôdzu V23 | `work/v23/kysucka_chata_interier_walk.blend`, 288 938 920 B, `1643f8afedb770a0309a88fbc4067a8f37b382382c1ff0c6560dd88e9ddd8696` |
| Prijatý obraz | `work/v24/review/sprcha_vzpriamene.png`, 2 233 349 B, `851a2a4437ebbc78de2ee72d0a7e8e5df21d8cd5967679f1cdd5cba9db7e22c1` |
| Uložený profil | `work/v24/review/V24_CAM_SHOWER_UPRIGHT.json`, 4 127 B, `b92a450ee532b79cf2357f9f99993e4fe02dedb66279d5e0c416fa18e5fe5fd1` |
| Zmrazený plán V24 | `01_report_00.md`, 13 197 B, `b4e43fdb4e437b35e7191e0cc597e2528a17830fa969fcc2f51810849c48e36c`. Časť Grant B určuje zoznam dát a porovnania. |
| Chránený hlavný interiér a exteriér | `blender/kysucka_chata_interier.blend` · `975e278c3bbd3a6b9e9ffe3d18194b2539c9f10fd25d79e386dfd44270cb62e0`; `work/v20/kysucka_chata_exterier_pivnica_v20_chodnik.blend` · `2121f6f46185c9914dce6944c792f6d032c8fdc7a17eb2728debfdc869881366` |

Overený verejný Meta commit je `1b74071e4cb2ee52ced3081f60a40b4e150c1840`. Zhodujú sa SHA-256 zmrazeného plánu aj realizačného reportu V24. Verejný Git obsahuje pôvodné obrázky V22. Prijatý vzpriamený PNG, jeho JSON a oba vstupné `.blend` sú v lokálnom ignorovanom `work/` a overia sa na Michalovom stroji. V24 uzávierka uvádza lokálny projektový HEAD `3857e55f7b70fd4b6a0f40174457375f39e9eb57`. Staršiu hodnotu v úvodnom zázname plánu ber ako historickú. Revaliduj aktuálny stav projektu a AP pin `d7023cf037f6d17885c3ede5c04812c61640da50`. Verejný produktový Git pri kontrole ukazoval `8218cb3a27a247cc73de940462d21f3bebc27f8a`. [Uzávierka V24](https://github.com/cisarik/meta/blob/1b74071e4cb2ee52ced3081f60a40b4e150c1840/projects/kysucka_moderna_chata/00/24-bathroom-review-and-walk-integration-v24/01_closure.md) · [Zmrazený plán V24](https://github.com/cisarik/meta/blob/1b74071e4cb2ee52ced3081f60a40b4e150c1840/projects/kysucka_moderna_chata/00/24-bathroom-review-and-walk-integration-v24/01_report_00.md)

## Realizácia

1. **Over zdroje, priprav odvodeninu.** Prepočítaj hashe V22, V23, prijatého PNG, sidecaru, plánu a chránených súborov. V23 ponechaj ako obnovovací originál. Prípadnú záložnú kópiu a pracovné súbory ukladaj pod `work/v25/`. Dočasný kandidát ulož vedľa cieľového súboru. V22 i V23 otvor v oddelených procesoch Blenderu s izolovanými nastaveniami. Preferencie Michala odčítaj na kontrolu zachovania. Pri uzávierke boli `a063c6594ae5e3f423ec6589951732bfb757ad97b7e41af174cbbc70cf2e7522`. Použi aktuálnu hodnotu.
2. **Prenes malý, presný súbor dát.** Donor zo zdroja V22 obsahuje len `57_BATHROOM_V22` so 60 objektmi, z toho 53 mesh objektov, päť kamier a dve svetlá, plus štyri materiály bez používateľa v tejto kolekcii. Over závislosti a vlož lokálne cez Append s `link=False`. `V22_Graphite | satin` sa prenesie cez kolekciu. Ostatné štyri materiály pripoj výslovne. Svetlo zrkadla a večerné svetlo zachovajú schválené uložené stavy. Chráň transformácie skrinky, matnej vložky W01, obálok WC, umývadla a sprchy, puzdier a portálu. [Blender Link & Append](https://docs.blender.org/UATEST/manual/en/dev/files/linked_libraries/link_append.html)
3. **Znovu priraď päť materiálov na pôvodných objektoch.** Porovnaj meno objektu a jeho meshu, svetovú transformáciu, rozmery a pôvodný slot s V23. Zmeň iba objektový slot `OBJECT`. Over, že sloty zdieľanej geometrie, steny, portál a W01 si zachovali pôvodné materiály. Pri kolízii mena alebo odlišnej geometrii preukáž príčinu pred zápisom.

| Objekt V19 | Schválený materiál V22 |
|---|---|
| `V19_Shower_Stone` | `V22_Shower \| honed mineral tray` |
| `V19_Shower_Glass` | `V22_Shower \| clear glass` |
| `V19_Shower_Glass_Foot` | `V22_Graphite \| satin` z kolekcie |
| `V19_Basin_porcelain` | `V22_Basin \| satin white glaze` |
| `V19_Bath_Mirror` | `V22_Mirror \| silvered glass face` |

## Overenie a odovzdanie

- **Dáta po otvorení.** Pri nezmenenom východisku očakávaj 1 076 objektov, 20 kolekcií a nula externých knižníc. Skontroluj 60 prenesených objektov a päť objektových priradení. Porovnaj existujúce objekty a konfiguráciu podľa mien s V23 vrátane vypnutia 392 bevelov a 135 weighted normals v náhľade a zachovania nastavení 403 Geometry Nodes. Potvrď vnútorné schody B1 aj schody na galériu, štart `Záber 07 | Obývačka a krb`, markery a chránené obálky. Povolený prírastok je súpis donora, takže les, lúka, plot, terén a vonkajšie schodisko zostávajú v exteriérovej vetve.
- **Očami aj v pohybe.** Použi už schválený PNG V24 ako predobraz. V novej scéne vyrenderuj rovnaký 35 mm pohľad podľa lokálneho JSON zo snímky 181 a potvrď skutočnú kameru po vyhodnotení markeru. Porovnaj sprchu, sklo a jeho pätku, vstup, odtok, materiály a svetlo. Rovnakým pohľadom W01 over matnú vložku s denným a večerným svetlom podľa Grant B. Odlišné okolie V23 môže zmeniť odrazy, preto over najmä súkromie, obálky a priradenia. V otvorenom okne s Michalovými súčasnými preferenciami stačí krátky prechod obývačka → kúpeľňa, do B1 a na galériu. Historické FPS pre V23 nebolo merané. Prípadné spomalenie porovnaj s V23 v rovnakom prostredí.
- **Konečná cesta.** Po kontrolách ulož kandidáta na dohodnutú V25 cestu a otvor presne tento súbor v novom izolovanom procese. Zaznamenaj hash, počet bajtov, výsledky porovnaní, používateľskú skúšku a obnovovaciu cestu na V23. Doklady spotrebuje Orchestrátorka pred uzávierkou. Dočasný donor možno upratať po akceptácii a kontrole obnovy. Git zostáva Michalovi. Štart v chodbe, úpravy schodov, ďalšie izby a exteriér majú vlastné celky.

```text
Run entry: 25 | kysucka-moderna-chata-bathroom-walk-transfer-v25 | provisional | depends on: kysucka-moderna-chata-bathroom-review-and-walk-integration-v24 | handout: projects/kysucka_moderna_chata/00/25-bathroom-walk-transfer-v25/00_handout.md | evidence: use accepted V24 still and V22 source with the frozen Grant B to transfer the bathroom into a verified V23 walk derivative
```
