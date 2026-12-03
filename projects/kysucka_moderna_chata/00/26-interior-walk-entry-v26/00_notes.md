# Poznámky orchestrátorky — V26 · Štart chôdze pri hlavnom vstupe

Autor: ORCHESTRATOR tohto celku
Capability profile: Orchestrator
Orchestrator session scope: logical-whole
Development run identity: kysucka-moderna-chata-reference-visualization
Logical whole identity: kysucka-moderna-chata-interior-walk-entry-v26
Dátum otvorenia: 2026-12-02, Europe/Bratislava
Životný cyklus: prevádzkové poznámky tohto celku. Archiváciu, uchovanie a čistenie v Meta vlastní COOPERATOR.

## 2026-12-02 — Otvorenie a revalidácia handoutu

Prevzala som celok **V26**. Michal ho týmto odovzdaním vybral. Výber je daný. Plánovací grant `01/01` je vydaný. Realizačný grant vydám až po plánovacom reporte a po jeho prijatí.

Zmrazený handout je `/home/agile/meta/projects/kysucka_moderna_chata/00/26-interior-walk-entry-v26/00_handout.md`, 6 266 B, SHA-256 `b990197972fc304109760a47719837362aa829ee46b427e1fcf7266300420f82`. Je to bajtovo zhodná kópia prichystania `/home/agile/meta/projects/kysucka_moderna_chata/00_handout.md`. To prichystanie nechávam nedotknuté. Text handoutu som po otvorení nemenila.

Mapu behov som needitovala. Tento celok ju nevlastní. Súbor `00/00_RUN_MAP.md` stále končí položkou 07 so stavom provisional.

### Priamo overený stav

- **Projekt:** `/home/agile/Projects/kysucka_moderna_chata`, `main`, HEAD `3857e55f7b70fd4b6a0f40174457375f39e9eb57`, rodič `f600c7a8e69a23a029559872652302ac299c2aea`. Lokálny origin `/home/agile/backups/git/kysucka_moderna_chata.git` je na tom istom commite. Sledovaný strom je čistý. Priamo odčítaný verejný `cisarik/kysucka_moderna_chata` `main` je `8218cb3a27a247cc73de940462d21f3bebc27f8a`. Spoločný predok s HEAD je `e7a925b98a8a4ef6da16746746d4d96bca25a118`. Verejná rovnosť nie je podmienka výberu V26.
- **AP:** gitlink aj checkout `d7023cf037f6d17885c3ede5c04812c61640da50`. `./.ap/ap doctor` → `PASS`, variant `stable`. V `AGENTS.md` mimo riadeného bloku nie je deklarovaný AP upgrade ledger.
- **Meta:** HEAD, `origin/main` aj priamo odčítaný verejný `cisarik/meta` `main` sú `0be136a45e412fa731490051e7065bf48350bb24`. Uzávierka V25 je v tomto commite. Jediná sledovaná zmena pred zápisom tohto celku je necommitnuté prichystanie `00_handout.md`.
- **Blender:** povolené čítanie je `blender-local-v1` z `docs/OPERATIONS.md`. Binárka `/home/agile/Applications/Blender/blender` `5.3.0`, build `02f0899d78e3`. `blender-mcp-live-v1` som neaktivovala. Dostupné RAM bolo 19 377 724 KiB.
- **Živé procesy:** proces `blender` s oknom nebežal. MCP ani Playwright nedržali projektový `.blend`. K žiadnemu procesu som sa nepripojila a žiadny som neukončila. Neuložená práca v okne teda nebola prítomná.
- **Aktívny Worker a mutácia:** nie sú. Scéna sa pri čítaní neuložila.

Uzávierka V25 je na disku aj v Meta. Má 6 919 B a SHA-256 `084305f541e273c5910324028411e397096c0fc6e9fd976788e2fd7272328099`. Report studeného otvorenia `01_report_03.md` má 3 621 B a SHA-256 `148472f0963d63b5d7ce266482b7e24a0c910b882cbdf6c260a42703cd1e8fb0`. Dodanú kópiu som nepotrebovala ako náhradu.

### Identita scén

| Podklad | Bajtov | SHA-256 |
|---|---:|---|
| Chôdza V25 | 288 973 485 | `294f9c2e58617245bf1e982528f336537d69e8d2c4e4988c997f1592df60b85a` |
| Chôdza V23 | 288 938 920 | `1643f8afedb770a0309a88fbc4067a8f37b382382c1ff0c6560dd88e9ddd8696` |
| Záloha V23 | 288 938 920 | `1643f8afedb770a0309a88fbc4067a8f37b382382c1ff0c6560dd88e9ddd8696` |
| Kúpeľňa V22 | 437 505 909 | `c5f1768bd8226b98d83c5a7bc7da926e4b14c44793798bd7e6ba2d5ded8eed93` |
| Kanonický interiér | 437 469 874 | `975e278c3bbd3a6b9e9ffe3d18194b2539c9f10fd25d79e386dfd44270cb62e0` |
| Exteriér V20 | 446 322 779 | `2121f6f46185c9914dce6944c792f6d032c8fdc7a17eb2728debfdc869881366` |
| Preferencie | 186 250 | `a063c6594ae5e3f423ec6589951732bfb757ad97b7e41af174cbbc70cf2e7522` |

Hash V25 aj preferencií som odčítala pred čítaním scény aj po ňom. Oba ostali. Súbor `.blend1` nevznikol. `work/v26/` chýba. Adresár `work/v25/transfer/` je prázdny a nechávam ho.

### Čítanie scény

Izolovaný proces s `--background --factory-startup --disable-autoexec` otvoril len V25. Dočasný `BLENDER_USER_CONFIG` bol v `/tmp` a po čítaní je zmazaný. Prvý pokus spustil skript skôr, než sa súbor načítal, takže videl prázdnu štartovaciu scénu. Nič neuložil. Platné sú len údaje z druhého otvorenia, pri ktorom argument súboru predchádzal `--python`.

Súbor má 1 076 objektov, 20 kolekcií, nula externých knižníc a 26 kamier. Snímka je 181. Scénová kamera je `Záber 07 | Obývačka a krb` na `(14,05, 4,5, 1,5)`, ohnisko 14 mm, smer `(-0,680223, -0,729995, 0,066363)`. Osem markerov ostáva, vrátane snímky 181 na tú istú kameru. `V24_CAM_SHOWER_UPRIGHT` v súbore nie je.

Aktívny pracovný priestor je `V17 | 3D scéna`, obrazovka `Layout`. Jej jediný 3D pohľad je perspektíva, nie pohľad kamery. Oko je `(220,171768, -154,993942, 73,223824)` a pozerá sa z diaľky na dom. Izolovaná kópia preferencií má `use_load_ui` zapnuté, takže pri otvorení sa načíta tento priestor. Chôdza v tej kópii má gravitáciu zapnutú, výšku očí `1,6` m, rýchlosť `2,5` a násobok `5,0`. Originál preferencií som neotvorila ako dokument a nezmenila som ho.

Krídlo `D01_leaf` je vonku: x `7,25–8,50`, y `-0,105 až -0,015`, z `0,45–2,75`. Predná stena má otvor medzi x `7,25` a `8,50` a hrúbku y `0,0–0,30`. Vnútro je na kladnom Y. Podlahy `V10_FLOOR_oak` a `V10_FLOOR_oak_V19_STUDY` ležia na z `0,451`. V objeme prvého kroku x `7,35–8,40`, y `0,32–1,80`, z `0,40–2,40` nie je obálka steny, zárubne, krídla ani nábytku. Obálky strechy, podhľadu a terénu sú veľké a nie sú priesečníkom plochy v prahu. Najnižší z podhľadu je `2,27` na mriežke, ktorá zahŕňa aj odkvap. Depsgraph som nevyhodnocovala.

Päť objektových slotov kúpeľne sedí s uzávierkou V25. Obe vnútorné schodiská sú prítomné cez `V19_STAIR_TREAD_01`, `V19_STAIR_TREAD_13` a `V10_STAIR_treads`. Modifikátory v náhľade: 424 bevelov, z toho 392 s vypnutým náhľadom; 167 weighted normals, z toho 135 s vypnutým náhľadom; 403 Geometry Nodes, všetky s náhľadom zapnutým.

### Handout Revalidation Record

```text
Handout revalidation: projects/kysucka_moderna_chata/00/26-interior-walk-entry-v26/00_handout.md
Received handout status: provisional
Revalidated against: local project commit 3857e55f7b70fd4b6a0f40174457375f39e9eb57, parent f600c7a8e69a23a029559872652302ac299c2aea, local origin /home/agile/backups/git/kysucka_moderna_chata.git at the same commit; directly observed GitHub main cisarik/kysucka_moderna_chata 8218cb3a27a247cc73de940462d21f3bebc27f8a with merge-base e7a925b98a8a4ef6da16746746d4d96bca25a118; AP pin d7023cf037f6d17885c3ede5c04812c61640da50 (ap doctor PASS, variant stable); Meta commit 0be136a45e412fa731490051e7065bf48350bb24 equal to origin/main and to directly observed GitHub main cisarik/meta; V25 blend 288973485 bytes 294f9c2e58617245bf1e982528f336537d69e8d2c4e4988c997f1592df60b85a before and after the read; V23 and its backup each 288938920 bytes 1643f8afedb770a0309a88fbc4067a8f37b382382c1ff0c6560dd88e9ddd8696; V22 c5f1768bd8226b98d83c5a7bc7da926e4b14c44793798bd7e6ba2d5ded8eed93 (437505909 bytes); canonical interior 975e278c3bbd3a6b9e9ffe3d18194b2539c9f10fd25d79e386dfd44270cb62e0 (437469874 bytes); exterior 2121f6f46185c9914dce6944c792f6d032c8fdc7a17eb2728debfdc869881366 (446322779 bytes); V25 closure 6919 bytes 084305f541e273c5910324028411e397096c0fc6e9fd976788e2fd7272328099; 01_report_03.md 3621 bytes 148472f0963d63b5d7ce266482b7e24a0c910b882cbdf6c260a42703cd1e8fb0; userpref 186250 bytes a063c6594ae5e3f423ec6589951732bfb757ad97b7e41af174cbbc70cf2e7522 unchanged; Blender 5.3.0 build 02f0899d78e3; isolated read of the same V25 bytes
Usable facts: every hash and size named by the handout matches the files on disk; the V25 closure and its cold-open report are present and match the recorded hashes, so the supplied chat copy was not needed as a substitute; the read-only open confirms 1076 objects, 20 collections, zero libraries, scene camera and frame-181 marker Záber 07 | Obývačka a krb, eight markers, five bathroom object slots, and both interior stair witnesses; the active workspace is V17 | 3D scéna on screen Layout, whose single 3D view is a distant perspective at eye (220.171768, -154.993942, 73.223824), not the living-room camera; use_load_ui is true; walk gravity is on and view_height is 1.6 m; D01_leaf lies outside the front wall and the interior step volume x 7.35–8.40, y 0.32–1.80, z 0.40–2.40 contains no wall, jamb, leaf, or furniture bounds; the oak floor plane is z 0.451; no Blender GUI was running and no MCP process held a project blend; work/v26 is absent; preferences and V25 bytes were unchanged by the read; public product main remains 8218cb3a27a247cc73de940462d21f3bebc27f8a while local scene authority is 3857e55f7b70fd4b6a0f40174457375f39e9eb57; AP pin and doctor result match
Stale facts and corrections: none
Not revalidated: face intersection of the roof, soffit, and terrain inside the doorway, because the read used bounding boxes and did not evaluate the depsgraph; the GUI walk itself, because no Blender window was opened; unsaved GUI memory, because no blender GUI process was running; preference fields other than use_load_ui, view_height, walk_speed, walk_speed_factor, and use_gravity, because the original preference file was not opened and only those fields were printed from an isolated copy; 00_RUN_MAP.md currency beyond its last entry 07 provisional, because this logical-whole session does not own the run map; the future Planner client's write capability, because that session does not exist yet and the prompt assigns report persistence to the Orchestrator
Handout disposition: adopted
```

## 2026-12-02 — Vydanie plánovacieho promptu `01_planning_00.md` (01/01)

Úplný prompt je `01_planning_00.md`, SHA-256 `c6c5c15eab2622692deed1077d38a9cfa32bd0a08a6d773fe342648db461a078`, 195 riadkov, 18 212 B. Súradnice sú `01/01`, profil Planner, `fresh-worker-session`, `Native planning mode: required`. Odporúčanie je Medium a približne 250k tokenov. Model volí Michal. Report `01_report_00.md` uložím ja po doručení textu zo session, lebo Plan Mode v tomto projekte súbor reportu nezapisuje. Plánovacia autorita končí terminálnym reportom. Realizačný grant tento zápis nevydáva.

Projektový working tree ostáva čistý. V25 aj preferencie ostávajú na hashoch z tabuľky. Živé GUI Blenderu som nepripojila. `work/v26/` som nezakladala.

## 2026-12-02 — Príjem `01_report_00.md` (01/01) a obal `01/02`

Súbor `01_report_00.md` má 5 387 B, SHA-256 `b40ef68fc284317b0a0255ceececc8d788aca44c5c925826d7901b43e8d7dfb1`. Prvý riadok je `## V26 entry-hall walk start`. Chýba `### Report for ORCHESTRATOR_CHAT`, súradnice aj pole `Status`. Súbor neprepisujem. Výmena `01/01` je spotrebovaná. Plán zatiaľ neprijímam ako terminálny report a realizačný grant nevydávam.

Text nesie oko `(7,875, 0,450, 2,051)`, smer `(0, 1, 0)`, perspektívu s pivotom `(7,875, 1,450, 2,051)` a vzdialenosťou `1`, nula nových kamier a jediný produkt `work/v26/kysucka_chata_interier_walk_vstup_v26.blend`. Aritmetika sedí s nameraným otvorom `7,25–8,50`, stenou do y `0,30` a podlahou z `0,451` plus výškou očí `1,6`. Vzorec oka `view_location − view_distance × forward` som porovnala so zdrojom Blendera 5.3 pre `RegionView3D`. Súbor scény som tým znova neotvárala.

Pred obalom som znova odčítala V25 `294f9c2e…`, 288 973 485 B, a preferencie `a063c659…`, 186 250 B. `work/v26/` chýba. Projektový HEAD je `3857e55f7b70fd4b6a0f40174457375f39e9eb57`, sledovaný strom je čistý.

Dokončovací prompt je `01_completion_01.md`, SHA-256 `fa56c50fb5302f52de597a6f8e7b7a0a0b3c9bfd4e3e2e394df136144fbda722`, 114 riadkov, 7 738 B. Súradnice `01/02`, tá istá session, Plan Mode vypnutý. Report `01_report_01.md` uložím z textu session. Plánovací cyklus sa nemení. Realizačný grant tento obal nevydáva.

## 2026-12-02 — Príjem `01_report_01.md` a grant vstupu `01/03`

Súbor `01_report_01.md` má 3 389 B, 41 riadkov, SHA-256 `3506bf0dec4d2e0ef65fca0a59c0b7f95288726393ceca286741a9f6082470dc`. Prvý riadok je `### Report for ORCHESTRATOR_CHAT`. Súradnice sú `01/02`, `Status: PASS`, `Frozen plan status: not-stated`, `Phase-qualified result: not-applicable`. Zmrazený plán ostáva `b40ef68f…`, 5 387 B. Súbor neprepisujem.

Obal prijímam. Plán `01_report_00.md` prijímam ako realizačný predpis. Kontroly v obale sedia s mojím čítaním: V25 `294f9c2e…`, V23 aj záloha `1643f8af…`, V22 `c5f1768b…`, kanonický interiér `975e278c…`, exteriér `2121f6f4…` a preferencie `a063c659…`. `work/v26/` chýba. Projektový HEAD je `3857e55f7b70fd4b6a0f40174457375f39e9eb57`, sledovaný strom je čistý. Pri vydaní grantu beží nula procesov `blender` a šesť `mcp-for-blender`. Žiadny nedrží projektový `.blend`. Nepripojila som ich.

Kritiku riešim takto: zákaz realizácie platil pre plánovaciu výmenu. Tá skončila. Cieľ po pláne ostáva tá istá session. Nový grant jej dáva realizačnú autoritu a Plan Mode je vypnutý.

Tento grant končí pri uloženej odvodenine a jej studenom otvorení. Chôdzu urobí Michal až na hotovom súbore a súbor neuloží. Uzávierku napíšem po tej chôdzi.

Prompt je `01_implementation_02.md`, SHA-256 `14b730d3d859aaeff7e83e19d32f510b5574170636e42a3ce6c26fee06324411`, 134 riadkov, 12 704 B. Súradnice `01/03`, tá istá session, Plan Mode vypnutý. Report zapíše Worker do `01_report_02.md`. Git ostáva Michalovi.

## 2026-12-02 — Príjem `01_report_02.md` a uzávierka

Report `01_report_02.md` má 4 345 B, SHA-256 `0b977e807d778dd8c3b1d2fc13830b77dd264ea5266e4f2aaa7b52f9cf4bebf9`. Prvý riadok je `### Report for ORCHESTRATOR_CHAT`. Súradnice sú `01/03`, `Status: PASS`, `Phase-qualified result: implementation-PASS`. Súbor neprepisujem.

Priamo som overila `work/v26/kysucka_chata_interier_walk_vstup_v26.blend`, 288 965 470 B, SHA-256 `763262802920de658f7a4bc790d1cb0d3dc709a5c1eed1a0fab8e67e3e53f486`. Izolované studené otvorenie ukázalo priestor `V17 | 3D scéna`, oko `(7,875, 0,450000048, 2,051000118)`, smer `+Y`, kameru `Záber 07 | Obývačka a krb`, snímku 181, osem markerov, 1 076 objektov, 20 kolekcií, 26 kamier a päť slotov kúpeľne. Po čítaní má súbor ten istý hash. V25 ostala `294f9c2e…`. Preferencie ostali `a063c659…`. `.blend1` ani `/tmp/v26_entry` nie sú. Projektový HEAD je `3857e55f7b70fd4b6a0f40174457375f39e9eb57`, sledovaný strom je čistý. GUI Blenderu som nepripojila.

Michal napísal „Ano vsetko OK teraz dokoncit prosim vsetko co treba a pojdeme na 01_closure.md“. Beriem to ako prijatie chôdze a ako žiadosť o uzávierku.

Prijímam `implementation-PASS`. Uzávierka je `01_closure.md`, 6 339 B, 69 riadkov, SHA-256 `d8bc3c56d9de27e0df5b5e193352ec3fcef14f68a55e3adf1daf049b6694d0d6`. Signál `CELOK UZAVRETÝ ORCHESTRÁTOROM` patrí celku V26. Tieto poznámky sa uzávierkou zmrazujú. Git ostáva Michalovi.
