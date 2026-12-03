# 01_closure — V27 · Dispozícia a záverečný vzhľad poschodia

**CELOK UZAVRETÝ ORCHESTRÁTOROM**

**3. 12. 2026 · Orchestrátorka celku · `kysucka-moderna-chata-upper-floor-layout-v27`**

Celok **V27** je uzavretý. Michal potvrdil, že chôdza funguje, požiadal o posledný realistickejší zásah s rendermi pred a po a potom o uzávierku. Páry som pozrela. Ďalšie ladenie nepotrebujeme. Git ostáva Michalovi.

## 1. Čo je prijaté

| Súbor | Úloha | Bajtov | SHA-256 |
|---|---|---:|---|
| `work/v27/kysucka_chata_interier_walk_poschodie_zaver_v27.blend` | Prijatý záver poschodia | 290 274 619 | `c5b529edd066d11fca3796348e763e5089549b60adf2616cdc629d4da1592935` |
| `work/v27/kysucka_chata_interier_walk_poschodie_formy_v27.blend` | Obnova posledného zásahu | 289 840 693 | `bc286251265cbbdfdcb1a0be6a02d6dcc0c5c7d913acd90c55483736fbccd7b4` |
| `work/v27/kysucka_chata_interier_walk_poschodie_zariadenie_v27.blend` | Obnova foriem | 289 455 677 | `a91b8394d281a0eaff0adf152454f43473cc5e10febdebea5bbd313f59792b8a` |
| `work/v27/kysucka_chata_interier_walk_poschodie_materialy_v27.blend` | Obnova palety | 288 987 140 | `bf2917e1cdd030f86c4221ce85e205d046a5b5f14195e4604ad77e5f572d6e2b` |
| `work/v27/kysucka_chata_interier_walk_poschodie_dispozicia_v27.blend` | Obnova dispozície | 288 979 917 | `19aaa3f29cab77e20237f03f9ae50f7f345b8a062503c2d5e5555cf78075e396` |
| `work/v26/kysucka_chata_interier_walk_vstup_v26.blend` | Vstup celého reťazca | 288 965 470 | `763262802920de658f7a4bc790d1cb0d3dc709a5c1eed1a0fab8e67e3e53f486` |

Program je západná spálňa, otvorená východná galéria, pracovňa a knižnica. Schody, krov, komín, fasáda, vstupný pohľad a scénová kamera `Záber 07 | Obývačka a krb` ostali. V súbore je 1 111 objektov, 21 kolekcií, nula externých knižníc a 26 kamier.

Posledný technický `implementation-PASS` je `01_report_12.md`, SHA-256 `b1f4d3e4096dd0bfecdb52dbc1dffad857c7f257cf7026f09a19151cbd0d2741`. Deväť snímok v `renders/final/` sedí s jeho tabuľkou. Pred je vľavo, po je vpravo. Priemerná jasnosť spálne stúpla z 49,89/255 na 86,04/255. Galéria ukazuje čalúnené kreslo a koberec namiesto kocky. Pracovňa ukazuje zošit na stole.

## 2. Čo Michal prijal

Chôdzu na dispozícii prijal vetou, že funguje všetko. Paletu, posteľ so svetlom, kreslo, gitaru a knihy prijal ako vrstvy. Posledný zásah si vypýtal ako záver a párové rendery ako dôkaz zmeny. Ďalšie ladenie po pároch nežiadal. Uzávierku vypýtal, ak ladenie už netreba.

## 3. Technika pred a po

Ďalší vizuálny celok má túto techniku dodržať. Inak sa zlepšenie nedá oddeliť od zmeny kamery alebo svetla.

1. Pred zmenou vyrenderovať zmrazený súbor a neuložiť ho. Hash pred renderom aj po ňom musí byť ten istý.
2. Upraviť len kópiu. Po uložení a po renderoch musí ostať hash kópie rovnaký.
3. Oba behy použijú tie isté oči, rotácie, ohniská, orez, expozíciu, svet a svetlá scény. Tu to bolo Cycles CPU, 32 vzoriek, osem vlákien a OIDN, 640 px na šírku.
4. Porovnanie je jeden obraz: pred vľavo, po vpravo, bez zmeny pixelov. Predchádzajúce priečinky renderov sa neprepisujú. Nový krok dostane nový priečinok.
5. Snímka, ktorá nesedí s párom, nie je dôkaz zlepšenia.

## 4. Čo ostáva otvorené

Monitor v pracovni je v tomto zábere zakrytý čiernym blokom. Od bloku má 12 mm, ale v zábere ho nevidno. Prehoz leží asi 12 mm nad perinou a nedotýka sa jej. Svetlo postele je stále sústredený kruh, skriňa za posteľou je tmavšia než posteľ. Čítacia kocka je skrytá, nie zmazaná. Kreslo, gitara, knihy a bielizeň sú postavené siete, nie nábytok z ôsmich referencií. Zábradlie v galérii zakrýva spodky niektorých kníh.

Horná kúpeľňa, druhá spálňa, kuchyňa a nové okná v programe nie sú. Drsnosť skla 0,07 a architektonické tvrdenie tento celok nerieši. Osobitné meranie odozvy chôdze V26 voči záveru nie je. Chôdza bola prijatá pred posledným zásahom. Koberec má 8 mm, kreslo sedí v pôvodnej obálke kocky a monitor so zošitom sú na stole.

## 5. Ako má Master pokračovať

1. **Ďalší interiérový grant otvára `c5b529ed…`.** Obnova posledného zásahu je `bc286251…`. Vstup celého reťazca ostáva V26 `76326280…`.
2. **Vizuálnu zmenu dokladať párom pred/po** podľa časti 3. Samotný nový záber z iného miesta nestačí.
3. **Skrytú kocku, zakrytý monitor a medzeru prehozu neriešiť**, kým si to Michal vypýta. Nie sú podmienkou tohto uzavretia.
4. **Mapu behov tento celok nezapisuje.** Riadok nižšie je podklad. Git ostáva Michalovi.

## 6. Záznam uzavretia

```text
Declared closure signal: CELOK UZAVRETÝ ORCHESTRÁTOROM
Signal owner: orchestrator
Worker emission of closure signal: prohibited
Phase-qualified result: acceptance-PASS
Result artifact or commit: work/v27/kysucka_chata_interier_walk_poschodie_zaver_v27.blend SHA-256 c5b529edd066d11fca3796348e763e5089549b60adf2616cdc629d4da1592935, 290274619 bytes, at project commit 3857e55f7b70fd4b6a0f40174457375f39e9eb57
Result evidence: 01_report_12.md b1f4d3e4096dd0bfecdb52dbc1dffad857c7f257cf7026f09a19151cbd0d2741; nine PNGs under renders/final/ matched that report; forms bc286251… and V26 76326280… were unchanged when the Orchestrator read the hashes on 2026-12-03
Accepted evidence: Michal said the walk works, asked for one last realism pass with before/after renders, and asked for 01_closure.md if no further fine-tuning was needed; the Orchestrator judged the three comparisons sufficient
Required preceding results: satisfied — implementation-PASS of the final pass
Cooperator-owned decisions: satisfied — programme, palette, furnish forms, richer forms, and the decision to finish
Residual-risk disposition: satisfied — monitor masked in the study view, throw 12 mm above the duvet, hidden reading cube, concentrated bed light, and built forms rather than reference furniture stay named limits; no architectural claim; Git stays Michal's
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
Run entry: 27 | kysucka-moderna-chata-upper-floor-layout-v27 | closed | depends on: kysucka-moderna-chata-interior-walk-entry-v26 | handout: projects/kysucka_moderna_chata/00/27-upper-floor-layout-v27/00_handout.md | evidence: Michal accepted the walk and the final before/after pass; blend c5b529ed… is the upper-floor result; forms bc286251… recovers the last edit; V26 76326280… remains the chain entry; later visual steps keep matched before/after renders
```
