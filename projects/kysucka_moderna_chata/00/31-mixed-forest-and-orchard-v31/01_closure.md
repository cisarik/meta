# 01_closure — V31 · Zmiešaný les, hustejšia tráva a jabloň pri chate

**CELOK UZAVRETÝ ORCHESTRÁTOROM**

**5. 12. 2026 · Orchestrátorka celku · `kysucka-moderna-chata-mixed-forest-and-orchard-v31`**

Celok **V31** je uzavretý. Michal vizuálne potvrdil tento kandidát, požiadal o posledný dotyk a o túto uzávierku pre Master. Posledný dotyk je uzávierka sama. Súbor som neotvorila a neuložila, lebo prijatie platí pre jeho terajšie bajty. Ďalší grant z tohto celku nevydávam. Git ostáva Michalovi.

## 1. Čo sa zmenilo oproti V30

Do kópie prijatého V30 pribudli tri vlastnené kolekcie. `61_VIEW_V31_FOREST` má 30 zdieľaných stromov v troch skupinách: severný a južný okraj lúky nesú detailné smreky, buk a brezu, vzdialenejšia južná skupina ľahšie vetvy. `62_VIEW_V31_MEADOW` pridáva 100 trsov na siedmich nosičoch. V troch maskách ide počet z 796 na 896, teda 54, 31 a 15 trsov. `63_VIEW_V31_APPLE` nesie obnovenú jarnú jabloň z V20 na pôvodnej matici a jednu novú jabloň na `[16,55, 4,45, −0,054973]` m, yaw 27°, mierka 0,48. Obe zdieľajú dve lokálne siete. Dvadsaťosem skrytých plodov sa neprenieslo.

Vonkajšie knižnice Blenderu sú nula. Záznam knižnice V20 mal po append jedného používateľa, prázdne odkazy a vypnutý falošný používateľ. Jedno povolené `libraries.remove` s `do_unlink` ho odstránilo. Terénne vrcholy, interiér, krb, čisté okná, oba svetové výstupy, snímka 181, kamera 07, markery, uložený vstup a preferencie ostali. Podlaha a dátum pri chate ostávajú, rozdiel 506 mm. Kredity PlantCatalog a Lassi Kaukonen, CC BY 4.0, ostávajú pri smrekoch a jabloni.

## 2. Čo je prijaté

| Súbor | Úloha | Bajtov | SHA-256 |
|---|---|---:|---|
| `work/v31/kysucka_chata_interier_walk_les_luka_jablon_v31.blend` | Prijatý kandidát | 643 715 071 | `274e1d8436b5c6a4ca9bbd904c0edd4c65f5404644646a30e2c76a4029cc9d11` |
| `work/v30/kysucka_chata_interier_walk_luka_v30.blend` | Vstup celku, nezmenený | 635 947 362 | `ecf2f9f4a95fba73128d6d31c831a134a69164d445d62e7da81fd5093e6724ff` |
| `work/v20/kysucka_chata_exterier_pivnica_v20_chodnik.blend` | Donor jablone, nezmenený | 446 322 779 | `2121f6f46185c9914dce6944c792f6d032c8fdc7a17eb2728debfdc869881366` |
| `work/v29/kysucka_chata_interier_walk_krajina_v29_sky.blend` | Svedok, nezmenený | 541 498 653 | `d29306b1d7d5c32386b6eab08429699945896d6278921d7ccc4851c0a08ad99c` |
| `work/v29/kysucka_chata_interier_walk_krajina_v29.blend` | Svedok, nezmenený | 536 159 575 | `1e14ee1d25091973a7722519a9f3f56f80fb233075593f025f7b5f8d52406c7b` |
| `work/v29/product_804bbc24.blend` | Svedok, nezmenený | 497 915 746 | `804bbc24da20e0360ffd4ad9a41a6a8153e8455261bcbb06a38ec686d19683f2` |

Chôdza ide z prijatého kandidáta. Nameraná trasa má 217 transformácií, Material Preview, 947 × 689. Vyšší p95 je 59,91 ms proti 58,90 ms z V30, pomer 1,017. Najdlhší zásek je 351 ms. Prah 1,5× ani jednu sekundu to neprekročilo.

Preferencie ostali `a063c6594ae5e3f423ec6589951732bfb757ad97b7e41af174cbbc70cf2e7522`, 186 250 B. Projektový HEAD je `ff2fb46ae7c1d2bb2b563fdf7700251d05d8efa6`.

## 3. Zábery v stope

Páry Material Preview, 28 mm, 2108 × 689, sú v `work/v31/review/04/`. Vľavo je V30, vpravo V31. Hashe som znova odčítala 5. 12. 2026.

| Súbor | Bajtov | SHA-256 |
|---|---:|---|
| `east_a_pair.png` | 1 161 341 | `23d646b07977d3daf5ef5af959023e0797027854f122b52d38395008f0ff71b2` |
| `east_a2_pair.png` | 1 141 332 | `b73d818251e666711862a25215e389fe2e22b2f6d1aa0003e99c09107a656304` |
| `gallery_pair.png` | 1 146 626 | `4dbc784211ff6fda068da17e0f69e1d33d1768f17756ef380566d7696776866b` |
| `apple_detail.png` | 1 354 778 | `b673c2305ca1c31eb8ce4104b112b0170928b472a3876fbc11ef42cb616a664e` |

Z obývačky je na svahu zmiešaný porast so smrekmi a listnáčmi. Stred lúky ostáva otvorený. Nová kvitnúca jabloň je z obývačky čitateľná. Z galérie je menšia, vpravo od komína. Detail ukazuje kôru, vetvenie a kvety. Rámy okien na pároch sedia.

Report `01_report_04.md` má 4 777 B a SHA-256 `367bba1b9c48329cebf19670c785be72368a08f1b595a9cc2a440b0e8421be89`.

## 4. Čo ostáva pomenované

**Fotografická kresba stredu lúky nie je v prijatých bajtoch.** Skúška je `work/v31/review/04/material_trial.blend`, 643 728 284 B, SHA-256 `e4af91ab14169c71bfd7e84d969280e6d8301ed285ef74e7aa3558f815f192d0`. Pár `east_a_material_trial_pair.png` má 986 613 B a SHA-256 `2119e257a0b0c7c88235afe3cf2acb0dc127eaada9ba8aeea480f1a32aa15740`. Do kandidáta nevošla. Ďalší celok ju môže prijať len novým grantom.

Stred lúky ostáva široko rovnejší. Tridsať stromov je porast pri chate, nie hustý les celého údolia. Nová jabloň má mierku 0,48 a výšku približne 2 m. Sklo okien je čistý otvor. Schod 506 mm ostáva. Architektonické tvrdenie tu nie je.

Vstup celku ostáva V30 `ecf2f9f4…`. Donor ostáva V20 `2121f6f4…`.

## 5. Ako má Master pokračovať

1. **Ďalší grant otvára `274e1d84…`.** Vstup tohto celku je `ecf2f9f4…`. Donor jablone je `2121f6f4…`.
2. **Fotografická skúška terénu nie je súčasťou prijatého súboru.**
3. **Rovnejší stred lúky, rozsah tridsiatich stromov, mierka novej jablone, čistý okenný otvor a schod 506 mm sú limity tohto uzavretia.** Nie sú povolenie na ďalší zásah z tejto uzávierky.
4. **Mapu behov tento celok nezapisuje.** Riadok nižšie je podklad. Git ostáva Michalovi.

## 6. Záznam uzavretia

```text
Declared closure signal: CELOK UZAVRETÝ ORCHESTRÁTOROM
Signal owner: orchestrator
Worker emission of closure signal: prohibited
Phase-qualified result: acceptance-PASS
Result artifact or commit: work/v31/kysucka_chata_interier_walk_les_luka_jablon_v31.blend SHA-256 274e1d8436b5c6a4ca9bbd904c0edd4c65f5404644646a30e2c76a4029cc9d11, 643715071 bytes, at project commit ff2fb46ae7c1d2bb2b563fdf7700251d05d8efa6
Result evidence: 01_report_04.md 367bba1b9c48329cebf19670c785be72368a08f1b595a9cc2a440b0e8421be89; the three review/04 pairs, apple_detail.png, V30 ecf2f9f4…, donor 2121f6f4…, the three V29 witnesses, and preferences a063c659… matched when the Orchestrator read the hashes on 2026-12-05
Accepted evidence: Michal visually confirmed this candidate on 2026-12-05 and asked for the final touch and 01_closure.md
Required preceding results: satisfied — three owned collections, zero libraries, three pairs, the apple detail, and the Material Preview route at 1.017× V30 p95 exist
Cooperator-owned decisions: satisfied — accept 274e1d84… and leave the photographic ground trial out of those bytes
Residual-risk disposition: satisfied — the flat central meadow, the thirty-tree near stand, the 0.48 apple scale, the clear window opening, and the 506 mm step stay named limits; the material trial remains a separate file; no architectural claim; Git stays Michal's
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
Run entry: 31 | kysucka-moderna-chata-mixed-forest-and-orchard-v31 | closed | depends on: kysucka-moderna-chata-exterior-meadow-transfer-v30 | handout: projects/kysucka_moderna_chata/00/31-mixed-forest-and-orchard-v31/00_handout.md | evidence: Michal visually accepted walk candidate 274e1d84… with a near mixed stand, 100 added meadow tufts, and one new spring apple; the photographic ground trial stayed out of the file
```
