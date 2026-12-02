# 01_closure — V24 · Vzpriamený záber sprchy

**CELOK UZAVRETÝ ORCHESTRÁTOROM**

**2. 12. 2026 · Orchestrátorka celku · `kysucka-moderna-chata-bathroom-review-and-walk-integration-v24`**

Celok **V24** je uzavretý. Michal po zhliadnutí záberu napísal „Vsetko prijimam“ a požiadal o túto uzávierku pre Master. Prijatý obraz je jeden vzpriamený záber sprchy z presného kandidáta V22. Prenos kúpeľne do odvodeniny chôdze V23 sa v tomto celku nerobil. Git ostáva Michalovi.

## 1. Čo je prijaté

| Súbor | Úloha | Bajtov | SHA-256 |
|---|---|---:|---|
| `work/v24/review/sprcha_vzpriamene.png` | Prijatý vzpriamený záber | 2 233 349 | `851a2a4437ebbc78de2ee72d0a7e8e5df21d8cd5967679f1cdd5cba9db7e22c1` |
| `work/v24/review/V24_CAM_SHOWER_UPRIGHT.json` | Kamera a nastavenie renderu | 4 127 | `b92a450ee532b79cf2357f9f99993e4fe02dedb66279d5e0c416fa18e5fe5fd1` |
| `work/v22/kysucka_chata_interier_kupelna_v22.blend` | Prijatý zdroj kúpeľne, neuložený znova | 437 505 909 | `c5f1768bd8226b98d83c5a7bc7da926e4b14c44793798bd7e6ba2d5ded8eed93` |
| `work/v23/kysucka_chata_interier_walk.blend` | Chôdza, kontrolný predobraz, bez kúpeľne V22 | 288 938 920 | `1643f8afedb770a0309a88fbc4067a8f37b382382c1ff0c6560dd88e9ddd8696` |

Záber je 1 200 × 1 800, 8 bitov, RGBA. Kamera je `V24_CAM_SHOWER_UPRIGHT`, perspektíva 35 mm, senzor 24 × 36 mm vo vertikálnom fite, posuny `0,02095391` a `0,24907320`. Vyhodnotená odchýlka zvislice od svetového +Z je 0,0000037°. Render bol snímka 181, Cycles CPU, 64 vzoriek, OIDN Accurate/High, AgX/None. Pred prepnutím markeru bola aktívna kamera `Záber 07 | Obývačka a krb`. Scéna V22 sa neuložila.

Technický `implementation-PASS` je v `02_report_01.md`, SHA-256 `ffdc36579b4f3b59cc97520ff5834dea8822509beb5eb73e00e63987a003e877`. Zmrazený plán je `01_report_00.md`, 13 197 B, SHA-256 `b4e43fdb4e437b35e7191e0cc597e2528a17830fa969fcc2f51810849c48e36c`, stav plánu `PARTIAL`. Obal reportu je `01_report_01.md`, SHA-256 `a3971c1002cf633b71fbd38463f6e3b28028646c7fbf2a2717b5ff91e57b76b8`.

Pôdorys na porovnanie je `work/v22/renders/podorys.png`, SHA-256 `517a27536c50e7f4a3d2941f76c57f8f8df043f3da9e34ac2a228fd0e45b57e7`. Nahradený otočený záber je `work/v22/renders/sprcha.png`, SHA-256 `5cd3f53092a34ecf961d4b1a01bb7adbeb93f0de05845e21e2a2591048b6ce99`.

## 2. Čo Michal prijal spolu s obrazom

Viditeľné dosadnutie skla do tmavého kanála na podlahe, vstup vľavo od skla, hlavica v hornej časti záberu a odtok ako nízky tmavý obdĺžnik na vaničke. Fyzická spodná hrana skla je v nepriehľadnej pätke a tesnení: sklo začína na `Z 0,454`, pätka končí na `Z 0,465`, tesnenie `V22_Glass_Seal_West` siaha po `Z 0,468`. Túto hranu záber neukazuje. Kontrast odtoku je slabý. Obe medze sú súčasťou prijatia.

Písomná dispozícia v poznámkach celku V22 ostáva úlohou jeho orchestrátorky. Tento celok jej súbory neupravoval. `01_closure.md` v `00/22-ground-floor-bathroom-v22/` chýba. Veta „Vsetko prijimam“ je prijatie zapísané tu, pri zábere `851a2a44…` a zdroji `c5f1768b…`.

## 3. Čo tento celok nespravil

Kópia `work/v24/kysucka_chata_interier_walk_kupelna_v24.blend` nevznikla. V `work/v24/review/` sú len PNG a JSON. Chôdza V23, kanonický interiér `975e278c…` a exteriér `2121f6f4…` majú pri uzávierke hashe z tabuľky a z odseku nižšie. Preferencie sú `a063c6594ae5e3f423ec6589951732bfb757ad97b7e41af174cbbc70cf2e7522`. Vlastní ich Michal. Projektový HEAD je `3857e55f7b70fd4b6a0f40174457375f39e9eb57`, sledovaný strom je čistý. Meta HEAD v čase uzávierky je `423c67f271a245a1db47da42767fc64d01e51259`; táto uzávierka v ňom ešte nie je.

Zmrazený plán má pripravený prenos: kolekcia `57_BATHROOM_V22` má 60 objektov, štyri materiály mimo kolekcie sa majú pripojiť osobitne, grafit už má používateľov v kolekcii, a päť objektov `V19_Shower_Stone`, `V19_Shower_Glass`, `V19_Shower_Glass_Foot`, `V19_Basin_porcelain` a `V19_Bath_Mirror` dostane schválené materiály. Plán hlási nula obrázkových, driverových a knižničných závislostí týchto koreňov. Overenie pri skutočnom pripojení ostáva budúcemu grantu. Tento celok ten grant nevydal, lebo Michal po prijatí obrazu požiadal o uzávierku.

## 4. Ako má Master korigovať ďalší vývoj

1. **Ďalší interiérový grant otvára kópiu `1643f8af…`, nie kanonický súbor.** Kúpeľňu berie zo zdroja `c5f1768b…` a z prijatého záberu `851a2a44…`. Nová odvodenina je vlastný súbor. V23 ostáva obnovovací bod.
2. **Prenos je ohraničený zmrazeným plánom v `01_report_00.md`.** Zachovať skrinku, matnú vložku W01, obálky WC, umývadla a sprchy, puzdrá a portál. Spoločné materiály stien a okna ostanú chránené. Po pripojení má ostať nula externých knižníc.
3. **Do chôdze sa nevracia plot, les, lúka ani vonkajšie schody.** V náhľade ostáva vypnutých 392 bevelov a 135 weighted normals. Existujúcich 403 Geometry Nodes sa hromadne nevypína.
4. **Štartovacia kamera chôdze ostáva `Záber 07 | Obývačka a krb`.** Nová kamera chodby, úprava schodov, ďalšie izby a exteriér sú iné úlohy.
5. **Preferencie a Git ostávajú Michalovi.** Uzávierka ich nemení.
6. **Mapu behov tento celok nezapisuje.** Riadok nižšie je podklad pre Master.

## 5. Záznam uzavretia

```text
Declared closure signal: CELOK UZAVRETÝ ORCHESTRÁTOROM
Signal owner: orchestrator
Worker emission of closure signal: prohibited
Phase-qualified result: acceptance-PASS
Result artifact or commit: work/v24/review/sprcha_vzpriamene.png SHA-256 851a2a4437ebbc78de2ee72d0a7e8e5df21d8cd5967679f1cdd5cba9db7e22c1; sidecar work/v24/review/V24_CAM_SHOWER_UPRIGHT.json SHA-256 b92a450ee532b79cf2357f9f99993e4fe02dedb66279d5e0c416fa18e5fe5fd1; accepted source work/v22/kysucka_chata_interier_kupelna_v22.blend SHA-256 c5f1768bd8226b98d83c5a7bc7da926e4b14c44793798bd7e6ba2d5ded8eed93 at project commit 3857e55f7b70fd4b6a0f40174457375f39e9eb57
Result evidence: 02_report_01.md ffdc36579b4f3b59cc97520ff5834dea8822509beb5eb73e00e63987a003e877; Orchestrator readback on 2026-12-02 matched the PNG 1200x1800, the v24-camera chunk, the sidecar, and unchanged V22, V23, canonical, exterior and preference hashes
Accepted evidence: Michal replied Vsetko prijimam and asked for 01_closure.md; the visible glass-to-channel junction, entry, head and low-contrast drain are accepted together with the buried physical glass edge
Required preceding results: satisfied for the review still; the walk-transfer grant was specified in the frozen plan and was not issued
Cooperator-owned decisions: satisfied — Michal accepted the still and the V22 identity, then ordered closure of this whole before the transfer
Residual-risk disposition: satisfied — the V23 walk file remains 1643f8af… without the bathroom; the transfer recipe stays in 01_report_00.md b4e43fdb…; the V22 whole has no closure file and was not edited; preferences and Git stay Michal's
Upgrade-ledger reconciliation: complete (AGENTS.md declares no AP upgrade ledger)
Active-context reconciliation: complete
Active mutation: none
Closure authority: present
Implementation completion: implementation-PASS
Audit completion: not-required
Publication: not-applicable
Public Git equality: not-applicable
Orchestrator acceptance: acceptance-PASS
Closure actor: ORCHESTRATOR
Logical-whole closure: closed-by-ORCHESTRATOR
```

### Podklad pre Master

```text
Run entry: 24 | kysucka-moderna-chata-bathroom-review-and-walk-integration-v24 | closed | depends on: kysucka-moderna-chata-interior-walkthrough-v23, accepted visual result of V22 | handout: projects/kysucka_moderna_chata/00/24-bathroom-review-and-walk-integration-v24/00_handout.md | evidence: Michal accepted sprcha_vzpriamene.png 851a2a44… from unchanged V22 c5f1768b…; walk file 1643f8af… has no bathroom transfer; the measured append plan remains frozen in 01_report_00.md
```
