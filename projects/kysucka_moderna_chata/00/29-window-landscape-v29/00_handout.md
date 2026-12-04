# V29 · Krajina viditeľná cez okná

Handout status: provisional  
Capability profile: Orchestrator  
Orchestrator session scope: logical-whole  
Development run identity: kysucka-moderna-chata-reference-visualization  
Logical whole identity: kysucka-moderna-chata-window-landscape-v29  
Author: Master Chat Orchestrator  
Prepared: 2026-12-03, Europe/Bratislava  
Destination: `projects/kysucka_moderna_chata/00/29-window-landscape-v29/00_handout.md`  
Delivery: manual by Michal  
Restoration readiness: PASS for handoff and local revalidation

## Cieľ

Michal chce pri pohľade z chaty naozaj vidieť prírodu. Cez východné presklenie obývačky aj z galérie má byť v dennom zábere čitateľná lúka, okraj lesa a vzdialenejší horizont. Pohľad sa má prirodzene meniť pri posune pozdĺž okna v uloženej scéne na chôdzu. Krajinu čerpaj zo zhodne zarovnaného exteriéru projektu a rešpektuj jeho orientáciu.

## Presný vstup

| Úloha | Súbor a identita podľa uzávierky |
|---|---|
| Východisko a obnova | `work/v28/kysucka_chata_interier_walk_krb_vyhlad_v28.blend`, 290 244 845 B, SHA-256 `5757435a56cb3cd56981605906041b36ee2b71d32fcddda7465246efeac85d6d`. |
| Zdroj krajiny | `work/v20/kysucka_chata_exterier_pivnica_v20_chodnik.blend`, SHA-256 `2121f6f46185c9914dce6944c792f6d032c8fdc7a17eb2728debfdc869881366`. Odčítaj lokálne a porovnaj zarovnanie. |
| Dôkazy V28 | `projects/kysucka_moderna_chata/00/28-fireplace-and-window-view-v28/01_closure.md`, `02_report_05.md` so SHA-256 `c54e6d91c5558a2bbd981fcc82a78748b08995f2905780334be378b30f92d856`, denné páry v `renders/vyhlad/`. |
| Obnova kontextu | Projektový HEAD pri uzávierke V28 `c5cf7f609a6ad183b55c71dd4101529b01c6321c`. Aktuálny stav, `AGENTS.md` a pripnutý AP over na stroji Michala. Master vychádza z uzávierky dodanej v chate. |

V28 doložila, že východné sklo prepúšťa v Solid aj v Cycles. Pred V28 za ním chýbal terén. Súčasný výrez je `V11_TERRAIN_NEAR_V20` s 24 zelenými kartami a výškovým rozdielom podlaha–terén 506 mm pod oknami. `V11_TERRAIN_FAR` sa vo V28 nevyhodnocoval. `W01_glass` až `W04_glass` majú lokálne nastavenia pre priehľad v Solid. Drsnosť 0,07 zostáva. Pred plánom potvrď skutočný stav po studenom otvorení.

## Prvé čítanie a presný rozsah

Do `00_notes.md` zapíš revalidáciu handoutu. Prvú výmenu adresuj fresh Plannerovi `01/01` v natívnom Plan Mode s lokálnym čítaním. Prompt aj report sú v angličtine. Worker report začína `### Report for ORCHESTRATOR_CHAT`. Uveď všetky tri osi mutácie podľa AP. Model volí Michal, odporúčam Medium. Zápis patrí do samostatného presného realizačného grantu.

Zmeraj pohľadové smery zvnútra z obývačky a galérie, vrátane druhého bodu po posune pozdĺž východného okna. Podľa týchto smerov urč, čo z blízkeho terénu, lesa a vzdialenej krajiny je skutočne viditeľné. Navrhni miestny úsporný import potrebných dát. Pre koordináciu terénu over výšku, súradnice, spoje medzi sieťami, nadväznosť úpätí stromov a najmenej dva body pre porovnanie paralaxy. Pri výbere vegetácie zváž existujúce zdieľané siete a inštancie. Zelené náhradné karty V28 patria medzi prvky, ktoré môže výsledok nahradiť. Ak je časť krajiny správne mimo pohľadu, dolož to z reálnej polohy očí.

Vrstva výhľadu má vlastný súpis dát a zmenu merateľnú vo walk súbore. Zachovaj stav krbu, presklenie a rám, World a svetlá, stavebnú obálku, uložený vstup `V17 | 3D scéna` / `Layout`, scénovú kameru `Záber 07 | Obývačka a krb`, marker na 181 a ostatné markery. Krajina ostáva na vlastných výškach. V20 a V28 sú zdroje na čítanie. Výsledok patrí do novej odvodeniny v `work/v29/`. Git a preferencie spravuje Michal.

## Akceptácia

- **Obývačka aj galéria.** V oboch denných pároch je pred vľavo a po vpravo. Zachovaj oči, kameru, ohnisko, rozlíšenie, svetlo, expozíciu, backend a profil. Pri vizuálnej kontrole hľadaj čitateľné tvary lúky, stromov a horizontu a plynulý spoj terénu. Pôvodný aj nový `.blend` majú rovnaký hash pred svojím renderom aj po ňom.
- **Chôdza.** Po studenom otvorení Michal prejde od uloženého vstupu k oknu, posunie sa pozdĺž skla a pozrie von aj z galérie v používanom režime viewportu. Výhľad má držať smer a hĺbku pri pohybe. Over aj severný pohľad a zachovanie základnej odozvy bez viditeľného zamŕzania v porovnaní s V28 na rovnakom stroji.
- **Presný výsledok.** Report uvedie zdroj a odtlačky prevzatých dát, zmenené kolekcie, dve porovnania z interiéru, výsledok chôdze, hash nového súboru a obnovu V28. Orchestrátorka zatvára len po doložení výsledku a Michalovom prijatí.

Handout je poradný podklad pre fresh Orchestrátorku a po otvorení sa odkáže z `00_notes.md`. Referencie v balíku dokumentujú charakter existujúcej krajiny. Michal spravuje vloženie a archiváciu. Dočasné renderovacie a diagnostické dáta spravuje Orchestrátorka celku po uzávierke a overení obnovy.

```text
Run entry: 29 | kysucka-moderna-chata-window-landscape-v29 | provisional | depends on: kysucka-moderna-chata-fireplace-and-window-view-v28 | handout: projects/kysucka_moderna_chata/00/29-window-landscape-v29/00_handout.md | evidence: owner requires a convincing nature view through the windows in the accepted V28 walk scene
```
