# V22 · Kúpeľňa 03 v hlavnom interiéri

Handout status: provisional  
Capability profile: Orchestrator  
Orchestrator session scope: logical-whole  
Development run identity: kysucka-moderna-chata-reference-visualization  
Logical whole identity: kysucka-moderna-chata-ground-floor-bathroom-v22  
Author: read-only Master Chat Orchestrator  
Prepared: 2026-12-01, Europe/Bratislava  
Destination: `projects/kysucka_moderna_chata/00/22-ground-floor-bathroom-v22/00_handout.md`  
Lifecycle: advisory provisional handout, freeze on opening. Fresh Orchestrator consumes it. Michal owns Meta archival, retention and cleanup.

## Obnova pre Fresh Orchestrátorku

Obnov kontext z aktuálneho `AGENTS.md`, AP pinu, uzávierky V21 a skutočných lokálnych súborov. Zaznamenaj Handout Revalidation Record v `00_notes.md`. Prevezmi zámer V22 ako návrh pre jeden samostatný celok. Doruč jeden stručný anglický prompt pre fresh Plannera v natívnom Plan Mode, prvá výmena `01/01`. Pri klientovi bez priameho zápisu vopred urč Orchestrátorku ako vlastníčku uloženia reportu. Worker report začína `### Report for ORCHESTRATOR_CHAT`. Michalovi odpovedaj po slovensky v ženskom rode. Model volí Michal, pri priestorovom plánovaní úzkej miestnosti odporúčam High. Po prijatí dispozície vydaj realizačný grant s pozitívnym allowlistom.

## Výsledok

Dokonči **jednu kúpeľňu 03 na prízemí**. V reálnom pôdoryse V21 má byť čitateľná a použiteľná trasa ku kompaktnej sprche, WC a umývadlu s úložným priestorom. Vizuálny návrh nadviaže na materiály chaty. Kúpeľňa má mať jemný matný minerálny povrch, teplý dub pri umývadle, tlmený grafit a prirodzené svetlo. Výsledkom je zariadená kúpeľňa v jednej samostatnej pracovnej kópii interiéru. Izby, technická miestnosť, denné a večerné exteriérové úpravy patria do vlastných celkov.

## Overené východisko a rozmery na revalidáciu

| Podklad | Údaj a jeho význam |
|---|---|
| Uzávierka V21 | `acceptance-PASS`. Hlavný interiér `blender/kysucka_chata_interier.blend`, 437 469 874 B, SHA-256 `975e278c3bbd3a6b9e9ffe3d18194b2539c9f10fd25d79e386dfd44270cb62e0`. Záloha predošlej revízie `work/v21/kysucka_chata_interier_pre_v21.blend` je zdokumentovaná v uzávierke. |
| Prostredie | Report V21 zaznamenal Blender 5.3.0 build `02f0899d78e3`, snímku 181, `Záber 07 · Obývačka a krb`, metre so škálou 1, 262 zabalených obrázkov a nula externých knižníc. HEAD pri uzávierke bol `f600c7a8e69a23a029559872652302ac299c2aea`. `M blender/kysucka_chata_interier.blend` je očakávaný lokálny stav po prevzatí; revaliduj podľa aktuálneho rozhodnutia Michala. AP pin `d7023cf037f6d17885c3ede5c04812c61640da50`. |
| Kúpeľňa 03 podľa plánu V19 A | `X 2.700–5.150, Y 0.300–1.500 m`, **2.450 × 1.200 m = 2.94 m²**. Prístup cez zúženú bočnú chodbičku `Y 1.580–2.380 m`, v pláne 0.800 m. Portál kúpeľne `X 3.470–4.370 m` s dvoma posuvnými krídlami do puzdier. |
| Obálky zariadenia z V19 | WC pri západnej stene, umývadlo 0.300 × 0.280 m pri južnej stene, sprcha 0.850 × 1.200 m na východe. Pôvodný plán počítal s východnou sprchou od `X 4.300`, čiže portál siaha o 70 mm do jej menovitého pásma. Až skutočný profil skla a poloha otvorenia ukážu, či sa tieto prvky stretnú. |
| W01 a prízemie | Staré projektové parametre majú W01 na južnej fasáde v páse `X 4.15–6.15 m`. Zameraj jeho skutočnú vnútornú hranu, parapet, priečky, krídlo a pohľad zvonka. Over, či a kde okno v skutočnej scéne zasahuje do kúpeľne. |

Meta `main` pri overení ukazoval `f1b8c2b94f7769513e93f6021efbbae2532455e2`. Uzávierka V21 a SHA-256 realizačného reportu zodpovedajú dodanému záznamu. Master nemala k dispozícii lokálny povýšený Blender súbor. Kóty z V19 slúžia na prvú hypotézu a na prípravu prieskumu. Planner ich precízne premeria v skutočnom V21 pred voľbou dispozície. [Uzávierka V21](https://github.com/cisarik/meta/blob/f1b8c2b94f7769513e93f6021efbbae2532455e2/projects/kysucka_moderna_chata/00/21-canonical-interior-promotion-v21/01_closure.md) · [Realizačný report V21](https://github.com/cisarik/meta/blob/f1b8c2b94f7769513e93f6021efbbae2532455e2/projects/kysucka_moderna_chata/00/21-canonical-interior-promotion-v21/03_report_00.md) · [Pôdorys a rozmery V19](https://github.com/cisarik/meta/blob/ce9d740e8cbf9be96d301a2fe8388c08881eda9c/projects/kysucka_moderna_chata/00/19-basement-layout-study-v19/01_report_01.md)

## Prvá výmena · rozhodnutie o dispozícii

1. **Zameraj miestnosť z aktívnej geometrie.** Uveď čisté rozmery po povrchoch a výšku k stropu, prahy, steny, portál a kompletnú dráhu oboch krídel. Identifikuj existujúce modely alebo zástupné objekty zariadenia. Over polohu W01, výšku parapetu a to, čo je viditeľné cez sklo z juhu. Zaznamenaj súradnice steny pri schodisku do B1 a profil z chodby do kúpeľne.
2. **Uprednostni dispozíciu WC západ, umývadlo pri južnej stene, sprcha na východe.** Vymodeluj jednoduché presné obálky vrátane hĺbky WC s predstenou, skutočnej projekcie umývadla, kľučiek, hrúbky skla a jeho mechanizmu. Nominálny rozmer sprchy ani rám skla sám neurčuje použiteľný vstup. Pri sprche porovnaj priehľadné čiastočné sklo so zostavou s posuvnými alebo skladacími dverami. V pôdoryse ukáž čistý otvor, pohyb skla pri vstupe, voľné plochy pri WC a umývadle a prístup k sprche. Ak východné sklo koliduje s presahom portálu alebo s oknom, porovnaj jednu presne zameranú lokálnu korekciu osadenia alebo vybavenia.
3. **Zvoľ jednu dispozíciu podľa priechodu a okna.** Over prechod od chodby cez portál k všetkým trom miestam pri otvorených aj zatvorených jednotlivých prvkoch podľa ich použitia. V záujme porovnateľnosti nadviaž na profil V19 `Ø 0.700 × 2.100 m` tam, kde preukazuje prístup. Pre WC, umývadlo a sprchu ukáž aj samostatný priestor postoja, otočenia alebo obsluhy. Ak profilu pri niektorom detaile chýba miesto, popíš polohu a nameraný rozdiel a nechaj Michala posúdiť alternatívu. Pri overovaní súkromia sa pozri z južného exteriérového pohľadu s kúpeľňou rozsvietenou. Pre prípad zásahu W01 prever interiérové tienenie alebo iné lokálne riešenie s doloženým účinkom na fasádu.

Prvý výstup je stručný zameraný pôdorys a rez cez sprchu a okno. Pripoj spočítané čisté rozmery a jedno odporúčané osadenie s dôvodom. Rozmerové odkazy od výrobcov použiteľné pri modelovaní zahŕňajú telo závesného WC 36 × 48 cm a trojdielne posuvné sprchové dvere. Kompletné rozmery zostavy, predsteny a otvoreného priechodu Planner odčíta z konkrétneho výkresu alebo z vlastnej overenej obálky. Zámerom je vizualizačná štúdia. [Geberit Selnova Compact](https://www.geberit.sk/_assets/local-media/brozury/low-low2024-geberit-magazine-bathroom-sk-sk.pdf#page=39) · [Ravak Supernova](https://www.ravak.sk/sk/p.sprchove-dvere-supernova-asdp3/00V401R2Z1)

## Realizácia a vizuálne prijatie

- Pracuj s overeným V21 vo vlastnej kópii `work/v22/kysucka_chata_interier_kupelna_v22.blend` a s kolekciou `57_BATHROOM_V22`. Cesty potvrď v grante. Nové vrstvy majú lokálnych vlastníkov a reprodukovateľný recept. Odpovedajúci odtok, škáry, napojenie skla, úložný priestor a detaily pri okne majú byť čitateľné v obraze. Daj prioritu matnému veľkoformátovému obkladu a realistickým odleskom. Svetlo pri zrkadle má osvetliť tvár a večerná nízka hladina má jemne viesť od vstupu.
- Odovzdaj pohľad z dverí v približnej výške očí, druhý vnútorný pohľad s čitateľnou sprchou, jeden večerný variant a upravený pôdorys. Kontroluj, že široký objektív umelo nenafukuje rozmery. Pridaj porovnanie južnej fasády s W01 pre overenie súkromia a fixný pohľad z chodby pre porovnanie prevádzky oboch portálov.
- Over samostatné otvorenie kandidáta bez zdrojovej knižnice. Zaznamenaj priechod do B1, do technickej miestnosti a k portálom izieb podľa uloženého predobrazu. Porovnaj odtlačky troch spoločných kolekcií V20 `V20_B1_ENTRANCE`, `V20_FOUNDATION`, `V20_ENTRANCE_PATH`. V `56_BASEMENT_V19` vyhodnoť chránené prvky pivnice a odlíš od nich cielené spracovanie zariadenia kúpeľne. Prevádzkovo významné náhrady zapíš do diffu.
- Michal posúdi jeden ucelený lokálny kandidát. V21 je základ pre ďalšie rozhodnutie o povýšení vybraného V22. Eviduj presnú cestu, hash, rozsah zmeny, prijatie a dôkazy o otvorení. Git v oboch repozitároch ostáva Michalovi. Dočasné kontrolné kópie možno upratať po prijatí a potvrdení obnovy.

```text
Run entry: 22 | kysucka-moderna-chata-ground-floor-bathroom-v22 | provisional | depends on: kysucka-moderna-chata-canonical-interior-promotion-v21 | handout: projects/kysucka_moderna_chata/00/22-ground-floor-bathroom-v22/00_handout.md | evidence: proposed room 03 completion based on canonical V21 interior, with measured shower and door clearance and window privacy review
```
