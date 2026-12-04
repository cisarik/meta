# 01_closure — V30 · Prenos lúky a vegetácie z exteriéru do výhľadu

**CELOK UZAVRETÝ ORCHESTRÁTOROM**

**4. 12. 2026 · Orchestrátorka celku · `kysucka-moderna-chata-exterior-meadow-transfer-v30`**

Celok **V30** je uzavretý. Michal napísal PASS pre tento kandidát, požiadal o posledný dotyk a o túto uzávierku. Posledný dotyk je uzávierka sama. Súbor som neotvorila a neuložila, lebo PASS platí pre jeho terajšie bajty. Ďalší grant z tohto celku nevydávam. Git ostáva Michalovi.

## 1. Čo sa zmenilo oproti V29

Do kópie súrodenca s oblohou pribudla vlastnená vrstva `60_VIEW_V30_DONOR`. Nesie vybranú lúku, krátku trávu, okraj lesa a výrez terénu z donora V20. Vonkajší obdĺžnik je `X=[14,30, 340]`, `Y=[-210, 218]` m. Z 97 804 vybraných bodov sa 24 054 zhodovalo s riadkami V29 a z nových nosičov odišlo. Prenesených ostalo 73 750, na pôvodných miestach a ako natívne inštancie.

Terén V29 ostal viditeľný. `V30_TERRAIN_EXTENSION` má 184 281 trojuholníkov severnej zástery `+6,60` m. Starých 181 682 trojuholníkov je jej podmnožina. Šesť koreňov, ktoré predtým viseli, sedí na donorskej výške. Nameraný rozdiel zeme je 0,000 mm. Podlaha ostáva z 0,451 m, dátum pri chate z −0,055 m, rozdiel 506 mm. Vonkajšie knižnice Blenderu sú nula.

## 2. Čo je prijaté

| Súbor | Úloha | Bajtov | SHA-256 |
|---|---|---:|---|
| `work/v30/kysucka_chata_interier_walk_luka_v30.blend` | Prijatý kandidát | 635 947 362 | `ecf2f9f4a95fba73128d6d31c831a134a69164d445d62e7da81fd5093e6724ff` |
| `work/v29/kysucka_chata_interier_walk_krajina_v29_sky.blend` | Vstup celku, nezmenený | 541 498 653 | `d29306b1d7d5c32386b6eab08429699945896d6278921d7ccc4851c0a08ad99c` |
| `work/v20/kysucka_chata_exterier_pivnica_v20_chodnik.blend` | Donor, nezmenený | 446 322 779 | `2121f6f46185c9914dce6944c792f6d032c8fdc7a17eb2728debfdc869881366` |
| `work/v29/kysucka_chata_interier_walk_krajina_v29.blend` | Krajina bez opravy oblohy | 536 159 575 | `1e14ee1d25091973a7722519a9f3f56f80fb233075593f025f7b5f8d52406c7b` |
| `work/v29/product_804bbc24.blend` | Obnova importu V29 | 497 915 746 | `804bbc24da20e0360ffd4ad9a41a6a8153e8455261bcbb06a38ec686d19683f2` |

Chôdza ide z prijatého kandidáta. Má oba svetové výstupy, snímku 181, scénovú kameru `Záber 07 | Obývačka a krb`, osem markerov a uložený vstup. Oheň má 66 polygónov, svetlo ohňa energiu 110, visiaca lampa 70 a presah ohňa 22. Lampa aj presah majú vypnutú viditeľnosť pre kameru aj pre lesk. Deväť čistých tabúľ ostáva na `V29_CLEAR_OPENING`. `G01_lower_glass` a `G02_upper_glass` ostávajú skryté.

Preferencie ostali `a063c6594ae5e3f423ec6589951732bfb757ad97b7e41af174cbbc70cf2e7522`, 186 250 B. Projektový HEAD je `ff2fb46ae7c1d2bb2b563fdf7700251d05d8efa6`.

## 3. Zábery v stope

Páry Material Preview, 28 mm, sú v `work/v30/review/02/`. Vľavo je V29, vpravo V30. Hashe som znova odčítala 4. 12. 2026.

| Pár | Bajtov | SHA-256 |
|---|---:|---|
| `east_a_pair.png` | 1 261 973 | `268e3e5ce3a2f96798220092a3b1601422ca830699fc77ebf690f899e6494949` |
| `east_a2_pair.png` | 1 389 698 | `ff3e753c649a67757df085753f43d0d3661a2589464bc1e292cd776836f3c52e` |
| `gallery_pair.png` | 1 694 403 | `83076cddf3d9a54400892a7671f5cfba6df5bb5ee5b4eb58c9b17921ee171d6c` |

Z obývačky je pri dome čitateľná tráva a na svahu kríky a stromy. Kotúče a zrno cez tabuľu na pároch nie sú. Stred lúky je redší. Z galérie je porast menší. Rámy okien na oboch stranách páru sedia. Záber V30 nemá lištu viewportu, takže na hornom okraji A je kúsok visiaciej lampy.

Report `01_report_02.md` má 5 720 B a SHA-256 `dd2eb5190a046e2a297ec908e5303c5f5bacf82d7d5abf0ace8c6d07183f450e`.

## 4. Čo ostáva pomenované

**Ihličnaté stromy okolo chaty.** Michal ich chce veľa a detailne. Tento kandidát taký prstenec nemá. Je to residual pre ďalší celok, nie povolenie dopĺňať ich z tejto uzávierky.

Material Preview je približne dvakrát ťažší než V29. Vyšší p95 z V29 je 29,862 ms, písomný limit bol 59,724 ms. Oba behy V30 sú 61,93 ms a 61,38 ms. Zastavenie nad 1 s nenastalo. Technický prah grantu tým neprešiel. Michal kandidát aj tak prijíma. Redší stred lúky a menší porast z galérie ostávajú viditeľné. Schod 506 mm ostáva. Sklo okien je čistý otvor. Architektonické tvrdenie tu nie je.

Vstup celku ostáva V29 `d29306b1…`. Donor ostáva V20 `2121f6f4…`.

## 5. Ako má Master pokračovať

1. **Ďalší grant otvára `ecf2f9f4…`.** Vstup tohto celku je `d29306b1…`. Donor je `2121f6f4…`.
2. **Husté a detailné ihličnany okolo chaty sú pomenovaný residual.** Táto uzávierka ich nepridáva.
3. **Čas snímky, redší stred lúky, menší galerijný porast a schod 506 mm sú limity tohto uzavretia.** Nie sú povolenie na ďalší zásah z tejto uzávierky.
4. **Mapu behov tento celok nezapisuje.** Riadok nižšie je podklad. Git ostáva Michalovi.

## 6. Záznam uzavretia

```text
Declared closure signal: CELOK UZAVRETÝ ORCHESTRÁTOROM
Signal owner: orchestrator
Worker emission of closure signal: prohibited
Phase-qualified result: acceptance-PASS
Result artifact or commit: work/v30/kysucka_chata_interier_walk_luka_v30.blend SHA-256 ecf2f9f4a95fba73128d6d31c831a134a69164d445d62e7da81fd5093e6724ff, 635947362 bytes, at project commit ff2fb46ae7c1d2bb2b563fdf7700251d05d8efa6
Result evidence: 01_report_02.md dd2eb5190a046e2a297ec908e5303c5f5bacf82d7d5abf0ace8c6d07183f450e; the three review/02 pairs matched their reported hashes; sky sibling d29306b1…, donor 2121f6f4…, witnesses 1e14ee1d… and 804bbc24…, and preferences a063c659… were unchanged when the Orchestrator read the hashes on 2026-12-04
Accepted evidence: Michal wrote PASS for this candidate, asked for the final touch and 01_closure.md, and named many detailed conifers around the cottage as the residual
Required preceding results: satisfied — the donor layer, six restored roots, clean join, and three pairs exist; the Material Preview p95 gate stayed BLOCKED and is accepted with the candidate
Cooperator-owned decisions: satisfied — accept ecf2f9f4… now and keep the conifer request out of this whole
Residual-risk disposition: satisfied — dense detailed conifers around the cottage are the named next residual; the p95 overrun, the thinner central meadow, the smaller gallery stand, the clear window opening, and the 506 mm step stay named limits; no architectural claim; Git stays Michal's
Upgrade-ledger reconciliation: complete (AGENTS.md declares no AP upgrade ledger)
Active-context reconciliation: complete
Active mutation: none
Closure authority: present
Implementation completion: delivered-with-timing-BLOCKED
Audit completion: not-required
Publication: not-applicable
Public Git equality: not-applicable
Orchestrator acceptance: acceptance-PASS
Closure actor: ORCHESTRATOR
Logical-whole closure: closed-by-ORCHESTRATOR
```

### Podklad pre Master

```text
Run entry: 30 | kysucka-moderna-chata-exterior-meadow-transfer-v30 | closed | depends on: kysucka-moderna-chata-window-landscape-v29 | handout: projects/kysucka_moderna_chata/00/30-exterior-meadow-transfer-v30/00_handout.md | evidence: Michal accepted walk candidate ecf2f9f4… with donor lawn, meadow, and slope through the east panes; the 2× Material Preview p95 gate stayed over limit; many detailed conifers around the cottage are the named residual
```
