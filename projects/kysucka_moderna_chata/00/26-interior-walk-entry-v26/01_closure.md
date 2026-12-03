# 01_closure — V26 · Štart chôdze pri hlavnom vstupe

**CELOK UZAVRETÝ ORCHESTRÁTOROM**

**2. 12. 2026 · Orchestrátorka celku · `kysucka-moderna-chata-interior-walk-entry-v26`**

Celok **V26** je uzavretý. Michal napísal „Ano vsetko OK teraz dokoncit prosim vsetko co treba a pojdeme na 01_closure.md“. Prijatý produkt je odvodenina, ktorá sa otvára tesne za prahom hlavného vstupu. Git ostáva Michalovi.

## 1. Čo je prijaté

| Súbor | Úloha | Bajtov | SHA-256 |
|---|---|---:|---|
| `work/v26/kysucka_chata_interier_walk_vstup_v26.blend` | Prijatá odvodenina na chôdzu | 288 965 470 | `763262802920de658f7a4bc790d1cb0d3dc709a5c1eed1a0fab8e67e3e53f486` |
| `work/v25/kysucka_chata_interier_walk_kupelna_v25.blend` | Priama obnova, bez zápisu | 288 973 485 | `294f9c2e58617245bf1e982528f336537d69e8d2c4e4988c997f1592df60b85a` |

Štart pri otvorení je pracovný priestor `V17 | 3D scéna`, obrazovka `Layout`, jeden 3D pohľad. Perspektíva má oko `(7,875, 0,450, 2,051)` m a smer `+Y` do chodby. Výška je podlaha `V10_FLOOR_oak` na z `0,451` plus `1,6` m z preferencií chôdze. Nová kamera nevznikla. Scénová kamera aj marker snímky 181 ostali `Záber 07 | Obývačka a krb`. Osem markerov ostalo. Scéna sa pri kontrolnom otvorení neuložila.

Technický `implementation-PASS` je `01_report_02.md`, 4 345 B, SHA-256 `0b977e807d778dd8c3b1d2fc13830b77dd264ea5266e4f2aaa7b52f9cf4bebf9`. Zmrazený plán je `01_report_00.md`, 5 387 B, SHA-256 `b40ef68fc284317b0a0255ceececc8d788aca44c5c925826d7901b43e8d7dfb1`. Obal je `01_report_01.md`, 3 389 B, SHA-256 `3506bf0dec4d2e0ef65fca0a59c0b7f95288726393ceca286741a9f6082470dc`.

Moje studené otvorenie 2. 12. 2026 v izolovanom Blenderi 5.3.0, build `02f0899d78e3`, potvrdilo 1 076 objektov, 20 kolekcií, nula externých knižníc a 26 kamier. Päť slotov kúpeľne sedí, vrátane podkladových materiálov mriežky. Prítomné sú `V19_STAIR_TREAD_01`, `V19_STAIR_TREAD_13` a `V10_STAIR_treads`. Náhľad modifikátorov ostal 424 bevelov / 392 vypnutých, 167 weighted normals / 135 vypnutých a 403 Geometry Nodes, všetky zapnuté. `V24_CAM_SHOWER_UPRIGHT` v súbore nie je. Po tomto čítaní má V26 ten istý hash. V25 ostala `294f9c2e…`. Preferencie ostali `a063c6594ae5e3f423ec6589951732bfb757ad97b7e41af174cbbc70cf2e7522`, 186 250 B.

## 2. Čo Michal prijal

Vetou „Ano vsetko OK“ prijal štart za prahom, prvý krok dovnútra a krátky prechod do obývačky a kúpeľne. Jednotlivé vety nerozpisoval. Tou istou správou požiadal o uzávierku. Hash na disku sa po jeho správe zhoduje s uloženým štartom, takže súbor po chôdzi neuložil.

Slabý kontrast odtoku a zakrytá fyzická hrana skla ostávajú medze prijatia z V24. Písomná dispozícia celku V22 ostáva jeho orchestrátorke.

## 3. Čo tento celok nespravil

Nepribudla kamera, úprava schodov, ďalšia izba ani zásah do exteriéru. Geometria, materiály, svetlá a renderovacia kamera sa nemenili. Preferencie a Git ostali Michalovi. Prázdny adresár `work/v25/transfer/` ostal. Architektonické či stavebné tvrdenie tento celok nevydáva. Projektový HEAD je `3857e55f7b70fd4b6a0f40174457375f39e9eb57`, sledovaný strom je čistý. Meta HEAD v čase uzávierky je `0be136a45e412fa731490051e7065bf48350bb24`. Táto uzávierka v ňom ešte nie je.

## 4. Ako má Master korigovať ďalší vývoj

1. **Ďalší interiérový grant otvára `76326280…`, nie V25 a nie V23.** V25 `294f9c2e…` je priama obnova tohto štartu.
2. **Uložený 3D pohľad je vstup.** Scénová kamera ostáva `Záber 07 | Obývačka a krb`. Nová kamera, úprava schodov, ďalšie izby a exteriér sú iné celky.
3. **Súbor po chôdzi neukladať, ak má ostať tento štart.** Preferencie a Git ostávajú Michalovi.
4. **Mapu behov tento celok nezapisuje.** Riadok nižšie je podklad pre Master.

## 5. Záznam uzavretia

```text
Declared closure signal: CELOK UZAVRETÝ ORCHESTRÁTOROM
Signal owner: orchestrator
Worker emission of closure signal: prohibited
Phase-qualified result: acceptance-PASS
Result artifact or commit: work/v26/kysucka_chata_interier_walk_vstup_v26.blend SHA-256 763262802920de658f7a4bc790d1cb0d3dc709a5c1eed1a0fab8e67e3e53f486, 288965470 bytes, at project commit 3857e55f7b70fd4b6a0f40174457375f39e9eb57
Result evidence: 01_report_02.md 0b977e807d778dd8c3b1d2fc13830b77dd264ea5266e4f2aaa7b52f9cf4bebf9; Orchestrator cold open on 2026-12-02 matched the entry eye, forward +Y, workspace V17 | 3D scéna, camera Záber 07 | Obývačka a krb, eight markers, 1076/20/0/26, five bathroom slots, both stairs, and the modifier viewport baseline; V25 and preference hashes were unchanged and the V26 hash matched before and after that read
Accepted evidence: Michal replied Ano vsetko OK teraz dokoncit prosim vsetko co treba a pojdeme na 01_closure.md; the entry start, first inward step, and short walk to the living room and bathroom are accepted together, and the on-disk hash shows he did not save after the walk
Required preceding results: satisfied — implementation-PASS
Cooperator-owned decisions: satisfied — Michal accepted the entry walk and asked for closure
Residual-risk disposition: satisfied — recovery remains V25 294f9c2e…; the weak drain contrast and buried glass edge stay the accepted V24 limits; the V22 written disposition was not edited; no architectural or site claim; preferences and Git stay Michal's; no named return camera was added, so the saved opening view is the return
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
Run entry: 26 | kysucka-moderna-chata-interior-walk-entry-v26 | closed | depends on: kysucka-moderna-chata-bathroom-walk-transfer-v25 | handout: projects/kysucka_moderna_chata/00/26-interior-walk-entry-v26/00_handout.md | evidence: Michal accepted the entry walk with Ano vsetko OK; final blend 76326280… opens just inside the main door; V25 294f9c2e… remains the recovery file
```
