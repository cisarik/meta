# Poznámky orchestrátorky — V31 · Zmiešaný les, hustejšia tráva a jabloň pri chate

Autor: ORCHESTRATOR tohto celku
Capability profile: Orchestrator
Orchestrator session scope: logical-whole
Development run identity: kysucka-moderna-chata-reference-visualization
Logical whole identity: kysucka-moderna-chata-mixed-forest-and-orchard-v31
Dátum otvorenia: 2026-12-04, Europe/Bratislava
Životný cyklus: prevádzkové poznámky tohto celku. Archiváciu, uchovanie a čistenie v Meta vlastní COOPERATOR.

## 2026-12-04 — Otvorenie a revalidácia handoutu

Prevzala som celok **V31**. Michal ho odovzdal handoutom v tomto chate a balíkom `work/v31/handoff/`. Výber je daný. Plánovací grant `01/01` vydám až po tomto zázname. Realizačný grant vydám až po plánovacom reporte a po jeho prijatí.

Prijatý text na disku je `work/v31/handoff/00_handout.md`, 7 812 B, 50 riadkov, SHA-256 `e6fea06aad4c0aed84b6c3a1e581940ae3a2f103d785ce0d20f0f2baeacdaf4f`. `SHA256SUMS` v tom istom balíku sedí pre handout, `README.md` aj tri referencie. Text súboru sedí s textom v tomto chate. Súbor som nemenila. Deklarovaná kópia v Meta, `00_handout.md` v tomto adresári, pri otvorení nebola. Ručné vloženie a Git archiváciu nechávam Michalovi. `README.md` odkazuje na `work/v31/handoff/00_handout.md`.

Mapu behov som needitovala. `00/00_RUN_MAP.md` v commite Meta stále končí položkou 07 so stavom provisional. Riadok 31 z handoutu je podklad pre Master. Do mapy ho nezapisujem.

### Priamo overený stav

- **Projekt:** `/home/agile/Projects/kysucka_moderna_chata`, `main`, HEAD `ff2fb46ae7c1d2bb2b563fdf7700251d05d8efa6`, rodič `c5cf7f609a6ad183b55c71dd4101529b01c6321c`. To je HEAD, ktorý uzávierka V30 uvádza. Lokálny origin `/home/agile/backups/git/kysucka_moderna_chata.git` aj jeho `refs/heads/main` sú na tom istom commite. Sledovaný strom je čistý. Priamo odčítaný verejný `cisarik/kysucka_moderna_chata` `main` je `8218cb3a27a247cc73de940462d21f3bebc27f8a`. Spoločný predok s HEAD je `e7a925b98a8a4ef6da16746746d4d96bca25a118`. Verejná rovnosť nie je podmienka tohto celku. Fetch, merge ani push som nerobila.
- **AP:** checkout je detached HEAD na `d7023cf037f6d17885c3ede5c04812c61640da50`. `./.ap/ap doctor` → `PASS`, variant `stable`. V `AGENTS.md` som nenašla deklarovaný AP upgrade ledger.
- **Meta:** HEAD aj priamo odčítaný verejný `cisarik/meta` `main` sú `af494f24d916f3e23682ddc90f93184548db5f19`. Uzávierka V30 je v tomto commite. Tento adresár V31 v ňom ešte nie je. Po zápise poznámok a promptu je v pracovnom strome nesledovaný. Nekomitujem.
- **Blender:** povolené čítanie pre plán je `blender-local-v1` z `docs/OPERATIONS.md`. Binárka `/home/agile/Applications/Blender/blender` `5.3.0`, build `02f0899d78e3`. `blender-mcp-live-v1` som neaktivovala. Oba zdrojové `.blend` súbory som neotvorila a neuložila.
- **Živé MCP:** Michal napísal, že Blender MCP je k dispozícii. Doplnok odpovedal. Blender je `5.3.0`, protokol doplnku 16, server očakáva 18, telemetria je vypnutá. Knižnice aj generátory sú vypnuté. Aktualizáciu doplnku som nespustila. `get_scene_info` vrátil neuloženú scénu `Scene`: jedna kamera, jedno svetlo, jedna sieť, aktívny objekt `Cube`, Eevee, snímky 1–250, 1920×1080, jednotková mierka 1. Proces `blender` pid 17701, príkaz `/home/agile/Applications/Blender/blender`, cwd `/home/agile/Applications/Blender`, RSS približne 900 MiB. V príkazovom riadku, popisovačoch ani v mapách nebol projektový `.blend`. `recent-files.txt` má na prvom mieste kandidáta V30. Otvorený súbor to nie je. K oknu som sa nepripojila zápisom, súbor V30 som doň neotvorila a nič som neuložila. Bežali aj dva páry `mcp-for-blender` a Playwright. V ich príkazových riadkoch, popisovačoch ani mapách projektový `.blend` nebol. Žiadny proces som neukončila. Po štarte okna bolo voľných 20 296 496 KiB.
- **Aktívny Worker a mutácia scény:** nie sú. Produkt `work/v31/kysucka_chata_interier_walk_les_luka_jablon_v31.blend` chýba. Súbor `.blend1` vedľa blendov v `work/v30/` a `work/v20/` nebol.

Uzávierku V30 som čítala priamo z disku. `01_closure.md` má 7 447 B, 88 riadkov a SHA-256 `90574145fe1e95fa1467170461acd2cff33f0f30357910f287a0e1288376c350`. Report `01_report_02.md` má 5 720 B a SHA-256 `dd2eb5190a046e2a297ec908e5303c5f5bacf82d7d5abf0ace8c6d07183f450e`. Hash reportu sedí s handoutom. Tri páry v `work/v30/review/02/` majú bajty aj SHA-256 z uzávierky. Každý má 2108×689. Pozrela som ich. Vľavo je plochá zeleň V29 a na hornom okraji lišta Blenderu. Vpravo je V30: pri dome sú čitateľné steblá a pás vyšších trsov, stred lúky je široká rovnejšia zeleň a na svahu je riedka línia malých stromov a krov. Hustý ihličnatý les ani jabloň v záhrade na týchto troch pároch nie sú. Z galérie je porast na svahu menší. Rámy okien na oboch stranách páru sedia. Na hornom okraji east A vpravo je kúsok stropu a visiacej lampy.

Tri referencie v `work/v31/handoff/references/` majú rovnaké bajty ako sada `00/18-split-and-forest-realism-v18/renders/2026-11-24_150201_727305_doladenie-exterieru/`. `kopce-a-lesy.png` ukazuje hustý porast na hrebeňoch a otvorenú lúku pri chate. `luka-od-chodnika.png` je charakter lúky. `priecelie-a-terasa.png` je vonkajší záber chaty, plota a jedného malého stromu vľavo. Sú to obrazy staršieho exteriéru, nie súpis objektov vo V30 ani vo V20.

### Identita scén

| Podklad | Bajtov | SHA-256 |
|---|---:|---|
| Kandidát V30, priama obnova | 635 947 362 | `ecf2f9f4a95fba73128d6d31c831a134a69164d445d62e7da81fd5093e6724ff` |
| Donor V20 | 446 322 779 | `2121f6f46185c9914dce6944c792f6d032c8fdc7a17eb2728debfdc869881366` |
| Súrodenec V29 s oblohou, len svedok | 541 498 653 | `d29306b1d7d5c32386b6eab08429699945896d6278921d7ccc4851c0a08ad99c` |
| Krajina V29 bez opravy oblohy, len svedok | 536 159 575 | `1e14ee1d25091973a7722519a9f3f56f80fb233075593f025f7b5f8d52406c7b` |
| Obnova importu V29, len svedok | 497 915 746 | `804bbc24da20e0360ffd4ad9a41a6a8153e8455261bcbb06a38ec686d19683f2` |
| Preferencie | 186 250 | `a063c6594ae5e3f423ec6589951732bfb757ad97b7e41af174cbbc70cf2e7522` |
| `east_a_pair.png` | 1 261 973 | `268e3e5ce3a2f96798220092a3b1601422ca830699fc77ebf690f899e6494949` |
| `east_a2_pair.png` | 1 389 698 | `ff3e753c649a67757df085753f43d0d3661a2589464bc1e292cd776836f3c52e` |
| `gallery_pair.png` | 1 694 403 | `83076cddf3d9a54400892a7671f5cfba6df5bb5ee5b4eb58c9b17921ee171d6c` |

Hash kandidáta, donora, svedkov, párov aj preferencií som odčítala bez otvorenia Blenderom. Vnútorný graf objektov ostáva na Plannera. `assets/ASSET_MANIFEST.md` eviduje `V04_MASTER_ORCHARD` s výškou približne 4,15 m a text, že 8K mapy jablone boli zmenšené na 2K. To je manifest, nie odpočet z otvoreného blendu.

### Handout Revalidation Record

```text
Handout revalidation: projects/kysucka_moderna_chata/00/31-mixed-forest-and-orchard-v31/00_handout.md
Received handout status: provisional
Revalidated against: local project commit ff2fb46ae7c1d2bb2b563fdf7700251d05d8efa6, parent c5cf7f609a6ad183b55c71dd4101529b01c6321c, local origin /home/agile/backups/git/kysucka_moderna_chata.git and its refs/heads/main at the same commit; directly observed GitHub main cisarik/kysucka_moderna_chata 8218cb3a27a247cc73de940462d21f3bebc27f8a with merge-base e7a925b98a8a4ef6da16746746d4d96bca25a118; AP pin d7023cf037f6d17885c3ede5c04812c61640da50 (ap doctor PASS, variant stable, detached HEAD, no upgrade ledger declared in AGENTS.md); Meta commit af494f24d916f3e23682ddc90f93184548db5f19 equal to directly observed GitHub main cisarik/meta; V30 candidate 635947362 bytes ecf2f9f4a95fba73128d6d31c831a134a69164d445d62e7da81fd5093e6724ff; V20 donor 446322779 bytes 2121f6f46185c9914dce6944c792f6d032c8fdc7a17eb2728debfdc869881366; V30 closure 7447 bytes 90574145fe1e95fa1467170461acd2cff33f0f30357910f287a0e1288376c350; 01_report_02.md 5720 bytes dd2eb5190a046e2a297ec908e5303c5f5bacf82d7d5abf0ace8c6d07183f450e; east_a_pair.png 268e3e5ce3a2f96798220092a3b1601422ca830699fc77ebf690f899e6494949; east_a2_pair.png ff3e753c649a67757df085753f43d0d3661a2589464bc1e292cd776836f3c52e; gallery_pair.png 83076cddf3d9a54400892a7671f5cfba6df5bb5ee5b4eb58c9b17921ee171d6c; packet handout work/v31/handoff/00_handout.md 7812 bytes e6fea06aad4c0aed84b6c3a1e581940ae3a2f103d785ce0d20f0f2baeacdaf4f matching SHA256SUMS and the session text; three packet references byte-identical to 00/18-split-and-forest-realism-v18/renders/2026-11-24_150201_727305_doladenie-exterieru/; userpref 186250 bytes a063c6594ae5e3f423ec6589951732bfb757ad97b7e41af174cbbc70cf2e7522; Blender 5.3.0 build 02f0899d78e3; live MCP scene was an unsaved default Cube, not the V30 candidate
Usable facts: both source hashes and sizes match the handout; the V30 report hash and the three pair hashes match the closure; the three pairs show a readable near lawn and a thin slope stand on the V30 side, with a broad even meadow center and no dense conifer wood and no readable garden apple; the project HEAD is still the V30 closure HEAD; AP pin and doctor result match; preferences match the V30 closure value; the reserved product blend is absent; no .blend1 was beside the v30 or v20 blends; the connected Blender window held an unsaved default scene and no project blend path; the packet references match the named V18 stills and are character images, not current datablocks
Stale facts and corrections: none
Not revalidated: the object graph inside either blend, because this revalidation hashed the files and did not open them; presence of ABIES_LOD0/LOD1, V17 PREVIEW groups, beech, birch, V04_ORCHARD and V04_MASTER_ORCHARD inside those files; the 2K apple-map claim inside the blend bytes; Walk Navigation; unsaved memory beyond the MCP summary of the default Cube; 00_RUN_MAP.md currency beyond entry 07 provisional
Handout disposition: adopted
```

## 2026-12-04 — Vydanie plánovacieho promptu `01_planning_00.md` (01/01)

Úplný prompt je `01_planning_00.md`, SHA-256 `3d34884a5381b3e2bc473a647cb753bd4dee9abee49b0c44bfa348928eebefc4`, 226 riadkov, 28 221 B. Súradnice sú `01/01`, profil Planner, `fresh-worker-session`, `Native planning mode: required`. Odporúčanie je High a približne 250k tokenov. Príčina je známa: tri páry V30 majú riedky stred lúky a tenkú líniu na svahu, a zlá vetva detailu alebo plošné zahustenie by ten výsledok buď zopakovalo, alebo chôdzu zaťažilo. Model volí Michal. Doručenie tohto prvého promptu je ručné. Report `01_report_00.md` uložím ja po doručení textu zo session, lebo Plan Mode v tomto projekte súbor reportu nezapisuje. Plánovacia autorita končí terminálnym reportom. Realizačný grant tento zápis nevydáva.

Projektový working tree ostáva bez sledovaných zmien. Kandidát V30, donor V20 aj preferencie ostávajú na hashoch z tabuľky. Živé okno Blenderu som nepoužila na otvorenie kandidáta. Produkt `work/v31/kysucka_chata_interier_walk_les_luka_jablon_v31.blend` tento grant nevytvára. Balík `work/v31/handoff/` ostáva Michalov.

Tri osi tejto výmeny sú v prompte: repository mutation je `none`; host/remote mutation sú izolované procesy Blenderu na kandidátovi V30 a na donorovi V20 a dočasné súbory v `/tmp/v31-plan-01`, pričom `measurements.json` ostane; trace persistence je `none`. Les, lúka aj jabloň čakajú na prijatý plán a na nový grant s vypnutým Plan Mode.

Git ostáva Michalovi. Dispatch neotváram. Projekt drží ručné doručenie. Doplnok MCP neaktualizujem.

## 2026-12-04 — Prijatie plánu a grant `01/02`

Michal vložil špecifikáciu „V31 mixed forest, meadow and orchard“. Štandardná hlavička reportu v tom texte nie je. Súradnice ani `Status` v ňom nie sú. Uložila som vložený text ako `01_plan_delivery.md`, 6 918 B, 40 riadkov, SHA-256 `ff0058063d16338172c45ec9ab0b886a03aa7ae92f201d94575f67989411ae13`. Text som nemenila. Súbor `01_report_00.md` z neho neskladám.

Potvrdenka `/tmp/v31-plan-01/measurements.json` má 1 576 914 B a SHA-256 `59b93ee7f3a70399d794bdf2b3fb73e223f130add1cfdad5bf275484c0db5c53`. Sú v nej súradnice `01/01`, `status: PASS` a tri prázdne mená kolekcií. Tridsať stromov, sto nových trsov a štyri objekty jabloní sedia s vloženým textom. Najväčší posun päty v potvrdenke je 95,6 mm. Najväčšie zaborenie vzorky je 172,4 mm na `V31_FOREST_S07`. Grant preto drží zapísané súradnice a nepovyšuje 96 mm na nový strop.

Plán prijímam. Počiatočný plánovací cyklus je spotrebovaný. V kolekcii jablone sú obnovený jarný strom z V20 aj jeden nový. Chodný súbor ostáva vegetačný. Skúška fotografickej kresby, ak ju zábery ukážu ako potrebnú, ide do samostatného súboru v `work/v31/review/01/`. Pred zápisom grantu som znova odčítala kandidáta `ecf2f9f4…`, donor `2121f6f4…` a preferencie `a063c659…`. Produkt stále chýba. Okno Blenderu pid 17701 nemá v popisovačoch ani v mapách projektový `.blend`. Voľná pamäť bola 20 102 104 KiB. Sledovaný strom je čistý.

Grant je `01_implementation_01.md`, SHA-256 `28cf4c36ba43a4afd4acafac42caa58340052f0840b1c9b2e6d4d819c4c3169f`, 168 riadkov, 19 236 B. Súradnice `01/02`, tá istá session, `Native planning mode: not-used`. Predchádzajúca plánovacia autorita skončila. Report `01_report_01.md` uložím z textu tej istej session. Chôdzu Michala tento grant nerobí. Git ostáva Michalovi.

## 2026-12-04 — Príjem `01_report_01.md` (01/02) a brána knižníc

Report `01_report_01.md` má 3 477 B, 41 riadkov, SHA-256 `4a15d0b970de8ed5672da6b9e613ac0311c41242a6f88c6df80bf1e4dd770cf2`. Prvý riadok je `### Report for ORCHESTRATOR_CHAT`. Súradnice sú `01/02`, `Status: BLOCKED`. Text reportu som nemenila.

Zastavenie prijímam. V pamäti prešlo 30 stromov, 7 lúčnych nosičov so 100 bodmi a 4 objekty jabloní na dvoch sieťach. Súbor na disku ešte stále sedel s V30, 635 947 362 B, `ecf2f9f4…`, a Worker ho zmazal. Uložený kandidát nie je. Pred zápisom opravy som znova odčítala zdroj, donora, preferencie, `review/01/produce.py` `eba8dd05…`, potvrdenku `59b93ee7…` a manifest. Produkt chýba. `transfer.py` má hash z reportu `28a4940f…`. Okno pid 17701 nemá projektový `.blend`. Sledovaný strom je čistý.

Spoločná podmienka `bpy.data.libraries` a `user_map()` nepovedala, ktorý záznam ostal. Objekty, siete, materiály a prejdené obrázky jablone mali `library is None`. Donor má nula knižníc. Ďalšia lokalizácia ani `orphans_purge` v tejto oprave nie sú.

Oprava je jedna. Po tom istom zostavení sa zapíšu dva zoznamy. Odstrániť sa smie len `Library` s nulovým počtom používateľov, a len keď žiadny identifikátor nemá nastavené `.library`. Ak používateľ ostane, súbor sa neuloží. Grant je `01_implementation_02.md`, SHA-256 `25645aac5822551a03dad0155aa811e4c029dea0bd967c3ad2882fb3eb1dc8bb`, 153 riadkov, 12 984 B. Súradnice `01/03`, tá istá session, `Native planning mode: not-used`. Predchádzajúca autorita skončila. Dôkazy idú do `work/v31/review/02/`. `review/01/` ostáva. Report `01_report_02.md` uložím z textu session. Git ostáva Michalovi.

## 2026-12-04 — Príjem `01_report_02.md` (01/03) a jeden používateľ knižnice

Report `01_report_02.md` má 2 320 B, 30 riadkov, SHA-256 `10c4e6af87657b6a077d5f57059c1dc7f5ae58f54d79953d4cf9539774195640`. Súradnice sú `01/03`, `Status: BLOCKED`. Text reportu som nemenila.

Zastavenie prijímam. `library_gate.json` má 413 B a SHA-256 `3686f0654b2891164c5a71e28e4d7622ef8f759d36d9bf4fcfc48bec5af2ad59`. Je v ňom jedna knižnica V20 s počtom používateľov 1 a prázdny zoznam identifikátorov s `.library`. Nič sa neodstránilo. Produkt chýba. Zdroj, donor aj preferencie sedia. `review/02/produce.py` má 30 234 B a SHA-256 `5b29aecc90add4731bb8872da696cf2f609b06e8bd819560ba839e1ed86e5825`. Okno pid 17701 nemá projektový `.blend`. Sledovaný strom je čistý.

Pôvod toho jedného používateľa report neprečítal. Ďalšie mazanie pri počte 1 by opakovalo zamietnutý predpoklad. Nový test prečíta `use_fake_user` a prichádzajúce odkazy z `user_map`. Zrušiť príznak a záznam knižnice smie len vtedy, keď je príznak zapnutý, prichádzajúci zoznam je prázdny a počet je 1. Ak potom počet neklesne na 0, súbor sa neuloží. Ďalší spôsob čistenia knižnice tento grant nemá.

Grant je `01_implementation_03.md`, SHA-256 `305bda325cc92562cda70f6bdcf0dc56e81e3bcb9065dd8839c965de744e3a08`, 156 riadkov, 12 713 B. Súradnice `01/04`, tá istá session, `Native planning mode: not-used`. Predchádzajúca autorita skončila. Dôkazy idú do `work/v31/review/03/`. `review/01/` a `review/02/` ostávajú. Report `01_report_03.md` uložím z textu session. Git ostáva Michalovi.

## 2026-12-04 — Príjem `01_report_03.md` (01/04) a rozhodnutie o knižnici

Report `01_report_03.md` má 1 932 B, 25 riadkov, SHA-256 `dc1fec482ad70332e658745970e0f8be3c1e4f4230f5ee33d3a080579f80b620`. Súradnice sú `01/04`, `Status: BLOCKED`. Text reportu som nemenila.

Zastavenie prijímam. `library_user.json` má 466 B a SHA-256 `6ec5a21840797a32dac5d7644863a07b3ee31a935867d6975af0ca008bf93450`. Knižnica V20 má `users` 1, `use_fake_user` false, prichádzajúce odkazy `[]` a prepojené identifikátory `[]`. Príznak sa nezmenil. Produkt chýba. `review/03/produce.py` má 30 888 B a SHA-256 `5beaec494f45fde11e3413945a6931b0c43a50a13a58365c32c3a652d95fc894`. Okno pid 17701 nemá projektový `.blend` v mapách. Sledovaný strom je čistý.

Rozhodnutie: cesta append ostáva. Jedno volanie `libraries.remove(library, do_unlink=True)` smie odstrániť ten istý záznam, lebo počet 1 nie je datablock ani falošný používateľ. Ak volanie zlyhá alebo knižnica ostane, ďalší spôsob čistenia nevydám. Grant je `01_implementation_04.md`, SHA-256 `bb3bea48623537ad14611a392cbd57797a45ee8dcf97f46c08d02a288536fe5f`, 156 riadkov, 12 509 B. Súradnice `01/05`, tá istá session, `Native planning mode: not-used`. Predchádzajúca autorita skončila. Dôkazy idú do `work/v31/review/04/`. Staršie `review/` priečinky ostávajú. Report `01_report_04.md` uložím z textu session. Git ostáva Michalovi.

## 2026-12-04 — Príjem `01_report_04.md` (01/05)

Report `01_report_04.md` má 4 777 B, 51 riadkov, SHA-256 `367bba1b9c48329cebf19670c785be72368a08f1b595a9cc2a440b0e8421be89`. Súradnice sú `01/05`, `Status: PASS`, `Phase-qualified result: implementation-PASS`. Text reportu som nemenila.

Overila som súbor na disku. Kandidát `work/v31/kysucka_chata_interier_walk_les_luka_jablon_v31.blend` má 643 715 071 B a SHA-256 `274e1d8436b5c6a4ca9bbd904c0edd4c65f5404644646a30e2c76a4029cc9d11`. Štyri zábery majú hashe z reportu. V30, donor aj preferencie sedia. `library_user.json` má po volaní prázdne knižnice. Vyšší p95 je 59,91 ms proti 58,90 ms z V30, pomer 1,017. Prah 1,5× ani jednosekundový zásek nenastali. Sledovaný strom je čistý. HEAD ostáva `ff2fb46ae7c1d2bb2b563fdf7700251d05d8efa6`.

Pozrela som páry. Vpravo je pri svahu zmiešaný porast so smrekmi, bukmi a brezami. Lúka v strede ostáva otvorená. Nová kvitnúca jabloň je z obývačky čitateľná a z galérie menšia, vpravo od komína. Detail ukazuje kôru, vetvenie a kvety. Skúška fotografickej kresby je v samostatnom súbore `material_trial.blend` a do chodného kandidáta nevošla.

`implementation-PASS` beriem ako overené uloženie. Obraz a chôdzu prijme Michal na tomto hashi. Ďalší grant nevydávam. Celok neuzatváram. Git ostáva Michalovi.

## 2026-12-05 — Michalovo vizuálne prijatie a uzávierka

Michal napísal, že vizuálne potvrdzuje, požiadal o posledný dotyk a o `01_closure.md` pre Master. Beriem to ako prijatie kandidáta `274e1d84…`. Fotografickú skúšku do súboru neprenášam. Pred zápisom uzávierky som znova odčítala kandidáta, V30, donora, troch svedkov V29, preferencie, tri páry, detail jablone, skúšobný pár, skúšobný blend aj `01_report_04.md`. Všetky hashe sedia. Súbor som neotvorila. Žiadny proces nemal jeho cestu. Sledovaný strom je čistý.

Uzávierka je `01_closure.md`, 7 776 B, 90 riadkov, SHA-256 `7909321d60bdc4b71ef6dd2da61843c0373aa2856e795f7f2c3380aa8cfda7fc`. Signál je `CELOK UZAVRETÝ ORCHESTRÁTOROM`. `Orchestrator acceptance: acceptance-PASS`. Kandidát po zápise ostáva 643 715 071 B a `274e1d84…`. Ďalší grant z tohto celku nevydávam. Mapu behov nezapisujem. Git ostáva Michalovi.
