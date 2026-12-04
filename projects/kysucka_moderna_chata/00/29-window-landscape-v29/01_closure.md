# 01_closure — V29 · Krajina viditeľná cez okná

**CELOK UZAVRETÝ ORCHESTRÁTOROM**

**4. 12. 2026 · Orchestrátorka celku · `kysucka-moderna-chata-window-landscape-v29`**

Celok **V29** je uzavretý. Michal požiadal dokončiť posledný dotyk s workerom a potom napísať túto uzávierku. Tri ustálené zábery sú `implementation-PASS`. Ďalší grant nevydávam. Git ostáva Michalovi.

## 1. Čo sa zmenilo oproti V28

Za východným a galerijným sklom už nie sú zelené karty. Výhľad berie terén a lúku z zarovnaného exteriéru V20 v jeho vlastných výškach. Pod oknami ostáva dátum z −0,055 m a podlaha z 0,451 m, rozdiel 506 mm. Zem sa na prah nezdvíhala.

V Material Preview chôdze boli na skle biely kotúč oblohy, teplý kotúč na lúke a zrno cez tabuľu. Kotúče patria visiacej lampe a presahu ohňa. Zrno patrilo ditherovanému sklu. Posledný uložený súrodenec má pre Eevee vlastný výstup sveta, lesk oboch lámp vypnutý a okenné tabule ako čistý otvor `V29_CLEAR_OPENING`. Krbové sklo, sprcha, lampáš a fľaše tento materiál nemajú.

## 2. Čo je prijaté

| Súbor | Úloha | Bajtov | SHA-256 |
|---|---|---:|---|
| `work/v29/kysucka_chata_interier_walk_krajina_v29_sky.blend` | Kandidát na chôdzu | 541 498 653 | `d29306b1d7d5c32386b6eab08429699945896d6278921d7ccc4851c0a08ad99c` |
| `work/v29/kysucka_chata_interier_walk_krajina_v29.blend` | Krajinný súbor bez opravy oblohy | 536 159 575 | `1e14ee1d25091973a7722519a9f3f56f80fb233075593f025f7b5f8d52406c7b` |
| `work/v29/product_804bbc24.blend` | Obnova roztrhnutého importu | 497 915 746 | `804bbc24da20e0360ffd4ad9a41a6a8153e8455261bcbb06a38ec686d19683f2` |
| `work/v28/kysucka_chata_interier_walk_krb_vyhlad_v28.blend` | Vstup celku | 290 244 845 | `5757435a56cb3cd56981605906041b36ee2b71d32fcddda7465246efeac85d6d` |
| `work/v20/kysucka_chata_exterier_pivnica_v20_chodnik.blend` | Zdroj krajiny, nezmenený | 446 322 779 | `2121f6f46185c9914dce6944c792f6d032c8fdc7a17eb2728debfdc869881366` |

Chôdza ide zo súrodenca s oblohou. Má oba svetové výstupy, Cycles, snímku 181 a scénovú kameru `Záber 07 | Obývačka a krb`. Visiaca lampa má energiu 70, presah ohňa 22, a obe majú vypnutú viditeľnosť pre kameru aj pre lesk. `G01_lower_glass` a `G02_upper_glass` ostávajú v náhľade skryté. Viditeľné východné tabule sú `V10_GLASS_G01_lower_glass_clear` a `V10_GLASS_G02_upper_glass_clear`.

Preferencie ostali `a063c6594ae5e3f423ec6589951732bfb757ad97b7e41af174cbbc70cf2e7522`, 186 250 B. Projektový HEAD je `ff2fb46ae7c1d2bb2b563fdf7700251d05d8efa6`.

## 3. Zábery v stope

Ustálené zábery Material Preview, 28 mm, 1054 × 689, sú v `renders/vyhlad/`. Rovnaké bajty sú v `work/v29/view/touch/`.

| Záber | Bajtov | SHA-256 |
|---|---:|---|
| `east_a.png` | 824 783 | `b4c8152c60263306bd79e9cf184008e7c8e9ef9fd531490a110845aee6443328` |
| `east_a2.png` | 804 535 | `65098a77e47cf9ff0a24f517a9e8e11acfc280cb3c92a22900b9294322e43148` |
| `gallery.png` | 1 013 238 | `c587226a81d02c52e17da67b0cfb225473ba8c2201396fcfc004c2f104932f2e` |

Z obývačky aj z galérie je cez tabuľu lúka, zelený svah a obloha s mrakmi. Biely kotúč, teplý kotúč ani zrno cez tabuľu tam nie sú. Posun z A na A2 mení interiér pred oknom. Skoršia chôdza pred úplne čistým sklom je v `02_report_12.md`.

## 4. Čo ostáva pomenované

Sklo na oknách je čistý otvor, nie odrazová tabuľa. Lúka v náhľade je súvislá zelená plocha. Vzdialený svah je zelená textúra, nie jednotlivé stromy. Krátky trávnik je plochý. Rozdiel podlahy a terénu 506 mm ostáva. Súbor `1e14ee1d…` nemá zaplátanú oblohu chôdze. Hash súrodenca pred čistým sklom `c742e59e…` už na disku nie je. Architektonické tvrdenie tu nie je.

Obnova roztrhnutého importu je `804bbc24…`. Vstup celku ostáva V28 `5757435a…`. Exteriér V20 ostal `2121f6f4…`.

## 5. Ako má Master pokračovať

1. **Ďalší grant otvára `d29306b1…`.** Krajinný súbor bez opravy oblohy je `1e14ee1d…`. Obnova importu je `804bbc24…`. Vstup celku je V28 `5757435a…`.
2. **Čistý otvor, plochá lúka, mäkký svah a schod 506 mm sú limity tohto uzavretia.** Nie sú povolenie na ďalší zásah z tejto uzávierky.
3. **Mapu behov tento celok nezapisuje.** Riadok nižšie je podklad. Git ostáva Michalovi.

## 6. Záznam uzavretia

```text
Declared closure signal: CELOK UZAVRETÝ ORCHESTRÁTOROM
Signal owner: orchestrator
Worker emission of closure signal: prohibited
Phase-qualified result: acceptance-PASS
Result artifact or commit: work/v29/kysucka_chata_interier_walk_krajina_v29_sky.blend SHA-256 d29306b1d7d5c32386b6eab08429699945896d6278921d7ccc4851c0a08ad99c, 541498653 bytes, at project commit ff2fb46ae7c1d2bb2b563fdf7700251d05d8efa6
Result evidence: 02_report_13.md 19f5de032fd90e986337fbb924b7e96d65c1427dedb08c7f786e04ac9f0c806c; the three vyhlad PNGs matched the touch stills; product 1e14ee1d…, recovery 804bbc24…, V28 5757435a…, V20 2121f6f4…, and preferences a063c659… were unchanged when the Orchestrator read the hashes on 2026-12-04
Accepted evidence: Michal asked to finish the final touch with the worker and then write 01_closure.md; the Orchestrator judged the three settled frames sufficient
Required preceding results: satisfied — implementation-PASS of the landscape import, the sky sibling, and the clear-glass stills
Cooperator-owned decisions: satisfied — stop after that touch and keep the stills in the trace
Residual-risk disposition: satisfied — the window panes are a clear opening, the lawn is flat, the far hill is a soft green texture, and the 506 mm floor-to-grade step stay named limits; no architectural claim; Git stays Michal's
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
Run entry: 29 | kysucka-moderna-chata-window-landscape-v29 | closed | depends on: kysucka-moderna-chata-fireplace-and-window-view-v28 | handout: projects/kysucka_moderna_chata/00/29-window-landscape-v29/00_handout.md | evidence: walk candidate d29306b1… shows meadow, far hill, and sky through clear panes at east A, east A2, and the gallery; landscape file without the sky patch is 1e14ee1d…; torn-import recovery is 804bbc24…; V28 5757435a… remains the whole's input
```
