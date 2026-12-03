# 01_closure — V28 · Výhľad cez presklenie a oheň v krbe

**CELOK UZAVRETÝ ORCHESTRÁTOROM**

**3. 12. 2026 · Orchestrátorka celku · `kysucka-moderna-chata-fireplace-and-window-view-v28`**

Celok **V28** je uzavretý. Michal požiadal o jeden posledný dotyk a potom o túto uzávierku. Dotyk farby plameňa je `PARTIAL`. Ďalší grant nevydávam. Git ostáva Michalovi.

## 1. Príčina výhľadu

V prijatej chôdzi V27 za východným a galerijným sklom nebola krajina. Číre sklo `V10_MAT_GLASS_CLEAR` prepúšťalo v Solid aj v Cycles. Sivá plocha v Solid bola prázdny výhľad. Severné tabule `W01_glass` až `W04_glass` používajú `MAT_GLASS`. V Solid svedka skrývali, v Cycles ho prepúšťali. Drsnosť 0,07 je hodnota Principled shadera a nebola príčinou. Skryté `G01_lower_glass` a `G02_upper_glass` ostali skryté. Chôdza Walk Navigation v tomto celku nemala záznam od Workera. Uložený pohľad `V17 | 3D scéna` / `Layout` ostal Solid.

## 2. Čo je prijaté

| Súbor | Úloha | Bajtov | SHA-256 |
|---|---|---:|---|
| `work/v28/kysucka_chata_interier_walk_krb_vyhlad_v28.blend` | Kandidát, posledný uložený oheň | 290 244 845 | `5757435a56cb3cd56981605906041b36ee2b71d32fcddda7465246efeac85d6d` |
| `work/v28/fire/product_5f4901d7.blend` | Obnova pred posledným dotykom jasu | 290 249 795 | `5f4901d7f068c330f8d7698c86250aacafd995eab90a60db16af333f3b624caf` |
| `work/v28/fire/product_86d77330.blend` | Obnova výhľadu pred ohňom | 290 274 921 | `86d7733005ec42576563186e602ca4ffe96f58104edeb26b89895a76be5db649` |
| `work/v28/view/product_bd936304.blend` | Obnova výhľadu s kartami pri skle | 290 289 638 | `bd93630419bb85418fdd588938033e69fa4a00956b0c66d6223ac8edd3b32ddc` |
| `work/v27/kysucka_chata_interier_walk_poschodie_zaver_v27.blend` | Vstup celku | 290 274 619 | `c5b529edd066d11fca3796348e763e5089549b60adf2616cdc629d4da1592935` |

Výhľad je hrubá zem z `V11_TERRAIN_NEAR_V20` v nameraných výškach. Pod oknami je dátum z −0,055 m, podlaha je z 0,451 m, rozdiel je 506 mm. Zem sa nezdvíhala na prah. Na okraji výrezu je 24 zelených kariet. `MAT_GLASS` má v náhľade alfa 0,08, metódu `BLENDED` a `show_transparent` na `W01` až `W04`. Principled drsnosť 0,07 ostala. `V10_MAT_GLASS_CLEAR` sa nemenil.

Oheň je šesť ohnutých jazykov, dvanásť uhlíkov a štyri nové klady vnútri vložky. Pôvodná sieť polien do vložky nevstupuje. Svetlá sú 110 a 22, farby a polohy ostali. Materiály zdieľané s `V10_DECOR_COFFEE` sa nemenili. Scénová kamera `Záber 07 | Obývačka a krb`, snímka 181 a osem markerov ostali. Studené otvorenie malo 1 149 objektov, 0 knižníc a 26 kamier.

## 3. Rendery v stope

Pohľady sú v `renders/vyhlad/`. Páry majú pred vľavo a po vpravo. Východ a galéria ukazujú zem a oblohu. Karty sú oddelené zelené obdĺžniky, nie les. Sever ukazuje terén cez `MAT_GLASS`.

Krb je v `renders/krb/`. Široký záber je z oka `(12,8, 4,8, 2,05)` a z väčšej časti ho zakrýva kamenný pilier a guľová lampa. Tie sa neposúvali. Detail je z oka `(12,4, 3,6, 1,35)`. Jazyky sú ohnuté a na zábere skoro biele. Jadro so silou 40 aj jediné zníženie na 14 pri okraji so silou 8 nechalo biely jazyk a tenký svetlý okraj. Tretí pokus sa nerobil.

Hashe snímok sú v `02_report_05.md`.

## 4. Čo ostáva pomenované

Farebný test jadra a oranžového okraja neprešiel. Široký záber krbu oheň takmer neukazuje. Karty nie sú stromy z exteriéru. Výrez siaha len po sieť `V11_TERRAIN_NEAR_V20`, približne 28 m na východ a 14 m na juh. `V11_TERRAIN_FAR` sa nevyhodnocoval. Chôdza finálneho kandidáta v tomto celku nemá workerský záznam. Architektonické tvrdenie tu nie je.

Obnova pred bielym dotykom je `5f4901d7…`. Vstup celku ostáva V27 `c5b529ed…`. Exteriér `work/v20/kysucka_chata_exterier_pivnica_v20_chodnik.blend` ostal `2121f6f46185c9914dce6944c792f6d032c8fdc7a17eb2728debfdc869881366`.

## 5. Ako má Master pokračovať

1. **Ďalší grant otvára `5757435a…`.** Obnova posledného jasu je `5f4901d7…`. Vstup celku je V27 `c5b529ed…`.
2. **Biely jazyk, zakrytý široký záber a zelené karty sú limity tohto uzavretia.** Nie sú povolenie na ďalší zásah z tejto uzávierky.
3. **Mapu behov tento celok nezapisuje.** Riadok nižšie je podklad. Git ostáva Michalovi.

## 6. Záznam uzavretia

```text
Declared closure signal: CELOK UZAVRETÝ ORCHESTRÁTOROM
Signal owner: orchestrator
Worker emission of closure signal: prohibited
Phase-qualified result: acceptance-PASS
Result artifact or commit: work/v28/kysucka_chata_interier_walk_krb_vyhlad_v28.blend SHA-256 5757435a56cb3cd56981605906041b36ee2b71d32fcddda7465246efeac85d6d, 290244845 bytes, at project commit c5cf7f609a6ad183b55c71dd4101529b01c6321c
Result evidence: 02_report_05.md c54e6d91c5558a2bbd981fcc82a78748b08995f2905780334be378b30f92d856; view PNGs under renders/vyhlad/ matched the card stills; fire PNGs under renders/krb/ matched the partial touch; V27 c5b529ed… and preferences a063c659… were unchanged when the Orchestrator read the hashes on 2026-12-03
Accepted evidence: Michal asked for one final touch and then 01_closure.md; the Orchestrator judged the view pairs sufficient and the fire-colour test unmet after the one allowed retry
Required preceding results: satisfied — implementation-PASS of the view and the first fire, PARTIAL of the colour touch
Cooperator-owned decisions: satisfied — stop after that touch and keep the renders in the trace
Residual-risk disposition: satisfied — white tongues with a thin pale edge, wide fire view blocked by the pier and the lamp, schematic green cards, and the 506 mm floor-to-grade step stay named limits; no architectural claim; Git stays Michal's
Upgrade-ledger reconciliation: complete (AGENTS.md declares no AP upgrade ledger)
Active-context reconciliation: complete
Active mutation: none
Closure authority: present
Implementation completion: implementation-PASS for the view and the first fire; the colour touch is PARTIAL
Audit completion: not-required
Publication: not-applicable
Public Git equality: not-applicable
Orchestrator acceptance: acceptance-PASS
Closure actor: ORCHESTRATOR
Logical-whole closure: closed-by-ORCHESTRATOR
```

### Podklad pre Master

```text
Run entry: 28 | kysucka-moderna-chata-fireplace-and-window-view-v28 | closed | depends on: kysucka-moderna-chata-upper-floor-layout-v27 | handout: projects/kysucka_moderna_chata/00/28-fireplace-and-window-view-v28/00_handout.md | evidence: view through the glass is the measured exterior grade plus 24 outer cards; fire candidate 5757435a… keeps white tongues after one colour retry; pre-touch fire 5f4901d7… and V27 c5b529ed… recover the earlier states
```
