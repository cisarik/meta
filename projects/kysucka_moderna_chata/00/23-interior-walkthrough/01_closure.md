# 01_closure — V23 · Interiérový prechod bez exteriéru

**CELOK UZAVRETÝ ORCHESTRÁTOROM**

**2. 12. 2026 · Orchestrátorka celku · `kysucka-moderna-chata-interior-walkthrough-v23`**

Celok **V23** je uzavretý. Pracovný interiér na chôdzu je `work/v23/kysucka_chata_interier_walk.blend`. Ťažký kanonický súbor ostáva nedotknutý a nie je súbor, ktorý sa má otvárať v okne. Git, vizuálny projekt, kúpeľňa V22 ani exteriérová línia sa týmto celkom neuzatvárajú.

## 1. Čo je výsledok

| Súbor | Úloha | Bajtov | SHA-256 |
|---|---|---:|---|
| `work/v23/kysucka_chata_interier_walk.blend` | Interiér na chôdzu | 288 938 920 | `1643f8afedb770a0309a88fbc4067a8f37b382382c1ff0c6560dd88e9ddd8696` |
| `blender/kysucka_chata_interier.blend` | Kanonický súbor, neotvárať v okne | 437 469 874 | `975e278c3bbd3a6b9e9ffe3d18194b2539c9f10fd25d79e386dfd44270cb62e0` |
| `work/v22/kysucka_chata_interier_kupelna_v22.blend` | Kúpeľňa, vlastný kandidát | 437 505 909 | `c5f1768bd8226b98d83c5a7bc7da926e4b14c44793798bd7e6ba2d5ded8eed93` |
| `work/v20/kysucka_chata_exterier_pivnica_v20_chodnik.blend` | Exteriérová autorita, nezmenená | 446 322 779 | `2121f6f46185c9914dce6944c792f6d032c8fdc7a17eb2728debfdc869881366` |

Michal po otvorení kópie napísal „Výborne“. Beriem to ako jeho prijatie, že súbor v okne ide a prechod do pivnice aj na galériu je použiteľný. Technický `implementation-PASS` je v `01_report_00.md`, SHA-256 `e3696e999ff0e3acea506cf998b5009f6d85890cb27399c1cbc2b0e1e11de998`.

Studené otvorenie kópie v izolovanom Blenderi 5.3.0, build `02f0899d78e3`, nič neukladalo. Kamera je `Záber 07 | Obývačka a krb`. Objektov je 1 016, kolekcií 19, externá knižnica chýba. `V19_STAIR_TREAD_01`, `V19_STAIR_TREAD_13`, `V10_STAIR_treads`, `V10_GALLERY_slab`, `V10_FLOOR_oak_V19_STUDY`, `56_BASEMENT_V19` a `10_ENVELOPE` sú prítomné. Všetkých 392 bevelov a 135 weighted normals má v okne vypnuté prepočítavanie. Geometrické nody v okne ostávajú zapnuté, je ich 403. Pri uzávierke majú štyri scény hashe z tabuľky. Projektový `HEAD` je `3857e55f7b70fd4b6a0f40174457375f39e9eb57` a sledovaný strom je čistý.

## 2. Prečo kanonický súbor mrzol

Pozadie ho načíta asi za 0,3 s. Okno zamŕzalo na vyhodnotení modifikátorov. Pred odľahčením mal súbor 2 522 objektov, 2 895 559 základných polygónov, 563 Geometry Nodes, 909 bevelov a 584 weighted normals. Samotný `V05_FENCE` mal 405 bevelov a 405 weighted normals. Objekty s vonkajším názvom držali 1 734 833 polygónov. Zabalené obrázky mali 354 322 661 B.

Kópia zmazala 44 vonkajších kolekcií, medzi nimi plot, lúku, les, sad, terén, svahy a vonkajší vstup do pivnice `V20_B1_ENTRANCE`, `V20_FOUNDATION` a `V20_ENTRANCE_PATH`. Základné polygóny klesli na 646 049, obrázky na 187 a súbor na 289 MB. Recept je `work/v23/strip_exterior_v23.py`. Diff je `work/v23/strip_v23_diff.json`.

Desať objektov bolo naraz vo vonkajšej kolekcii aj v `56_BASEMENT_V19`. Vonkajšia väzba sa zmazala, pivničná ostala: `BASE_slab_V19_STUDY`, `V11_TERRAIN_NEAR_V19_STUDY`, `V19_B1_West_Stone`, `V19_DOOR_B1_STORE`, `V19_Store_Door_Handle`, `V19_Store_Open_Door_Glass`, `V19_Store_Open_Door_Tip`, `V19_Store_Open_Frame_Bottom`, `V19_Store_Open_Frame_Top`, `V19_Store_Open_Steel_Trim`.

Schody do pivnice sú `V19_STAIR_TREAD_01` až `_13`, horný stupeň `Z 0,216–0,258`, dolný `Z −2,099 až −2,057`. Schody na galériu sú `V10_STAIR_treads`, `Z 0,576–3,250`. Podlaha prízemia je `Z +0,451`, podhľad galérie `Z +3,050`.

## 3. Čo ostáva mimo tohto celku

1. **Kanonický súbor sa nepovýšil.** `975e278c…` je obnoviteľný ťažký originál. Do okna patrí len `1643f8af…`, kým Michal výslovne nepovie, že sa má stať hlavným súborom. Git ostáva jemu.
2. **Gravitácia nie je v blend súbore.** Je v jeho preferenciách Blenderu. Pri grante boli `ae7a8626c3f41081ac7dde07f2ddcf2ab7d09c807a16ae2bdd5f6d233f88a9c0`. Pri tejto uzávierke sú `a063c6594ae5e3f423ec6589951732bfb757ad97b7e41af174cbbc70cf2e7522`. Scény som nemenila. Zmenu spôsobil jeho krok Walk Navigation. Ďalší grant preferencie nesmie vracať ani prepisovať.
3. **Snímky chôdze a FPS nie sú v evidencii.** Prijatie je jeho veta „Výborne“, nie nameraná snímková frekvencia.
4. **Kúpeľňa V22 nie je v tejto kópii.** Technicky je `implementation-PASS`, vizuálne ju neprijal. Záber sprchy je otočený o 57,8° a spodok skla je mimo výrezu. Vrstva `57_BATHROOM_V22` žije len v `work/v22/`.
5. **Exteriér je samostatná línia.** Autorita ostáva `work/v20/kysucka_chata_exterier_pivnica_v20_chodnik.blend`, `2121f6f4…`. Do prechodového súboru sa lúka, les, plot a terén nevracajú.
6. **Vonkajšie schody do pivnice v prechodovom súbore nie sú.** Vnútorné `V19_STAIR_*` áno. Cesta z exteriéru dverami pivnice patrí exteriérovej línii.
7. **Štartovacia kamera je obývačka**, nie miesto pri dverách. Chôdza začína odtiaľ, kde kamera stojí.

## 4. Ako má Master korigovať ďalší vývoj

Ďalší interiérový grant otvára kópiu `1643f8af…`, nie kanonický `975e278c…`. Kanonický súbor je záloha hmoty. Exteriérový grant otvára exteriérový súbor a do interiéru nespája vegetáciu.

1. **Nepúšťať bevely späť do okna.** 392 bevelov a 135 weighted normals je v náhľade vypnutých zámerne. Render ich stále počíta. Hromadné `show_viewport = True` vráti zamrznutie.
2. **Geometrické nody nechať, kým okno stačí.** Ostáva ich 403, najmä obklad a nábytok. Ak Michal znova nahlási sekundy na jeden krok, ďalší grant vypne náhľad len pomenovanej skupiny obkladu a zmeria rozdiel. Nevypínať nody nábytku naslepo, lebo bez nich nábytok zmizne.
3. **Kúpeľňu zlúčiť až po jeho vizuálnom áno.** Pred zlúčením opraviť záber sprchy na vzpriamenú kameru aspoň 35 mm a ukázať spodok skla. Potom preniesť `57_BATHROOM_V22` do kópie prechodu. Drevenú skrinku, matnú vložku W01 a proxy WC, umývadla a sprchy neposúvať. Ich zameranie je v poznámkach V22.
4. **Chôdzu zakotviť kamerou v chodbe.** Nová kamera vo výške očí pri `Záber 07` nestačí ako štart prechodu. Ďalší grant môže pridať jednu kameru v chodbe, bez zmeny jeho preferencií. Gravitáciu mu znova nenastavovať.
5. **Svetlú výšku schodov overiť valcom 0,700 × 2,100 m**, ak bude grant o priechode. Nové schody nekresliť, kým meranie neukáže medzeru a Michal ju neprijme. Horný stupeň pivnice končí na `Z +0,258` a podlaha prízemia je `Z +0,451`.
6. **Kvalitu interiéru dvíhať v tejto kópii.** Materiály, svetlá a detail izieb patria sem. Nové objekty do vlastnej kolekcie, nie do `10_ENVELOPE` ani `56_BASEMENT_V19`. Spoločné steny `WALL_*` a okná `W01_*` nedostávajú celoplošný materiál kúpeľne.
7. **Desať zdvojených objektov v ďalšom stripe pomenovať v grante.** Pravidlo „zmaž kolekciu aj objekty“ by zmazalo aj ich pivničnú kópiu. Diff už vie ich mená.
8. **Git, `AGENTS.md` ani mapu behov tento celok nemení.** Zápis do mapy behov patrí Master alebo Michalovi. Riadok nižšie je podklad, nie zápis.

## 5. Záznam uzavretia

```text
Declared closure signal: CELOK UZAVRETÝ ORCHESTRÁTOROM
Signal owner: orchestrator
Worker emission of closure signal: prohibited
Phase-qualified result: acceptance-PASS
Result artifact or commit: work/v23/kysucka_chata_interier_walk.blend SHA-256 1643f8afedb770a0309a88fbc4067a8f37b382382c1ff0c6560dd88e9ddd8696; canonical blender/kysucka_chata_interier.blend remains 975e278c3bbd3a6b9e9ffe3d18194b2539c9f10fd25d79e386dfd44270cb62e0 at project commit 3857e55f7b70fd4b6a0f40174457375f39e9eb57
Result evidence: 01_report_00.md e3696e999ff0e3acea506cf998b5009f6d85890cb27399c1cbc2b0e1e11de998; Orchestrator cold open on 2026-12-02 matched 1016 objects, 19 collections, camera Záber 07 | Obývačka a krb, zero libraries, both stairs, 392 viewport-disabled bevels and 403 viewport geometry nodes
Accepted evidence: Michal replied Výborne after opening the walk copy; exterior collections removed; basement and gallery stairs retained; canonical file byte-identical
Required preceding results: satisfied
Cooperator-owned decisions: satisfied — Michal ordered an interior walk with gravity and the exterior kept aside; he accepted the copy by Výborne; Git and preference edits remain his
Residual-risk disposition: satisfied — canonical promotion, V22 visual merge, exterior line, FPS measurement, and the preference delta a063c659… stay outside this whole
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
Run entry: 23 | kysucka-moderna-chata-interior-walkthrough-v23 | closed | depends on: kysucka-moderna-chata-canonical-interior-promotion-v21 | handout: not-written | evidence: walk copy work/v23/kysucka_chata_interier_walk.blend 1643f8af… opens without the exterior bulk; canonical 975e278c… retained and must not be the GUI file; V22 bathroom c5f1768b… remains visually unaccepted and unmerged; exterior authority stays 2121f6f4…
```
